# Commitment tree rehashing

Each of the shielded pools' note commitment trees is rehashed.

For the Sapling, Orchard, and Ironwood pools that is needed for soundness. Sapling's tree is
hashed by a Pedersen hash, and Orchard's and Ironwood's by Sinsemilla. Neither is
collision-resistant against a discrete-logarithm-breaking adversary, who could then open a Merkle
path to a commitment that is not in the tree. Sprout's tree is hashed by SHA-256's compression
function, which such an adversary does not break, so for Sprout the rehashing is an optimization
to reduce circuit size.

The Sprout pool was *closed to note creation* at NU7, by [ZIP 2003](https://zips.z.cash/zip-2003).
We assume that the Sapling and Orchard pools have also been closed to note creation before
activation of the interim PQ shielded protocol. Therefore these rehashed trees are static, which
allows additional optimizations such as a Merkle cap and reduced tree depth.

The Ironwood pool's note commitment tree is also rehashed but remains dynamic. This can be
implemented as follows: immediately preceding the upgrade, nodes maintain a parallel
Ironwood-pool commitment tree using the new hash. That allows them to immediately switch over to
this rehashed tree at activation of the interim PQ shielded protocol.

The Merkle tree hash is BLAKE3, at every security level. It is the most efficient well-trusted hash
function to prove in a circuit, and its keyed mode takes a key with no additional compression,
which allows unique addressing of each hash.

A hash with a longer digest, such as BLAKE2b-384, was considered for the higher security levels
and is not used, for two reasons.

- **A longer digest would protect nothing that the leaves can use.** A leaf is a note commitment,
  or is made from one, and a note commitment of these pools is 256 bits or one field element. So a
  pool's resistance to collisions is bounded at about 128 bits by its commitments, and by its
  nullifiers, whatever the tree's hash.
- **Every hash in the trees has an address of its own**: its pool, its layer, and its position, in
  the key. So the number of targets is not multiplied across positions: an attack on one hash is no
  easier for there being many hashes in the trees. That is why they are addressed so.

This holds for the Ironwood pool's tree as well, though that tree still grows. Its leaves are note
commitments of one field element, and the statements cannot make a note commitment longer. A hash
added later has a position of its own, as every other has.

The hash of a proof's transcript is not affected: it is still chosen by the security level, so the
proof system is the same for these statements as for any other.

Define $\mathsf{MerkleRehashNode^{pool}} = \mathbb{B}^{{\kern-0.1em\tiny\mathbb{Y}}[32]}$.

The type of a leaf is chosen by the pool-specific statement, and is assumed to be a byte sequence.

We assume that $\mathsf{MerkleRehashDepth^{pool}} \leq 32$ for all pools, and so a 32-bit position
is sufficient to address all leaves.

It is used as follows:

$$
\mathsf{MerkleRehash^{pool}}(l, \mathsf{pos}, \mathsf{input}) =
    \textsf{BLAKE3.keyed\_hash}(\texttt{“Zcash ZIP XXXX ”} \;||\; \mathsf{poolid} \;||\;
      \mathsf{I2LEOSP}_{32}(l) \;||\; \mathsf{I2LEOSP}_{32}(\mathsf{pos}), \mathsf{input}, 32)
$$

where:

* $\texttt{XXXX}$ is to be filled in with the relevant ZIP number (four digits with leading
  zeros as necessary).
* $\mathsf{poolid}$ is a US-ASCII-encoded string $\texttt{“Sprout”}$, $\texttt{“Sapling”}$,
  $\texttt{“Orchard”}$, or $\texttt{“Ironwood”}$ padded to 9 bytes with zero bytes.
* $l$ is the height of the hash layer, counting from $0$ for the bottom layer of hashes that
  take two leaves as input, up to $\mathsf{MerkleRehashDepth^{pool}} - 1$ for the root hash.
* $\mathsf{pos}$ is the zero-based position of the node's leftmost descendant leaf, and
  $\mathsf{input}$ is the concatenation of the left and right child hashes (or leaves in the
  case of the bottom layer).

We also define the constant $\textsf{LEAF\_TAG} = \mathtt{0xFF}$, which is distinct from any
$l$ at a nonleaf node. This may be used as the $l$ input to $\mathsf{MerkleRehash}$ in order
to compress leaf nodes if needed.

Note: $l$ is not the layer number as defined in §3.8 ‘Note Commitment Trees’, which counts
from $0$ at the root. It is $\mathsf{MerkleRehashDepth^{pool}} - 1 - \mathsf{layer}$, which is
the same encoding convention used in Sapling, Orchard, and Ironwood's original note commitment
trees.
