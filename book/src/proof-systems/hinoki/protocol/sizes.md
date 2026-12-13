# Sizes and Parameter Choices

The Recovery benchmark uses a padded $2^{22}$-bit grid with $2^{16}$ rows and 64 bit columns. Of
those columns, 44 pass through the arithmetic opening. The commitment domain has 32,768 packed
words.

| Message | Packed words | Code rate | Codeword symbols | Row queries |
| --- | ---: | :---: | ---: | ---: |
| Initial | 32,768 | $\tfrac{1}{64}$ | 2,097,152 | 37 |
| After first $16\times$ fold | 2,048 | $\tfrac{1}{256}$ | 524,288 | 28 |
| After second $8\times$ fold | 256 | — | — | — |

A lower code rate expands the encoding and can reduce the number of queried rows at the same modeled
error target. The benchmark uses 18-bit query grinding. The final 256 words occupy 4 KiB. At the
final level each queried row contributes seven transmitted words because the verifier reconstructs
the eighth. At the first level each query carries 16 words. A $16\times$ second fold on the same
grid would send 128 final words and 15 words per final query. Merkle proofs and fold messages also
contribute to the proof size.

The verifier folds a dense vector of weights with one entry per packed word. Its opening work
includes a linear pass over those weights, and the final message scales with the size of the table
for this fold schedule. [FRI](https://doi.org/10.4230/LIPIcs.ICALP.2018.14)'s proximity test uses
repeated folding with polylogarithmic verifier work in the committed codeword size. The full circuit
verifier also processes the compiled relation.
