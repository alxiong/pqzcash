# Circuit Checks

## Pallas circuit reduction

The verifier batches the Pallas equations with transcript challenges. A multiplication constraint
$xy = z$ contributes the product $xy$ and a linear term $-z$. The gate sum-check reduces batched
products to evaluations of their factors. In Recovery, the Sinsemilla lookup is lowered to factored
Pallas equations. Outside Recovery, Hinoki proves recognized indexed lookups with masked LogUp-GKR.

The reduction leaves a claim about a weighted sum of witness-slot values. Outside Recovery, a masked
Pallas bit sum-check projects the slot weights to the bit positions. It reduces
$\sum_a K(a)\, b_a$ to the endpoint $K(r)\, v$ with $v = \mathrm{W}_p(r)$, and the prover never
sends $v$.

## Masked fp64 bit sum-check

Recovery runs the bit sum-check in $\mathbb{F}_{q^2}$. To relate it to the Pallas claim, the prover
represents each Pallas slot weight $w_i$ and the value $x_i$ in that slot by their 20-bit digits.
Write $D_b = 2^{20}$ and let $w_{i,h}$ and $x_{i,l}$ denote the digits. The coefficient at each power
of $D_b$ is a bounded integer sum. Key generation caps each sum at 63 bits, below the fp64 modulus.

$$
S_k = \sum_i \sum_{h+l=k} w_{i,h}\, x_{i,l}, \qquad
\sum_i w_i x_i = \sum_k D_b^k S_k \quad \text{in } \Fp.
$$

The prover sends the 25 bridge sums $S_k$ XORed with committed pads. The verifier absorbs the masked
sums and derives coefficients in $\mathbb{F}_{q^2}$ to batch them. The bit sum-check reduces that
batched claim to a weighted evaluation of the bit table at an extension-field point, with
corrections for the committed pads. The round messages are additively masked.

The two ends of the reduction give the opening different checks. The **bridge sums** have to
reconstruct the Pallas claim. The extension-field **terminal claim** has to match the bits under the
witness commitment. The verifier rejects sums above the cap.

## Binary hash checks

The application supplies binary gates and binds bit intervals to Halo 2 cells at key generation. In
Recovery, the Pallas circuit recomputes the note commitment coordinate `cmx` and uses the note's
`rho`. The binary circuit hashes `cmx || rho` and follows the supplied BLAKE3 Merkle path. It also
checks the delegated BLAKE2b calls. The circuit constrains the computed root to the public anchor
for a nonzero input. The note-tree anchor and the witness commitment $R_0$ authenticate different
objects.

The native layout checks the bindings with Pallas equalities. Recovery's separated layout checks the
hash bytes bit for bit against the canonical Pallas encodings in the binary opening. Selected
wrapping word additions use Pallas equations. The binary-only columns share the witness commitment
and skip arithmetic bit sum-check and row-fold work. A bitwise comparison with the Pallas modulus
keeps each 255-bit binding canonical.

Recovery runs the masked binary gate sum-check after arithmetic GKR and batches both claims before
ring switching.
