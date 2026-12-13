# Binary Sum-Check and Ring Switching

The verifier batches the GKR leaf claim with the binary hash claim. A binary opening sum-check
reduces this weighted sum to an evaluation of the unpacked bits at a point $z$ over $B$, with mask
corrections.

Split $z$ into the seven coordinates for a bit within a word and the remaining word-address
coordinates. Let $e_i$ be the word interpolation weight and $\ell_j$ the bit interpolation weight.
Define the $\Ftwo$-linear map $L(M_i) = \sum_j \ell_j\, b_{128i+j}$. The unmasked evaluation is
$u = \sum_i e_i\, L(M_i)$.

Write $e_i = \sum_k \beta_k\, e_{i,k}$ with binary $e_{i,k}$. Ring switching sends 128 slices
$s_k = \sum_i e_{i,k} M_i$. Each slice is the XOR of the words selected by one bit of the word
weights. The verifier can check $u = \sum_k \beta_k\, L(s_k)$ and form one packed claim with fresh
coefficients $\gamma_k$.

$$
t = \sum_k \gamma_k s_k, \qquad q_i = \sum_k \gamma_k e_{i,k}, \qquad \sum_i q_i M_i = t.
$$

Hinoki sends no slices. Trace packing, after [Frigo and
shelat](https://eprint.iacr.org/2026/2770), writes each bit of the claim as the trace of a weighted
sum of committed words. The prover sends each sum under a trace-zero mask from a committed seed, and
the verifier checks the traces. One packed claim then covers the witness, the pads, the seeds, and
two blinding words.
