---
name: fv-preflight
description: Explicitly invoked only. Pre-PR audit of a formal-verification branch against the violations reviewers flag most — coverage (every module built, `--wfail`, endpoint axioms), unnecessary trust-base growth (trusted definitions, `native_decide`, axioms), `noncomputable` markers, vacuous `Assumptions` / `Spec` in Clean circuits, overclaiming prose, and merge-artifact churn. Use before opening or updating a PR, when self-reviewing a branch, after a rebase or merge, when adding `native_decide` / `noncomputable` / Clean `Assumptions` clauses, or when asked to "preflight", "pre-PR check", or "audit the branch". Do NOT auto-trigger on general FV or Lean questions; only invoke when the user explicitly types `/fv-preflight` or asks by name.
---

# FV preflight (compiled from review feedback)

Every rule here is a violation reviewers have flagged more than once. The skill is an audit
procedure, not a style essay: run the checks against `git diff main...HEAD`, answer each
question, and fix or justify before handing over. Docstring register and structure are out of
scope — this skill owns what the prose *claims* and what the Lean *trusts*.

## 0. What CI checks — and what it leaves to this audit

The Lean workflow runs three gates, in order: `scripts/check_no_umbrella_imports.sh` (no Mathlib
umbrella imports), `scripts/check_build_coverage.sh` (every module is reachable from the
lakefile's default targets, which are the ones CI builds), and `lake build --wfail` on those
targets (every reachable module elaborates, warnings fatal). It does **not** check whether the
`Assumptions` or `Spec` of a circuit formalized in Clean mean anything, whether its Lean
interface mirrors the Rust one, or whether the prose is true. Those are the sections below.

## 1. Coverage — every new proof elaborates in CI

A proof that exists but is never elaborated is the worst outcome: CI stays green over a `sorry`.
Check all four failure modes.

1. **The module is built.** `lake build` compiles the modules reachable from the lakefile's
   default targets, and `scripts/check_build_coverage.sh` fails when a module file under
   `PQZcash/` is not among them; a file anywhere else (a new top-level directory, next to the
   lakefile) builds nothing.
2. **No `sorry`, no silenced warnings.** `--wfail` turns a `sorry` into a failure only if the
   warning reaches the build: no file-wide `set_option` that disables a linter or warning. A
   `set_option … in` scoped to one declaration, with a reason, is acceptable.
3. **Rebases drop entries silently.** After any rebase or merge, read
   `git diff main...HEAD` for `PQZcash.lean` and `lakefile.toml`, and account for every *deleted*
   line by name.
4. **Endpoint axioms.** Run `#print axioms` for any theorem that the book or a docstring cites
   as a result. The expected theorem tier is `propext`, `Classical.choice`, and `Quot.sound`;
   any broader set is a trust-surface change (§2) that the PR argues for explicitly.

## 2. Trust surface — every extension of the trusted base is argued for

The governing rule is general, not a per-feature quota: **we shouldn't be unnecessarily
increasing the trust base.** Trusted, and manually inspected: the definitions that statements
are made in — for a circuit formalized in Clean, the `Inputs` / `Outputs` struct definitions,
`Spec`, `Assumptions`, and their prover-side variants. Untrusted: proofs. A diff that touches a
trusted definition is a trust change even when every proof still closes — name it in the PR and
justify it.

`native_decide` and `@[csimp]` both extend the trusted base and neither is free (what each
actually depends on is recorded in
[lean-native-trust-research.md](https://github.com/daira/CompElliptic/blob/main/design/lean-native-trust-research.md)).
`@[csimp]` extends it further — its equivalence proof rules out only a limited class of
mistakes, not the expansion itself — so `@[csimp]` is not used at all. `native_decide` is held
to the same direction of travel, not a lower bar. Audit every use against the ladder below
instead of waving it through.

For each `native_decide` the diff adds, in order:

1. Does `decide` or `norm_num` close it? Then use that. (Reviewers have caught `native_decide`
   on facts like `(-1 : F p) ≠ 1`.)
2. Does a compositional proof from existing lemmas exist? Then prove it. Prefer certifying one
   general fact (an element's order, a generic congruence) over native-deciding an
   instance-specific table.
3. Is the statement minimal — one fact, no fused conjunctions, no re-evaluation of something
   cheap or already checked elsewhere?
4. Is it a concrete fact about a fixed parameter — a field or curve constant, a hash test
   vector — with no other source? That is the only category where a new `native_decide` is
   legitimate. Correctness properties of objects the repo derives itself are proved by
   construction or generically, not natively.

A survivor has to earn the trust it adds: a justification in the PR that says which rungs above
were tried and why each failed — "it was easier" and "it is only a constant" are not that.

The same logic bans bespoke axioms outright: when a fact is proven upstream, use it rather than
assume it, and anything else is a theorem or a named hypothesis. There should
be no uses of `@[extern]`, `@[implemented_by]`, `@[csimp]`, `unsafe`, `partial`, or `opaque`
(outside deliberately forged declarations used to check CI's ability to detect them, potentially),
so any other appearance is a review item by itself.

## 3. `noncomputable` — acceptable only when inert

For each `noncomputable` the diff adds:

- A marker is acceptable only when inert — the declaration appears inside theorems and never
  feeds a def. There are none in the tree today; if in doubt, drop the marker and let the
  compiler object.

## 4. `Assumptions` and `Spec` — can the theorem hold for nothing?

This section is Clean-specific: it audits the `Assumptions` and `Spec` of a circuit formalized in
Clean.

The highest-value audit in the tree: formalizing is an under-constraint audit, and the place
a missing constraint hides is a hypothesis that was added to make a proof close.

For each new `Assumptions` / `ProverAssumptions` clause and each new or changed `Spec`:

- **Vacuity test.** Exhibit a concrete input satisfying every hypothesis. If none exists,
  soundness certifies nothing. Then try to satisfy `Spec` with a degenerate output — zero, the
  identity, a wire the constraints never touch: if `Spec` accepts an output the Rust gadget
  would reject, the spec is too weak and an under-constrained wire can hide behind it.
- **Caller obligation vs missing constraint.** An `Assumptions` clause is a precondition the
  caller can guarantee without the gadget (`IsBool x`, an on-curve input, a no-collision
  condition), named as such in the docstring with who guarantees it. A hypothesis discovered
  *while* proving soundness is classified before it is kept: a legitimate obligation goes to
  `Assumptions` and the caller is checked to actually guarantee it; anything else is a missing
  constraint in the Rust gadget, and the fix is there. Never bury a discovered precondition.
- **Satisfiability of every hypothesis.** Knowingly unsatisfiable hypotheses don't merge even
  with a caveat note. Empty-length and `Fin 0` cases and `getD`-style defaults must fail safe:
  a short input unsatisfies the spec rather than silently satisfying it.
- **Interface completeness.** The Lean `Inputs` / `Outputs` and hint types mirror the Rust
  interface. A silently narrower Lean interface (a fixed length where Rust is polymorphic, a
  hint exposing a sub-gadget's internals, an input the Rust gadget takes but Lean fixes)
  narrows the theorem; state a strictly-weaker framing as such. `Inputs := { y, x }` plus a
  proof of `x < y` shadows a Rust gadget that checks the wrong direction, so field names are
  checked against the Rust struct by hand.

## 5. Claims — the prose may not outrun the proof term

For every touched docstring, module doc, book sentence, and the PR body:

- Does the proof term actually contain the asserted connection? If any piece is planned, write
  "to be discharged by X". State a discharge as intended rather than done, and qualify with the
  hypotheses and modelling gaps.
- Conditional results stay conditional. A theorem under non-trivial hypotheses is presented as
  such everywhere it is cited — docstrings, the book, the PR — never as an unconditional
  property.
- No dev-history narration, no stale identifiers, no tracker references in durable prose
  (doc comments, module docs, book pages). A reference that tracks a genuinely open gap is
  flagged for the author rather than deleted — removing it hides the gap. Constants cite the
  upstream Rust identifier they mirror, and the paper or spec section a bound comes from.
- **Every new theorem carries a description** — no exceptions for trivial or private lemmas,
  and none for a name that looks self-explanatory. The doc comment says what the statement
  means and why the declaration exists (what it is for downstream, what it assumes, where its
  hypotheses come from); it does not transliterate the name or restate the type in words. A
  statement whose purpose cannot be written down in a sentence is usually the wrong statement.
  An undocumented lemma is where an unexamined claim survives review.
- Cite papers that claims rely on, or that provide important context. Check that it's the
  right paper and covers what is claimed; ask the user to download it if you can't. Use this
  citation format: `(Author(s), linked title[, section/theorem][, venue year])`. For example:
  ```
  (Bowe–Grigg–Hopwood, <a href="https://eprint.iacr.org/2019/1021">Recursive Proof Composition without a Trusted Setup</a>, Appendix C)
  ```
  Link to full text if at all possible. Include the venue and year only if it is not an eprint
  and the version referenced is the one we want readers to look at; don't link to one version
  and then give the venue and year for another substantially different conference or journal
  version. Publication precedent doesn't matter for our purposes; pointing readers to a full,
  preferably open-access copy with all corrections does.

## 6. Diff hygiene — the diff contains only its own changes

- Read `git diff main...HEAD` hunk by hunk. Unrelated comment rewording, blank-line churn, and
  spelling regressions get reverted — prefer main on any comment the PR isn't about. An
  incidental formatting change needs a stated reason.
- After a rebase, check for resurrections (a declaration deleted on main reappearing) and merge
  zombies (a file restored into no build target, never elaborated). Self-review any generated
  files and the trusted definitions in particular.
- New public declarations with zero consumers are wired, deleted, or explicitly kept as a named
  result with a comment saying so.

## 7. Interface and proof hygiene (quick checklist)

- Abstract in the middle, concrete at both ends. Circuits and lemmas are generic over the prime
  (`F p`) and the curve parameters, so they say something beyond the deployed instance; the
  deployed instance is concrete, so a reviewer does not have to chase a definition to see what
  is trusted. No raised `maxHeartbeats` — seal the concrete definition (`@[irreducible]`) or
  restructure; a timeout is a design signal, not a budget.
- Never suppress a linter file-wide (`set_option linter.* false` at top level); `omit` the
  unused instances or scope the option to one declaration. The reason is not cosmetic: an
  unused instance argument is still a subterm that axiom collection traverses, so a consumer
  passing an axiom-carrying instance propagates that axiom into `#print axioms`.
- `@[simp]` only where the right-hand side is a genuine normal form wanted everywhere;
  otherwise consumers invoke the lemma explicitly.
- No unearned wrappers or generality; check Mathlib before deriving anything that smells
  standard. A superseded route is removed in the same PR that supersedes it, or kept only with a
  stated reason and a tracking issue for its removal. Durable comments must not describe the new
  route by comparison against the superseded one ("unlike the old X …"): that inverts the
  present-state rule in §5 and goes stale exactly when the pruning happens.
- Hypotheses that are general facts get proved, not assumed. Write the result type on any def
  or theorem whose body is a partial application (Lean silently appends hypotheses otherwise).
- Named structure fields over tuples and numeric accessors; no field defaults (an inherited
  default has produced a real modeling bug).
- No Mathlib glob imports — neither `import Mathlib` nor `import Mathlib.Tactic`, both CI-gated
  by `scripts/check_no_umbrella_imports.sh`; name the specific modules a file actually uses. The
  cost is build-wide rather than local: the umbrella multiplies import-load time and memory for
  every Lean process, and nothing else fails when one creeps back in — builds just quietly get
  slow again.
- When narrowing an import, expect breakage beyond name resolution. The umbrella supplies
  definitions *and* simp / `norm_num` / `deriving` extensions transitively, so narrowing can
  break a file the change never touched: a lost extension turns a passing proof into a
  `sorryAx` that surfaces as a failure several modules away. Re-run `lake build --wfail` after
  any import trim and read failures for a dropped extension, not just a dropped name.
- Respect any layering conventions. No dead imports; generic lemmas live beside their
  definitions, not where first used.
- No unused parameters.

## 8. Generated files, dependencies, and process

- Generated files are never hand-edited, including comments. `book/src/proof-systems/regenerating.md`
  must be kept up-to-date and document how any generated files were produced. If they are checked in,
  add CI checks that will fail if they cannot be reproduced exactly.
- Dependencies are pinned by `lake-manifest.json`. Any dependency bump is its own commit naming the
  upstream change that motivates it, and `require` never points at a personal fork. The
  manifest diff is the reviewed artifact.
- The PR description is part of the reviewed artifact: refresh it after force-pushes, and close
  issues only with per-task accounting. Follow-up work gets a tracking issue, not only a
  docstring. Confirm CI ran on the exact head that merges — the Lean workflow runs on pull
  requests and on `main`, not on branch pushes, so a pushed branch without a PR has been
  checked by nothing.

## Final sweep

Before handing over, from the repo root:

```sh
scripts/check_no_umbrella_imports.sh
scripts/check_build_coverage.sh
lake build --wfail
```

`lake build --wfail` is the default-target build — the one CI runs — not a single-module build,
which elaborates less than the coverage in §1 demands. Then one pass over the full diff with the
coverage, trust-surface, computability, vacuity, and claims questions above, reporting per file
what was fixed, what is compliant, and what needs author judgment.
