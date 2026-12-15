# Formal Verification

This section will hold machine-checked proofs of claims that the rest of this book makes about
the candidate designs. The proofs will be written in Lean 4, in the `PQZcash` library whose root
is [`PQZcash.lean`](../../PQZcash.lean), and will follow a formalization approach like the one
taken for [Ironwood](https://github.com/zcash/ironwood).

No proof is written yet. Each chapter, as it is added, will state the property that it proves,
the model and assumptions that the proof rests on, and the parameters and specification revision
that it covers, and will keep claims about a scheme apart from claims about code that implements
it.

- [Formalizing the Hinoki Verifier, Recovery Circuits, and Ledger
  Security](formal-verification/verification-plan.md) is a rough plan for a Lean formalization of
  the Hinoki verifier; the recovery circuits from each shielded pool; and the high-level ledger
  security properties: Multi-pool Balance Integrity, Spend Authority, and Spendability.
