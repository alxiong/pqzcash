# Integer Folds, Fingerprints, and GKR

Arrange the witness bits as a table $b_{i,j}$ and split the sum-check point into row and column
coordinates. The interpolation weights $a_i$ and $c_j$ come from the binary addresses of row $i$ and
column $j$. The witness evaluation has the form $\sum_j c_j \sum_i a_i\, b_{i,j}$. The bits in each
column select which row weights to add. With 17 row coordinates, the all-zero row has weight
$\prod_{k=0}^{16} (1 - r_{\mathrm{row},k})$ in every column.

## Native digits and fp64 coordinates

The native opening lifts each Pallas row weight $a_i$ to its canonical integer and splits it into
three digits in radix $D = 2^{86}$. For each column $j$ and digit position $k$, the fold is
$s_{j,k} = \sum_i d_{i,k}\, b_{i,j}$. With $2^{17}$ rows and 32 columns there are 96 sums, each below
$2^{103}$. The verifier receives these sums XORed with committed pads and checks their recomposition
in Pallas with auxiliary products.

$$
v = \sum_j c_j \big(s_{j,0} + D\, s_{j,1} + D^2 s_{j,2}\big).
$$

The fp64 opening lifts the two base-field coordinates of $a_i$ instead. It forms one sum per
coordinate for each arithmetic column. The prover sends these **row folds** XORed with committed
pads. These sums come from the evaluation point. The bridge sums $S_k$ came from the slot and weight
digits before the bit sum-check.

## Prime fingerprints and product checks

Recombining the bridge sums gives the claimed Pallas weighted sum, including the corrections for the
Pallas masks. The prover lifts that congruence to a bounded integer equality of the form
$U - V = kp$, where $p$ is the Pallas modulus and $k$ is the quotient. It binds the masked quotient
before the transcript samples three distinct 64-bit primes. A false fixed integer residual would
have to vanish modulo all three. Two more congruences check the fp64 terminal claim, one per
base-field coordinate, using the row folds, column weights, and the pad corrections. Each congruence
masks its own quotient.

Let $g$ generate $B^\times$, of order $2^{128} - 1$. The clear form of a row fold check is

$$
g^{s_{j,k}} = \prod_i \big(1 + (g^{d_{i,k}} - 1)\, b_{i,j}\big).
$$

The bounds keep the integer exponent below the group order. Recovery uses committed pad factors for
the masked row sums and auxiliary product trees for the bridge congruences. GKR batches the roots and
uses sum-check to move from parent products to child evaluations. The leaf factors are affine in
bits, so the endpoint is a binary weighted sum over witness and pad bits.
