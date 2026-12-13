# BEEP Authentication

BEEP batches the packed claim with the two initial binding evaluations. For a fold challenge $x$,
the witness pair $(M_0, M_1)$ becomes $(1 - x) M_0 + x M_1$. The weights fold at the same challenge.
The verifier checks the fold polynomial $h$ against the current inner product by testing
$h(0) + h(1)$ and carries forward $h(x)$.

1. **Intermediate commitment.** After the first group of folds, the prover encodes the smaller
   message and sends a Merkle root and binding evaluations. The verifier authenticates sampled rows
   from the prior codeword and folds their lanes. Those expected evaluations join the next packed
   claim.
2. **Final message.** After the second group of folds, the prover sends the remaining field
   elements. The verifier computes the final inner product and checks the folds at sampled positions
   under the intermediate root.

The opening also batches DEEP evaluations to constrain the folded messages against the committed
codewords. The verifier checks Fiat–Shamir challenges, proof-of-work messages, and Merkle
multiproofs. The public target $t$ is the inner product authenticated under $R_0$. The construction
is [BEEP §4.2](https://eprint.iacr.org/2026/2930).
