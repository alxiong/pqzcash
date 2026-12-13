# Packing and Commitment

Write $b_a \in \{0, 1\}$ for the bit at Boolean address $a \in \{0, 1\}^m$. For a field $T$ used in
the proof, its multilinear extension is

$$
\mathrm{W}_T(x) = \sum_{a \in \{0,1\}^m} b_a\, \mathrm{eq}_T(x, a), \qquad
\mathrm{eq}_T(x, a) = \prod_{k=0}^{m-1}
\begin{cases} 1 - x_k & \text{if } a_k = 0 \\ x_k & \text{if } a_k = 1 \end{cases}.
$$

The prover packs each group of 128 bits into one element of $B$. With $\beta_j$ the binary basis
element at bit position $j$, the packed word is $M_i = \sum_{j=0}^{127} b_{128i+j}\, \beta_j$. The
prover adds its committed pads and masks the message before encoding.

The prover interleaves the message into $L$ lanes. Each lane holds a polynomial in the additive FFT
basis, which the encoder evaluates on the expanded domain. At rate $\rho$, a message of $N$ words
yields $\frac{N}{\rho}$ field symbols in $\frac{N}{\rho L}$ rows. BLAKE3 hashes each row into a
Merkle leaf and the prover sends the root $R_0$.

The root and opening profile, including the compact mixer seed when present, determine two
evaluation points. The prover sends both evaluations in the encoder basis. These claims enter the
transcript before the circuit challenges and are authenticated by BEEP. They help pin the candidate
message in the list-decoding analysis.
