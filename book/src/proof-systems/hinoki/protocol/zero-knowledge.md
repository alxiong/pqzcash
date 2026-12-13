# Zero Knowledge

Hinoki and Longfellow both mask sum-check messages with additive pads, commit to pads alongside the
witness, and salt their Merkle leaves. Salting randomizes the leaf hashes separately from the
transcript masks. Longfellow pads the Ligero rows and proves constraints on the padded transcript
([Longfellow §4](https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-longfellow-00#section-4),
[§5](https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-longfellow-00#section-5),
[§6.5](https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-longfellow-00#section-6.5)). Hinoki
uses committed multiplication triples for masked products and batches the resulting checks into the
BitZ and BEEP opening. A sacrificed triple checks each one, alone or in a batch.

Recovery masks the Pallas and fp64 sum-check messages and uses committed bit pads for bridge sums,
row folds, and quotients. The binary gates, GKR, and ring-switch stages carry their own pad
corrections. Compact BEEP mixes 2,048 random pad words into the 32,768-word domain and salts the
Merkle leaves. The earlier dense masking profile gives each packed word a random partner through the
first fold.

[BitZ](https://eprint.iacr.org/2026/2141)'s reported instantiation in §7.3 omits zero knowledge.
[BEEP](https://eprint.iacr.org/2026/2930) §4.2 adapts Zook's folding and code switching without its
zero-knowledge layer. Earlier fixed-challenge rank experiments exercised selected BEEP disclosures.
Hinoki's masks require a joint hiding argument for the sampled rows, DEEP evaluations, final
message, and earlier transcript. The compact BEEP mask is the only place pads are shared, and its
hiding is unproven. It needs a rank lemma with a failure probability, and zero knowledge is then
statistical, not perfect.
