# Abstract Operations

The pattern modeling features described so far let you describe the *shape* of a
piece of MIR — the variables, the casts, the function calls — but every concrete
function path you write down (e.g., `std::sync::Mutex::lock`) commits the
pattern to one specific implementation. A pattern that detects a lock-then-leak
bug against `std::sync::Mutex` will not catch the same bug class against
`parking_lot::Mutex`, an in-tree kernel `SpinLock`, or a domain-specific `RwLock`
without being copy-pasted once per primitive.

**Abstract operations** (informally: the `ops` feature) lift this ceiling. A
pattern author declares *role-typed* operations (e.g., "a `lock` operation",
"an `unlock` operation") with parameterized signatures, and the linter user
provides concrete instances of those roles in `rpl.toml`. One pattern then
catches the bug class across every concrete instantiation the user supplies.

## A motivating example

Consider a pattern that wants to flag any function that locks a mutex, holds
the guard for a while, and then explicitly drops it:

```rust
ops {
    sync[
        $T: type,
        $U: type,
    ] = {
        fn $lock(&mut $T) -> $U;        // role: acquire — Mutex<>::lock() -> MutexGuard<>
        fn $unlock(&mut $U) -> _;       // role: release — MutexGuard<>::drop() -> ()
    }
}

patt {
    p[
        $T: type,
        $U: type,
    ] = fn _ (..) -> _ {
        let $obj: $T = _;

        let $obj_mut_ref: &mut $T = &mut $obj;
        let $guard: $U = $sync::$lock(move $obj_mut_ref);

        // do something

        let $guard_mut_ref: &mut $U = &mut $guard;
        _ = $sync::$unlock(move $guard_mut_ref)
    }
}
```

The pattern body never mentions `std::sync::Mutex`. Instead it calls
`$sync::$lock` and `$sync::$unlock`, where `sync` is a *role* and `lock`/`unlock`
are operations that role provides. The user, in `rpl.toml`, supplies one or more
concrete instances of the `sync` role:

```toml
[[ops.sync]]
type = ["$1"]
T = "std::sync::Mutex<$1>"
U = "std::sync::MutexGuard<$1>"
lock = "$T::lock"
unlock = "$U::drop"

[[ops.sync]]
type = ["$1"]
T = "std::sync::SpinLock<$1>"
U = "std::sync::SpinLockGuard<$1>"
lock = "$T::lock"
unlock = "$U::drop"
```

At match time the linter tries the pattern *once per instance*. The single
`p` pattern above will fire on `std::sync::Mutex` code and on `SpinLock` code
without further author effort.

## The `ops` block

`ops` is a fourth top-level block, parallel to `patt`, `util`, and `diag`:

```bnf
<block> ::= <patt-block>
          | <util-block>
          | <ops-block>
          | <diag-block>

<ops-block> ::= `ops' `{' <ops-item-list> `}'

<ops-item> ::= <attr-list> <identifier> (<meta-variable-decl-list> | <empty>)
               `=' `{' <op-fn-decl-list> `}'

<op-fn-decl> ::= <op-fn-sig> `;'
```

A file may contain at most one `ops` block (matching the one-block-per-kind
convention of `patt`/`util`/`diag`). Multiple op groups go inside that single
block.

Each *op group* (`sync` in the example above) is a named, parameterized bundle
of MIR-level function signatures. Three properties distinguish it from a `patt`
or `util` item:

1. The body contains **only signature-only function declarations** (each ends
   in `;`, never a body block). An op group is a vocabulary, not a pattern.
2. The signatures may use only **op-level meta-variables** declared in this
   group's bracket list, plus wildcards (`_`, `..`). Concrete Rust types and
   primitive types are forbidden — they belong in `rpl.toml`.
3. The op-level meta-variables are **scope-isolated to this op block**. A
   pattern body cannot reference `$T` declared on `sync[...]` directly; a
   pattern that wants its own `$T` must declare its own.

### Op-level meta-variables vs. pattern-level meta-variables

This isolation matters and is worth dwelling on. In the running example, *both*
the op group and the pattern declare meta-variables called `$T` and `$U`:

```rust
ops {
    sync[$T: type, $U: type] = { ... }      // op-level $T, $U
}

patt {
    p[$T: type, $U: type] = fn _ (..) -> _ {  // pattern-level $T, $U
        // ...
        let $guard: $U = $sync::$lock(move $obj_mut_ref);
        // ...
    }
}
```

These are **two different sets of metavariables**. The op-level `$T`/`$U`
parameterize the op group's signatures and are filled in by `rpl.toml` bindings.
The pattern-level `$T`/`$U` parameterize the pattern body and are unified
against MIR types at match time. The names coincide here only by lexical
convention.

The connection between the two is *indirect*: when the matcher resolves the
call `$sync::$lock(move $obj_mut_ref)`, it substitutes the chosen `sync`
instance's `lock` path (e.g., `std::sync::Mutex<$1>::lock`) at the call site.
The MIR-side type of `$obj_mut_ref` then unifies against `&mut Mutex<$1>`,
which fixes the existential `$1` to whatever element type the real call uses.
The pattern-level `$T` is bound by the same MIR unification, independently of
the op-level `$T`.

The well-formedness checker enforces this isolation as **rule R6**: if you
accidentally write an op-level meta-var inside a pattern body without
re-declaring it at the pattern level, the resolver rejects the pattern with a
clear error message.

### Why no `use` prefix?

Unlike `patt` and `util`, an `ops` block does not support a `use` prefix list.
Op definitions are abstract by construction — there are no real Rust paths
inside them, so there is nothing for `use` to shorten.

## The `$group::$op` reference syntax

Inside a `patt` or `util` body, an abstract operation is invoked exactly where
a concrete function path would normally appear:

```rust
let $guard: $U = $sync::$lock(move $obj_mut_ref);
```

Two notation choices are worth flagging:

- The separator is `::`, not `:`. A single `:` is reserved for type
  annotations elsewhere in the MIR-like grammar.
- Both halves carry the `$` prefix (`$sync::$lock`). The decoration marks
  the reference as drawn from the `ops` namespace, distinct from a real
  Rust path.

The argument list is checked at resolve time: the call site's arity must match
the op signature's parameter count (rule R5).

## Configuring instances in `rpl.toml`

Where the `.rpl` file declares the *abstract* surface, `rpl.toml` provides the
*concrete* instances. The schema is one TOML array-of-tables per op group, keyed
by group name:

```toml
[[ops.sync]]
type = ["$1"]
T = "std::sync::Mutex<$1>"
U = "std::sync::MutexGuard<$1>"
lock = "$T::lock"
unlock = "$U::drop"

[[ops.sync]]
type = ["$1"]
T = "std::sync::SpinLock<$1>"
U = "std::sync::SpinLockGuard<$1>"
lock = "$T::lock"
unlock = "$U::drop"
```

Three kinds of keys appear in each instance table:

1. **`type`** — a meta-key that lists *existential* type-placeholder names
   used by this instance (here, `$1`). Required for typo detection and as a
   forward-compatibility hook for non-type kinds in later versions.
2. **Op-level meta-var names** (`T`, `U`) — bind each meta-var declared on
   the corresponding op group to a type template.
3. **Op names** (`lock`, `unlock`) — bind each op declared in the group to
   a path template.

Note that the keys are written *without* the `$` prefix (`T`, not `$T`),
while the placeholders inside the value strings *do* carry the `$` (`$T`,
`$1`). The unprefixed key is the binding target; the prefixed forms inside
the value are references that get expanded.

### The substitution language

Each binding *value* is a textual template containing two flavors of
`$<id>` placeholder:

| Placeholder | Resolved by |
|---|---|
| `$<id>` where `<id>` is listed in `type = [...]` (e.g., `$1`) | left as an existential — the matcher solves it against MIR at match time |
| `$<id>` where `<id>` matches an op-level meta-var (e.g., `$T`, `$U`) | replaced eagerly with that meta-var's binding string, transitively |

In the example above:

- `T = "std::sync::Mutex<$1>"` — `$1` stays as an existential.
- `lock = "$T::lock"` — `$T` is a meta-var ref, expanded to
  `std::sync::Mutex<$1>::lock` at config-load time.
- `unlock = "$U::drop"` — likewise expands to
  `std::sync::MutexGuard<$1>::drop`.

After expansion, every value contains only existential placeholders (or no
placeholders at all). The matcher never sees a `$T` inside a resolved
binding — that has already been chased to its concrete template.

If two meta-var bindings reference each other in a cycle (`T = "$U"`,
`U = "$T"`), the resolver detects the non-convergence within 16 expansion
passes and skips the instance with a warning (check C7 below).

## Matching semantics

The matcher iterates over instances when a pattern references op groups, and
unions per-instance match results. The exact rule is:

> For each pattern referencing op groups `G1, …, Gn`, take the **cartesian
> product** of the available instances of each group. For each tuple in that
> product, run the matcher with all `$Gi::$op` references resolved through the
> chosen instance of `Gi`. Union the resulting match-sets.

Two corollaries fall out of this rule:

### Existentials are scoped per attempt

A `$1` solved in one instance of `sync` does not constrain a different
instance's `$1`. They are independent unification variables. Concretely:
when the linter tries the `Mutex` instance, `$1` is whatever element type the
real `Mutex<T>` call uses; on the next attempt with the `SpinLock` instance,
`$1` is solved afresh.

### Empty instance list ⇒ pattern folds away

If a pattern references group `sync` and `rpl.toml` provides no usable
instances of `sync`, the cartesian product includes `sync` as an empty factor.
The product is empty, the match-set is empty, no diagnostic fires.

This **fold-for-free** property composes cleanly with set operations:

- In `+`, an empty match-set is the identity (`A + ∅ = A`).
- In `−`, an empty match-set is a no-op subtrahend (`A − ∅ = A`).

A user who wants to disable the `sync` instances temporarily — for example, to
silence a noisy lint while triaging — simply removes them from `rpl.toml`. The
pattern remains parseable and resolvable; it just contributes nothing to the
match results until instances reappear.

A diagnostic note (info-level, opt-in via `RPL_LOG=info` or a CLI verbosity
flag) is emitted once per folded pattern:

> `note: pattern '<name>' folded — op group '<group>' has no usable instances`

### Set-op composition is unchanged

Pattern operations like `p[] = p_lock[] - p_uncovered[]` work without
modification. The set-op layer operates on match-sets, and whether a match-set
came from an op-using pattern or a vanilla one is invisible at that layer.

## Validation rules

Two distinct stages of validation apply to the `ops` feature: well-formedness
checks on the `.rpl` file (rules **R1–R6**, hard errors), and validation of
each TOML instance (checks **C1–C7**, with warning-and-skip semantics for
C2–C7).

### Well-formedness (`.rpl` file)

| #  | Rule | Effect |
|----|------|--------|
| R1 | Each op group's meta-vars are all of kind `type` (v1 restriction). | Reject `.rpl` |
| R2 | Op signatures reference only op-level meta-vars from the same group. | Reject `.rpl` |
| R3 | Op signatures contain no concrete Rust paths or primitive types. | Reject `.rpl` |
| R4 | Each `$group::$op` reference resolves to a declared `(group, op)` pair. | Reject `.rpl` |
| R5 | At each `$group::$op` call site, the arity matches the op signature. | Reject `.rpl` |
| R6 | Pattern bodies do not reference op-level meta-vars (the `$T` inside `ops { ... }`). | Reject `.rpl` |

These run independently of `rpl.toml`. A `.rpl` file that satisfies R1–R6
loads regardless of whether any instances exist for its op groups.

### Instance validation (`rpl.toml`)

| #  | Check | Severity | Behavior |
|----|-------|----------|----------|
| C1 | TOML structure parses correctly. | Hard error | Reject `rpl.toml` |
| C2 | Every meta-var declared in the op group has exactly one binding. | Warning | Skip this instance |
| C3 | Every op declared in the op group has exactly one binding. | Warning | Skip this instance |
| C4 | No unknown extra keys (other than `type`). | Warning | Skip this instance |
| C5 | Every `$<id>` in a string is declared (free or meta-var). | Warning | Skip this instance |
| C6 | After expansion, each string parses cleanly as a `Type` or `Path`. | Warning | Skip this instance |
| C7 | The substitution graph is acyclic (converges within 16 passes). | Warning | Skip this instance |

The "warn and skip" choice for C2–C7 is deliberate: a partially-broken
`rpl.toml` should not kill all linting. It also keeps the fold path
semantically clean — *fold* means "no surviving instances for this group",
regardless of whether instances were absent in the first place or were
present but skipped.

## A worked example: two op groups

To exercise the cartesian-product behavior, declare two op groups in one
pattern:

```rust
pattern two_groups

ops {
    sync_2g[$T: type, $U: type] = {
        fn $lock(&mut $T) -> $U;
    }
    logger_2g[$L: type] = {
        fn $log($L) -> _;
    }
}

patt {
    p[$U: type, $L: type] = fn _ (..) -> _ {
        'lock:
        let $guard: $U = $sync_2g::$lock(move _);
        let $msg: $L = _;
        _ = $logger_2g::$log(move $msg);
    }
}

diag {
    p = {
        primary(lock) = "two-groups match: lock and log in same function",
        name = "ops_two_groups",
    }
}
```

If `rpl.toml` lists 2 instances of `sync_2g` and 2 instances of `logger_2g`,
the linter performs `2 × 2 = 4` match attempts per candidate function. The
final match-set is the union of all four attempts.

## Summary

The `ops` feature adds one new kind of top-level block, one new piece of
reference syntax, and one new TOML key. The benefit is a clean factoring of
the pattern language into two layers: the `.rpl` file describes the structural
shape of a bug class abstracted over concrete primitives, while `rpl.toml`
enumerates the primitives that should be checked. A pattern that previously
required *N* near-duplicate `.rpl` files (one per primitive) is now a single
abstract `.rpl` file plus *N* TOML stanzas — the latter being the easier and
more maintainable artifact to extend over time.
