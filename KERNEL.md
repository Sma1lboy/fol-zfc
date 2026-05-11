# fol-zfc Kernel: Layered Architecture

This document defines the **trust boundary** of the fol-zfc proof system.
Every rule is categorized into one of three layers. The smaller Layer 1 is,
the smaller the audited C++ trusted base.

## Three Layers

```
┌───────────────────────────────────────────────────────────┐
│ Layer 3: stdlib.fol.def + stdlib.fol.proof                │
│   Derived theorems, schema lemmas, classical convenience.  │
│   Anything provable from L1+L2 lives here.                 │
└───────────────────────────────────────────────────────────┘
                          ▲
┌───────────────────────────────────────────────────────────┐
│ Layer 2: classical.fol.def                                │
│   ONE classical axiom (excluded middle as schema).         │
│   Constructive proofs do not depend on this layer.         │
└───────────────────────────────────────────────────────────┘
                          ▲
┌───────────────────────────────────────────────────────────┐
│ Layer 1: C++ kernel (proof.h ProofStack)                  │
│   Constructive natural deduction primitives + scope ops.   │
│   The trusted base. Audited every change.                  │
└───────────────────────────────────────────────────────────┘
```

## Layer 1 — Constructive Kernel (proof.h::ProofStack)

These rules **must** be primitives. They cannot be derived from a smaller
constructive set without changing what natural deduction means.

### Scope mechanics
| Rule | Why primitive |
|------|---------------|
| `fix_var` | Introduces eigenvariable; required for `forall_intro` soundness. |
| `assume` | Introduces hypothesis; required for `implies_intro`. |
| `pop` / RAII close | Discharges scope without deriving. Soundness mechanism. |
| `use_theorem` | Looks up axioms. The axiom store itself is data, not derived. |

### Propositional intro/elim
| Rule | Why primitive |
|------|---------------|
| `and_intro`, `and_elim_l`, `and_elim_r` | Standard ND. |
| `or_intro_l`, `or_intro_r`, `or_elim` | Standard ND. |
| `implies_intro`, `implies_elim` | Discharges scope; modus ponens. |
| `bottom_elim` | Ex falso. Constructively required (no other way to use ⊥). |

### Quantifier intro/elim
| Rule | Why primitive |
|------|---------------|
| `forall_intro`, `forall_elim` | Eigenvariable mechanics, term substitution. |
| `exists_intro`, `exists_elim` | Witness mechanics. |

### Schema instantiation
| Rule | Why primitive |
|------|---------------|
| `schema_inst` | Substitutes schema variables. Provides axiom-schema mechanism. Used by every layer above L1. |

### Equality
| Rule | Status |
|------|--------|
| `eq_subst` | **Slated for removal — superseded by the eq_congruence design.** The C++ rule does blind full-replacement of every occurrence of a term. The principled replacement is now in `zfc/basics/eq_congruence.fol.def`: substitutivity of `eq` is grounded in the `extensionality` axiom plus **one** explicit congruence axiom `elem_first_subst` (first-position `elem`, provably not derivable from extensionality alone). See "Equality congruence" section below. The earlier claim that `eq_subst` "must stay as the ground" was **wrong**: substitution does not need a kernel rule, it needs extensionality + one minimal axiom. |
| `eq_sym` | **Already derived** — `eq_sym_thm` in `zfc/basics/ordered_pair.fol.proof` is a pure extensionality proof (zero `eq_subst`). The `eq_sym` C++ kernel rule is therefore redundant. |

## Layer 2 — Classical Extension

Exactly one axiom schema. Constructive proofs never reference Layer 2.

```
axiom schema em [P]: P | ~P
```

`em` is the **only** legitimate use of `axiom schema` in this codebase.
Justification: the law of excluded middle is provably **not** derivable in
intuitionistic / constructive logic (Brouwer–Heyting–Kolmogorov interpretation
makes this a meta-theorem). Every standard formulation of classical first-order
logic adds either LEM, double-negation elimination, or Peirce's law as an
axiom — they are all interderivable, and we choose LEM. So this axiom is
defensible: it cannot be a theorem, and adding it is the canonical way to
extend constructive logic to classical.

The `axiom schema` form is the explicit grammar for an axiomatically-accepted
schema. The runtime calls `mark_schema_proven` at parse time. **The previous
"`schema` + `UNPROVED` proof shim" workaround has been removed** — every
`schema` declaration must still be proven, and `axiom schema` is the only way
to declare an axiomatic schema. This preserves the invariant: *every schema
either gets a real proof, or is explicitly tagged as an axiom with a logical
justification for why it cannot be a theorem*.

## Layer 3 — Derived Stdlib

These should NOT be C++ primitives. Currently many ARE. The cleanup target.

| Currently primitive in proof.h | Plan |
|--------------------------------|------|
| `not_intro`, `not_elim` | Keep as primitives (they currently are; `~A` is a distinct AST variant from `A→⊥`). Add stdlib lemma `not_iff_imp_bot: ~A ↔ (A → ⊥)` so isa2fol can bridge Isabelle's encoding. |
| `iff_intro`, `iff_elim_l`, `iff_elim_r` | Keep as primitives (small, frequently used, derivable but expensive). |
| `eq_subst` | **Replaced by the eq_congruence design**, not by `subst_schema`. Substitutivity is grounded in `extensionality` + `elem_first_subst` (one axiom) + `iota_body_cong` — see `zfc/basics/eq_congruence.fol.def` and the section below. `subst_schema` (in `zfc/stdlib/`) is *itself* proven from `eq_subst`, so it does **not** remove the hack — it is superseded by eq_congruence. |
| `eq_sym` | **Done** — `eq_sym_thm` in `ordered_pair.fol.proof` is a pure extensionality proof. C++ `eq_sym` rule is redundant. |
| `double_neg_elim` | **Move to L3**. Spike C verified concrete derivability from `em` schema. |
| `excluded_middle` (rule) | **Replace with `em` schema in L2**. The C++ rule becomes redundant. |
| `classical_absurd` | **Move to L3**. Derive from `em + not_elim + bottom_elim`. |
| `peirce` | **Move to L3**. Derive from `em` (textbook proof). |
| `iota_elim` | Orthogonal — definite-description machinery. Keep separate, not part of constructive/classical split. |

## Equality congruence — the substitution foundation

This is the **non-hack replacement** for the kernel `eq_subst` rule. Ported
from the principled redesign originally worked out in isa2fol's
`feature/ext-subst-redesign` branch (`rs/docs/elem_first_subst/`).

`eq` is a primitive predicate characterized by `extensionality`:
`eq(x,y) <-> forall z. (elem(z,x) <-> elem(z,y))`. Standard FOL-with-equality
builds Leibniz substitution into the logic; fol-zfc does not, so
substitutivity must be stated for the language's predicates.

**`zfc/basics/eq_congruence.fol.def`** — verified, `bazel build
//zfc/basics:eq_congruence` (3 claims, 3 theorems):

| Rule | Kind | Grounded in |
|------|------|-------------|
| `eq_refl`, `eq_sym_thm`, `eq_trans` | proven (in `ordered_pair`) | `extensionality` — zero `eq_subst` |
| `elem_second_subst` | proven | `extensionality` (membership iff at `z := t`) |
| `eq_first_subst`, `eq_second_subst` | proven | `eq_sym_thm` + `eq_trans` |
| `elem_first_subst` | **axiom** (the only one) | not derivable from extensionality — counter-model survives all ZF axioms in pure FOL; sound in standard ZFC (FOL=) |

**`zfc/basics/iota_body_cong.fol.def`** — `axiom schema iota_body_cong [P(2)]`
— the second admitted axiom, for substitution descending into iota bodies
(the kernel deliberately omits iota description).

So the entire substitution story rests on **`extensionality` (a ZFC axiom)
+ two explicitly-admitted, soundness-documented axioms** — not on a blind
C++ `eq_subst` rule. Removing the `eq_subst` / `eq_sym` C++ primitives and
migrating the ~24 corpus call sites onto these is the remaining step
(Option 3 — not yet done; it couples with isa2fol's `ext_subst.rs`).

## Implementation Status

| Phase | Goal | Status | Validation |
|-------|------|--------|------------|
| 1 | Audit kernel rules + spike feasibility | ✅ done | 3 spikes pass |
| 2 | L3 stdlib subst_schema (kernel/stdlib equivalent) | ✅ done | `exam_subst`: 2/2 |
| 3 | L2 single classical axiom (em schema) | ✅ done | `exam_classical`: 2/2 |
| 4 | `~A ↔ A→⊥` constructive equivalence | ✅ done | `exam_not_iff_imp_bot`: 2/2 |
| 5a | isa2fol nd_lower marked for stdlib transition | ✅ done | `cargo test`: 100/100 |
| 5b | Actual IR change in isa2fol to emit schema chains | ↗ moved out | now isa2fol's own concern — see note below |
| 7b | Fix eq_sym keyword bug in zfc/naturals + zfc/induction | ✅ done | full //zfc/... build green |
| 9 | Port elem_first_subst congruence design (non-hack substitution) | ✅ done | `eq_congruence` 3/3 + `iota_body_cong_lib` build green |
| 6 | Constructive core comprehensive exam | ✅ done | `exam_constructive_core`: 10/10 |
| 7 | Migrate zfc/basics + fix eq_sym keyword bug | ✅ done | 99 ZFC theorems verified, all_tests 100% |
| 8 | Doc sync | ✅ done | this section |

## Phase 5b — Moved out of this repo (isa2fol's own concern)

The isa2fol translator side is **decoupled from this file**. Reason:
the real isa2fol development line is the branch `feature/ext-subst-redesign`
(≈400 commits ahead of `main`), where the old `bridge.rs` no longer exists
and a dedicated substitution subsystem already exists:
`rs/src/pass/ext_subst.rs` ("Principled extensionality-based equality
rewriting", spec in `rs/docs/EXT_SUBST_SPEC.md`), `rs/src/schema_proof/`,
and `rs/src/eq_subst_stats.rs`. That line independently reached the same
core finding — `eq_subst` full-replacement is wrong; `IFOL.subst` is
positional — and tackles it more thoroughly.

Therefore the translator-side eq_subst work is tracked there, not here.
This `KERNEL.md` now scopes **only** the fol-zfc kernel layering (L1/L2/L3)
and its `zfc/stdlib/` artifacts, which stand on their own regardless of
how isa2fol emits proofs. See `AutoZFC-org/ISA2FOL-NEXT-SESSION.md` for the
isa2fol handoff.

## Phase 1 Validation Results

Three spikes ran on commit `ae49bb4` with toolchain Apple clang 21,
Bazel 9.1.0, brew bison 3.8.2.

| Spike | Goal | Result |
|-------|------|--------|
| A | Express `forall A. A ∨ ¬A` as proposition-quantified axiom | ✅ via `schema [P]: P \| ~P` + `UNPROVED` proof shim |
| B | Position-aware Leibniz substitution without parser changes | ✅ via existing `\x. φ(x)` lambda binding in `schema_inst` |
| C | Derive `~~A → A` for concrete A using only constructive rules + `em` | ✅ uses `or_elim + bottom_elim`, no classical primitive needed |

Cost re-estimate vs original plan:
- Phase 2 was estimated 2-3 days (parser + checker work). Spike B shows
  the parser already has `\x. φ(x)` binding form. Realistic now: ~0.5 day.
- Phase 3 was estimated 1 day. Spike C shows derivation feasible. The only
  hard part is `axiom schema` grammar form (cosmetic vs `UNPROVED` shim).
  Realistic: ~0.5 day if we accept the shim, ~1 day for proper grammar.

## Open Questions for Phase 2-3

0. **`axiom schema` grammar landed**: ✅ closed. `axiom schema NAME [vars]: φ`
   is now an explicit AST node (`AxiomSchemaStmt`) and the runtime auto-marks
   it as proven. `subst_schema` and `em` use this. No more `UNPROVED` shim.

1. **schema-of-schema proofs**: Spike C derived DNE for a concrete `P`,
   not as a polymorphic `dne_thm [P]: ~~P → P`. To prove a schema
   polymorphically, the proof body needs access to its own schema vars
   as opaque proposition handles. The runtime currently does not allow
   this (you cannot `let P` for a schema var). Decision: ship Phase 2-3
   with **per-call macro expansion** in isa2fol — emit a fresh
   constructive derivation each time DNE is needed, parameterized by
   the concrete formula. Avoids the runtime question.

2. **eq_subst sugar**: The existing `eq_subst h_eq, h_target` keyword
   and 20 ZFC proofs that use it. Phase 7 plan: keep `eq_subst` as
   parser sugar that elaborates to `schema_inst subst_schema {P: \x. ...}`
   where the lambda body is computed by structural matching (every
   occurrence of `a` in `target` becomes the hole). This preserves
   existing proofs untouched.

3. **NUM_RULES coupling with AutoZFC**: `python/state.py` has
   `NUM_RULES = 28`. Removing 3 classical rules + adding nothing new
   (since subst_pos is just schema_inst) → `NUM_RULES = 25`. This
   will invalidate any existing dataset/checkpoint, but since none
   exist publicly, no migration needed for the open codebase.
