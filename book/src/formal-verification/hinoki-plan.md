# Formalizing the Hinoki Verifier and the Recovery Circuit

This chapter sketches a rough plan for a Lean 4 formalization of the Hinoki verifier and of the
IronwoodJoinSplit recovery circuit, following the approach taken for
[Ironwood](https://github.com/zcash/ironwood). It gives the target theorem and a phased checklist.
It is a rough plan to agree on before work starts, not a schedule.

## Sources

The plan is drawn from the three pull requests below, from the formal-verification conventions of
[zcash/ironwood](https://github.com/zcash/ironwood), and from the Lean scaffold already in this
repository.

| Component        | Pull request                                                    | Branch                   |
| ---------------- | --------------------------------------------------------------- | ------------------------ |
| Hinoki backend   | [zcash/halo2#1021](https://github.com/zcash/halo2/pull/1021)    | `bitz-backend`           |
| Recovery gadgets | [zcash/halo2#1019](https://github.com/zcash/halo2/pull/1019)    | `complete-addition-chip` |
| Recovery circuit | [zcash/orchard#605](https://github.com/zcash/orchard/pull/605)  | `ironwood-recovery`      |

## Target

The target is one capstone theorem, in the style of Ironwood's knowledge-soundness contract: if
`HinokiKey::verify` accepts under the key whose `key_digest` is pinned, then an extractor returns a
witness that satisfies the IronwoodJoinSplit statement at the public inputs that the adversary
chose, except with probability $\varepsilon$. The model is the classical random-oracle model with
a query-bounded adversary. Unlike Ironwood's result for Halo 2, it needs no algebraic-group-model
restriction, because a Hinoki proof contains no group elements.

## Checklist

### Phase 0: Scope and pins

- [ ] Pin a revision of each pull request in [Sources](#sources), and with them revisions of
  [ZIP 2005](https://zips.z.cash/zip-2005) and of the
  [IronwoodJoinSplit statement page](../interim-pq-protocol/shielded/ironwood-joinsplit.md).
- [ ] Fix one configuration: the recovery `PROFILE` only (the compact masked BEEP commitment, the
  fp64 bit sumcheck, and split lookups).
- [ ] Write the knowledge contract in prose first: what a run is, when the verifier accepts, what
  extraction returns, and what a returned witness certifies.
- [ ] Declare the non-goals of a first version: the quantum random-oracle model, the prover,
  byte-level decoding, and consensus rules.

### Phase 1: Foundations

- [ ] Add the dependencies, on the v4.30.0 toolchain: Mathlib, CompElliptic, Clean for the Halo 2
  gadgets, and Ironwood's `Zcash` package for the specifications that Phase 3 reuses, or a copy of
  them.
- [ ] Port the trust discipline: `assert_axioms` and `assert_computable`, a `TrustBoundary`
  census, the census scripts, and CI.
- [ ] A fixtures workflow, as in Ironwood: CI regenerates every Rust-to-Lean fixture from the
  pinned revisions and fails on any difference.
- [ ] Fields and polynomials: $\mathbb{F}_{2^{128}}$, $\mathbb{F}_{q^2}$ with $q = 2^{64} - 59$,
  and the Pallas base field; multilinear extensions and the Schwartz–Zippel lemma.
- [ ] BLAKE3 modelled as independent random oracles, one for the transcript and grinding and one
  for each Merkle domain (leaf, node, and salted leaf); a Fiat–Shamir transcript with grinding;
  Merkle trees, with a collision returned as computed break data.

### Phase 2: Verifier track (Hinoki)

- [ ] An executable Lean verifier that mirrors the five stages of `verify`.
- [ ] Statement binding: before the first challenge, the Lean transcript absorbs the domain, the
  circuit digest, the row count, each instance column with its length, the Merkle root, and the
  BEEP frame, as `verify` does.
- [ ] A soundness lemma for each reduction, bottom-up:
  - [ ] sumcheck (the Pallas gate, fp64 bit, and binary instances);
  - [ ] split lookups;
  - [ ] the [BitZ](https://opencryptology.org/2026/2141) bridge (20-bit digits, integer folds, and
    three-prime fingerprints);
  - [ ] the GKR product tree;
  - [ ] ring switching and trace packing;
  - [ ] the [BEEP](https://opencryptology.org/2026/2930) opening.

    **BEEP is the deep end.** Its analysis dates from November 2026 and rests on proximity-gap
    bounds. A first version should take the round errors of the paper's Theorem 4.6 as a named
    hypothesis, and prove only the Merkle part.
- [ ] Composition: round-by-round errors, then Fiat–Shamir, then one formula for $\varepsilon$.
- [ ] The Johnson analysis: at each BEEP level, the agreement threshold, the positions outside it,
  and the list bound of the interleaved Reed–Solomon code, derived from the Johnson bound at an
  explicit slack, as `johnson` computes them. They set the fold, batching, and binding challenge
  sizes and enter the BEEP round errors, so the security level rests on them.
- [ ] A concrete bound, as Ironwood's budgets are: $\varepsilon$ evaluated at the recovery
  `PROFILE`'s parameters (the BEEP rate and query count, the Johnson list bounds, the grinding
  bits, and the field sizes) and proved to meet a stated security level.
- [ ] Rust-to-Lean fingerprint fixtures on captured proofs, both honest and negative.

### Phase 3: Circuit track (recovery)

- [ ] A Lean specification of the IronwoodJoinSplit statement: keys derived from `sk`, note
  commitments, nullifiers, membership, and balance.
- [ ] Specifications of the primitives: BLAKE2b, BLAKE3, and $\mathsf{PRF^{expand}}$, reusing
  Ironwood's specifications of Sinsemilla and Pallas.
- [ ] Gadget soundness: complete addition, scalar multiplication, Sinsemilla over complete
  addition, the 512-bit limb reduction, and the binary hash circuits.
- [ ] Binding between the Pallas circuit and the binary circuit: each bound field cell equals the
  value of its binary slots, read least-significant bit first and below the modulus at full
  width, and every cell of a column marked with `require_binary_binding`, such as a delegated
  hash digest, is bound.
- [ ] The top-level theorem: satisfied constraints imply the statement at the public inputs.
- [ ] A layout fixture: the layout and the key digest, with the BEEP parameters that the digest
  covers, derived in Lean and checked against the Rust dump.

### Phase 4: Compiler track (Hinoki)

- [ ] The compiler bridge: if Hinoki's compiled bit and limb relation is satisfied, then so are
  the Halo 2 constraint system and the binary circuit.
  - **The binary relation and the compiler bridge have no analogue in Ironwood.** Clean models
    PLONKish Halo 2 circuits, not Hinoki's binary gates or `require_binary_binding`, so these need
    a model of their own.

### Phase 5: Join

- [ ] Join the verifier, compiler, and circuit tracks: an accepting proof yields, through the
  extractor of Phase 2, a witness for Hinoki's compiled relation; the compiler bridge of Phase 4
  makes it a satisfying assignment of the Halo 2 constraint system and the binary circuit; and the
  top-level theorem of Phase 3 makes that the IronwoodJoinSplit statement, all at the same public
  inputs.
- [ ] An equivalent of Ironwood's `hencodes`: the condition that a satisfying assignment, read at
  the public inputs, encodes the IronwoodJoinSplit statement, proved rather than assumed, as
  Ironwood's semantic bridge now is, so that the chain ends at the statement and not at satisfied
  constraints.
- [ ] The capstone theorem and its `KnowledgeContract` instance.

### Phase 6: Compact zero knowledge

Compact zero knowledge is open. The protocol writeup,
[`writeups/PIOP.md`](https://github.com/zcash/halo2/blob/bitz-backend/writeups/PIOP.md),
says that joint hiding of the full transcript under the compact BEEP mask remains to be proved.

### Phase 7: Book chapters

- [ ] Chapters in this section of the book, after Ironwood's:
  - [ ] a guide to reading the proofs;
  - [ ] the knowledge contract, and what it does and does not claim;
  - [ ] the security models: the random oracles, the query bound, and the trust list;
  - [ ] the advantage function: $\varepsilon$ at the pinned parameters, term by term;
  - [ ] a proof map from the capstone down to each reduction lemma;
  - [ ] a source map from each Lean definition to the Rust that it mirrors;
  - [ ] the binary-relation boundary: what Clean models, and what needs a model of its own;
  - [ ] the CI checks.
