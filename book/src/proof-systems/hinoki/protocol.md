# Hinoki's Protocol

Hinoki is a hash-based, multivariate sum-check prover built with the BitZ PCS and BEEP. The pages
in this chapter follow one proof through its stages, in the order in which the prover sends them.

## Proof at a glance

Let $\Fp$ be the Pallas base field, with $p$ a 255-bit prime, $q = 2^{64} - 59$ the fp64 prime, and
$B = \mathbb{F}_{2^{128}}$ the binary field. In Recovery, Pallas handles the circuit equations, the
bit sum-check runs over $\mathbb{F}_{q^2}$, and the packed witness is committed and opened over
$B$.

| Stage | What the verifier carries forward |
| --- | --- |
| Commit | A Merkle root and two binding evaluations of the packed message. |
| Check the circuit | A masked Pallas claim, bounded bridge sums, and the terminal claim of the fp64 bit sum-check. |
| Bridge fields | GKR reduces the integer folds, prime fingerprints, and fp64 recomposition to a binary claim on witness and pad bits. |
| Switch to packed words | The binary hash claim joins the GKR claim. A binary sum-check and ring switching give $\sum_i q_i M_i = t$ over $B$. |
| Authenticate | BEEP checks the packed claim against the witness root. |

Both parties derive the challenges in proof order with Fiat–Shamir.

The stages have pages of their own:

- [Key Generation and Witness Synthesis](protocol/key-generation.md)
- [Packing and Commitment](protocol/packing.md)
- [Circuit Checks](protocol/circuit-checks.md)
- [Integer Folds, Fingerprints, and GKR](protocol/integer-folds.md)
- [Binary Sum-Check and Ring Switching](protocol/ring-switching.md)
- [BEEP Authentication](protocol/beep.md)
- [Sizes and Parameter Choices](protocol/sizes.md)
- [Application Circuits and Reported Performance](protocol/performance.md)
- [Zero Knowledge](protocol/zero-knowledge.md)
- [Security](protocol/security.md)

## References

- Remco Bloemen, Albert Garreta, Marcin Kostrzewa, Shreyas Londhe, Lev Soukhanov, and John Wu.
  [*BitZ: proofs and commitments in arbitrary rings through binary
  fields.*](https://eprint.iacr.org/2026/2141) Cryptology ePrint Archive, 2026/2141.
- Remco Bloemen and Albert Garreta. [*BEEP: IOPPs from List Decoding with Better Elimination of
  Pretenders.*](https://eprint.iacr.org/2026/2930) Cryptology ePrint Archive, 2026/2930.
- Eli Ben-Sasson, Iddo Bentov, Yoni Horesh, and Michael Riabzev. [*Fast Reed–Solomon Interactive
  Oracle Proofs of Proximity.*](https://doi.org/10.4230/LIPIcs.ICALP.2018.14) ICALP 2018.
- Matteo Frigo and abhi shelat. [*Longfellow
  ZK.*](https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-longfellow-00) Internet-Draft.
- Matteo Frigo and abhi shelat. [*Sumcheck bit packing.*](https://eprint.iacr.org/2026/2770)
  Cryptology ePrint Archive, 2026/2770.
