# The OrchardToIronwood statement

The OrchardToIronwood statement spends notes of the Orchard pool without relying for its security on
the hardness of finding discrete logarithms, on one assumption: that nobody could find them while
notes could still be added to the pool.

Orchard notes were made before ZIP 2005 [\[ZIP-2005\]](#ref-zip2005), so the randomness of their
commitments is derived as Orchard derives it, from $\mathsf{rseed}$ and $\text{ρ}$ alone. That
leaves the address and the value out of the hash, and a commitment then binds a note less firmly
than the [IronwoodJoinSplit](statement-ironwood-joinsplit.md)'s does. So the statement takes the
note from the note's ciphertext, by decrypting it in the circuit with the spender's incoming
viewing key, as the [SaplingToIronwood statement](statement-sapling-recovery.md) does.

This page gives a first draft, from the study's working notes. It is not a specification, and
nothing about it has been proved. [What the model charges](#what-the-model-charges) is a first
count. [What is not settled](#what-is-not-settled) lists the points that are open.

## The mechanism

The pool's tree is [rehashed once](commitment-tree-hash.md), after the Orchard pool has been *closed
to note creation*. A leaf of the rehashed tree holds a note commitment with its ciphertext, as for
Sapling:

$$
\mathsf{MerkleLeafHash^{Orchard}}(\mathsf{pos}, \mathsf{cm}, \mathsf{ephemeralKey}, \mathsf{C}, \mathsf{rest}) =
    \mathsf{MerkleRehash^{Orchard}}(\textsf{LEAF\_TAG}, \mathsf{pos},\; \mathsf{cm} \;||\; \mathsf{ephemeralKey} \;||\; \mathsf{C} \;||\; \mathsf{rest})
$$

Here $\mathsf{C}$ is the first 52 bytes of the note's ciphertext, and $\mathsf{rest}$ is a
digest of its other bytes, by a hash that is not yet chosen. $\mathsf{MerkleRehash}$ and
$\textsf{LEAF\_TAG}$ are as on the [commitment tree's page](commitment-tree-hash.md).

The statement derives the ciphertext's key from an incoming viewing key, decrypts the 52 bytes,
computes the diversified base from the diversifier that they hold, and accepts only if the note that
they encode opens the commitment. The reasoning is on the [SaplingToIronwood
statement](statement-sapling-recovery.md#the-mechanism)'s page. As there, the authentication tag and
the memo are not checked.

## The statement

The notation, the types, and the inputs are the IronwoodJoinSplit's, and so are its conditions for
the keys, for each output, and for balance, with these changes.

- The outputs are Ironwood notes, and an output's $\text{ρ}$ is made from the input's nullifier by a
  [hash to the twist of Pallas](output-rho.md),
  $\text{ρ}^{\mathsf{new}}_j = \mathsf{HashToTwist}_x(\texttt{“Orchard”}, \mathsf{nf}^{\mathsf{old}}_j)$.
- Each input has the further auxiliary inputs
  $\mathsf{epk}_i \;{\small ⦂}\; \mathbb{P}^*$,
  $\mathsf{C}_i \;{\small ⦂}\; \mathbb{B}^{{\kern-0.1em\tiny\mathbb{Y}}[52]}$,
  $\mathsf{rest}_i \;{\small ⦂}\; \mathsf{MerkleRehashNode^{Orchard}}$, and
  $\mathsf{d}_i \;{\small ⦂}\; \mathbb{B}^{[88]}$.
- An input's diversified base $\mathsf{g_d}^{\mathsf{old}}_i$ is computed, and is not an auxiliary
  input.

$\mathsf{ChaCha20Block}_{\mathsf{K}}(c)$ is the ChaCha20 block of key $\mathsf{K}$, an all-zero
nonce, and counter $c$.

For each input $i \in \{1, 2\}$:

$$
\begin{array}{l}
\{\;\,   \text{let } \mathsf{ivk}_i = \mathsf{ivk\_int} \text{ if } \mathsf{internal}_i = 1, \text{ otherwise } \mathsf{ivk\_ext} \\
\wedge\; \text{let } \mathsf{K}_i = \mathsf{KDF^{Orchard}}\big([\mathsf{ivk}_i]\, \mathsf{epk}_i,\; \mathsf{repr}_{\mathbb{P}}(\mathsf{epk}_i)\big) \\
\wedge\; \text{let } \mathsf{P}_i = \mathsf{C}_i \oplus \text{the first 52 bytes of } \mathsf{ChaCha20Block}_{\mathsf{K}_\mathit{i}}(1) \\
\wedge\; \mathsf{P}_i = [\mathtt{0x02}] \;||\; \mathsf{LEBS2OSP}_{88}(\mathsf{d}_i) \;||\; \mathsf{I2LEOSP}_{64}(\mathsf{v}^{\mathsf{old}}_i) \;||\; \mathsf{rseed}^{\mathsf{old}}_i \\
\wedge\; \text{let } \mathsf{g_d}^{\mathsf{old}}_i = \mathsf{DiversifyHash^{Orchard}}(\mathsf{d}_i) \\
\wedge\; \text{let } \mathsf{pk_d}^{\mathsf{old}}_i = [\mathsf{ivk}_i]\, \mathsf{g_d}^{\mathsf{old}}_i \\
\wedge\; \text{let } \underline{\text{ρ}}^{\mathsf{old}}_i = \mathsf{I2LEOSP}_{256}(\text{ρ}^{\mathsf{old}}_i) \\
\wedge\; \text{let } \text{ψ}^{\mathsf{old}}_i = \mathsf{ToBase^{Orchard}}\big(\mathsf{PRF^{expand}_{rseed^{old}_\mathit{i}}}([\mathtt{0x09}] \,||\, \underline{\text{ρ}}^{\mathsf{old}}_i)\big) \\
\wedge\; \text{let } \mathsf{rcm}^{\mathsf{old}}_i = \mathsf{ToScalar^{Orchard}}\big(\mathsf{PRF^{expand}_{rseed^{old}_\mathit{i}}}([\mathtt{0x05}] \,||\, \underline{\text{ρ}}^{\mathsf{old}}_i)\big) \\
\wedge\; \text{let } \mathsf{cm}^{\mathsf{old}}_i = \mathsf{NoteCommit^{Orchard}_{rcm^{old}_\mathit{i}}}\big(\mathsf{repr}_{\mathbb{P}}(\mathsf{g_d}^{\mathsf{old}}_i), \mathsf{repr}_{\mathbb{P}}(\mathsf{pk_d}^{\mathsf{old}}_i), \mathsf{v}^{\mathsf{old}}_i, \text{ρ}^{\mathsf{old}}_i, \text{ψ}^{\mathsf{old}}_i\big) \\
\wedge\; \mathsf{cm}^{\mathsf{old}}_i \neq \bot \\
\wedge\; \text{let } \mathsf{leaf}_i = \mathsf{MerkleLeafHash^{Orchard}}\big(\mathsf{pos}_i, \mathsf{Extract}_{\mathbb{P}}(\mathsf{cm}^{\mathsf{old}}_i), \mathsf{repr}_{\mathbb{P}}(\mathsf{epk}_i), \mathsf{C}_i, \mathsf{rest}_i\big) \\
\wedge\; \big(\, \mathsf{v}^{\mathsf{old}}_i = 0 \;\vee\; (\mathsf{path}_i, \mathsf{pos}_i) \textsf{ is a valid Merkle path of depth } \mathsf{MerkleRehashDepth^{Orchard}} \textsf{ from } \mathsf{leaf}_i \textsf{ to } \mathsf{rt^{rehashed}} \,\big) \\
\wedge\; \mathsf{nf}^{\mathsf{old}}_i = \mathsf{DeriveNullifier_{nk}}(\text{ρ}^{\mathsf{old}}_i, \text{ψ}^{\mathsf{old}}_i, \mathsf{cm}^{\mathsf{old}}_i)
\;\}
\end{array}
$$

The auxiliary inputs $\mathsf{rseed}^{\mathsf{old}}_i$ and $\mathsf{v}^{\mathsf{old}}_i$ are the
IronwoodJoinSplit's, and here they are checked against the decrypted plaintext, so they and the
diversifier are not free. The derivations of $\text{ψ}$ and $\mathsf{rcm}$ are Orchard's. The
nullifier is the Orchard pool's own, so that a note spent before the pool was closed to note
creation cannot be recovered as well.

## Pinning the diversified base

Decryption fixes $\mathsf{rseed}$ and $\mathsf{v}$, but for a fixed $\mathsf{ivk}$ a free
$\mathsf{g_d}$ still changes the commitment's opening without changing $\mathsf{rcm}$. So
$\mathsf{g_d}$ has to be pinned. With it pinned, a note is a function of $\mathsf{ivk}$, the
ciphertext, and $\text{ρ}$, so each query to the hash that gives $\mathsf{rcm}$ has one opening to
try. With it free, an opening is a claw between that hash and Sinsemilla's part of the commitment,
and the argument would need an assumption about the second.

**By the diversifier**, which is the statement's way. The plaintext's diversifier gives the base:

$$
\mathsf{g_d}^{\mathsf{old}}_i = \mathsf{DiversifyHash^{Orchard}}(\mathsf{d}_i)
$$

$\mathsf{DiversifyHash^{Orchard}}$ is a hash to the Pallas curve. In a circuit it is three BLAKE2b
compressions for the hash to the field, two reductions, two simplified SWU maps to iso-Pallas, the
isogeny, and an addition. It needs of iso-Pallas only its equation's constants and the isogeny's
coefficients, if each mapped point is taken through the isogeny and the two are added on Pallas.
It is a new gadget, and the [hash to the twist](output-rho.md) uses the same map and isogeny.

**By the ephemeral key**, which is the alternative. A note under ZIP 212 has an ephemeral secret
that is derived from its $\mathsf{rseed}$, and the ephemeral key is that secret times the
diversified base:

$$
\begin{array}{l}
\{\;\,   \text{let } \mathsf{esk}_i = \mathsf{ToScalar^{Orchard}}\big(\mathsf{PRF^{expand}_{rseed^{old}_\mathit{i}}}([\mathtt{0x04}] \,||\, \underline{\text{ρ}}^{\mathsf{old}}_i)\big) \\
\wedge\; \mathsf{epk}_i = [\mathsf{esk}_i]\, \mathsf{g_d}^{\mathsf{old}}_i
\;\}
\end{array}
$$

That is a variable-base multiplication and a BLAKE2b compression, and it pins the base as well,
as a function of $\text{ρ}$. It is available here because every Orchard note is under ZIP 212
and so has a derived $\mathsf{esk}$. The
[SaplingToIronwood statement](statement-sapling-recovery.md#why-each-condition-is-there) has no
such choice: a Sapling note from before Canopy has no derived $\mathsf{esk}$, so that
statement pins the base by the diversifier.

With the base pinned by the diversifier, this equation binds nothing more: the
ephemeral key is in the leaf, and the diversifier gives the base. So the statement does not check
it, though a recipient's wallet does. A note that fails it alone is accepted, as the
SaplingToIronwood statement's page discusses for [notes that a receiver would
reject](statement-sapling-recovery.md#notes-that-a-receiver-would-reject). Computing the shared
secret as $[\mathsf{esk}]\, \mathsf{pk_d}$ without this check does not work: the shared secret
becomes free.

## An alternative that was not taken: the derivations alone

The statement could leave the ciphertext out. A leaf of the rehashed tree would then hold the note
commitment alone, the diversified base would be an auxiliary input as in the IronwoodJoinSplit, and
an input's conditions would be those above without the ciphertext's key, the decryption, and
$\mathsf{DiversifyHash}$.

That form binds a note less firmly. ZIP 2005 derives $\mathsf{rcm}$ from the whole note, with a
lead byte of its own. Orchard derives it from $\mathsf{rseed}$ and $\text{ρ}$, which leaves the
address and the value out of the hash. So a second opening of a commitment is a solution of an
equation whose two sides have independent inputs: one side is a hash of $\mathsf{rseed}'$, and the
other is a function of $\mathsf{g_d}'$ and $\mathsf{v}'$. A discrete-logarithm-breaking adversary
can look for a match between the two sides, which is a claw, at about $2^{126}$ work by the notes'
estimate. The note is still bound, but to that bound and not to the hash's collision resistance,
and an argument like ZIP 2005's cannot be made for it without a further heuristic, about
Sinsemilla's part of the commitment.

## What the model charges

The model counts the circuit from its operations, as it counts the
[IronwoodJoinSplit](statement-ironwood-joinsplit.md#what-the-model-charges). The table below is in
the same digits: Kishu's as its one proof has it, with multiplications
by <!--fig:ijs_kishu_route-->fingerprint<!--/fig-->. The floors differ in the hash of the rehashed
tree alone.

| Part | Operations | Digits, 170 bits | Digits, 147 bits |
|---|---|---|---|
| The keys, once | <!--fig:ijs_ops_keys-->four BLAKE2b compressions ($\mathsf{H^{ask}}$, $\mathsf{H^{nk}}$, $\mathsf{H^{rivk\_legacy}}$, $\mathsf{H^{rivk\_int}}$); 51 Sinsemilla chunks; two fixed-base multiplications ($[\mathsf{ask}]\, \mathcal{G}$ and $\mathsf{Commit^{ivk}}$'s randomness); four reductions of hash outputs<!--/fig--> | <!--fig:orchard_ironwood_keys_digits-->232,990<!--/fig--> | the same |
| The second incoming viewing key | <!--fig:ijs_ops_second_ivk-->one fixed-base multiplication<!--/fig--> | <!--fig:orchard_ironwood_second_ivk_digits-->17,272<!--/fig--> | the same |
| An input, but for its path (each of two) | <!--fig:orchard_ironwood_ops_input-->six BLAKE2b compressions ($\text{ψ}$, $\mathsf{rcm}$, the ciphertext's key, and three for $\mathsf{DiversifyHash}$); one ChaCha20 block; 109 Sinsemilla chunks; two fixed-base multiplications ($\mathsf{NoteCommit}$'s randomness and the nullifier's); two variable-base multiplications ($[\mathsf{ivk}]\, \mathsf{g_d}$ and $[\mathsf{ivk}]\, \mathsf{epk}$); one Poseidon over Pallas's base field, the nullifier's; two complete additions (of $\mathsf{cm}$ in the nullifier, and in $\mathsf{DiversifyHash}$); four reductions of hash outputs; 106 other multiplications over Pallas's base field ($\mathsf{DiversifyHash}$'s two maps and isogenies); three field elements' bits (two points' encodings, and the commitment's coordinate); one hash of the leaf<!--/fig--> | <!--fig:orchard_ironwood_level3_input_digits-->757,064<!--/fig--> | <!--fig:orchard_ironwood_input_digits-->713,912<!--/fig--> |
| An input's path (each of two) | <!--fig:sprout_ironwood_tree_height-->27<!--/fig--> levels of a tree that takes no more notes, from the leaf's hash | <!--fig:orchard_ironwood_level3_path_digits-->499,440<!--/fig--> | <!--fig:orchard_ironwood_path_digits-->158,993<!--/fig--> |
| An output's $\text{ρ}$ (each of two) | two BLAKE2b compressions and a reduction, for the hash to the field; and <!--fig:sprout_ironwood_rho_mults-->42<!--/fig--> field multiplications, for the map and the isogeny | <!--fig:orchard_ironwood_rho_digits-->81,293<!--/fig--> | the same |
| An output (each of two) | <!--fig:ijs_ops_output-->three BLAKE2b compressions ($\text{ψ}$, and two for $\mathsf{rcm}$); 109 Sinsemilla chunks; one fixed-base multiplication ($\mathsf{NoteCommit}$'s randomness); two reductions of hash outputs<!--/fig--> | <!--fig:orchard_ironwood_output_digits-->223,242<!--/fig--> | the same |
| Balance | a range check of each of the five values | <!--fig:orchard_ironwood_balance_digits-->110<!--/fig--> | the same |
| Dummy inputs, points of the curve, and canonical $\text{ρ}$ | <!--fig:orchard_ironwood_check_mults-->23<!--/fig--> field multiplications: one for $\mathsf{ak}$, five for each input's path and ephemeral key, and three for each of the outputs' four points; and a range check of each input's $\text{ρ}$ | <!--fig:orchard_ironwood_checks_digits-->2,125<!--/fig--> | the same |
| **Total** | | <!--fig:orchard_ironwood_level3_total_digits-->3,374,574<!--/fig--> | <!--fig:orchard_ironwood_total_digits-->2,607,376<!--/fig--> |

That is <!--fig:orchard_ironwood_level3_over_ijs_pct-->84<!--/fig-->% of the IronwoodJoinSplit's
digits at the 170-bit floor, and <!--fig:orchard_ironwood_over_ijs_pct-->116<!--/fig-->% at the
147-bit floor.

The counts are first ones, and several rest on choices that are not final:

- **The alternative by the derivations alone** is not counted. It is this circuit without the
  shared secret, the ciphertext's key, the ChaCha20 block, $\mathsf{DiversifyHash}$, and the leaf's
  ciphertext.
- **$\mathsf{DiversifyHash}$** is three BLAKE2b compressions and two reductions for its hash to the
  field, and <!--fig:diversify_hash_map_mults-->52<!--/fig--> field multiplications for each of its
  two maps with their isogenies, a count by hand that is taken from the [hash to the
  twist](output-rho.md)'s. No gadget for it has been written.
- **The ChaCha20 block**, **the leaf's hash**, and **the path** are as on the
  [SaplingToIronwood statement's page](statement-sapling-recovery.md#what-the-model-charges).
- **Not counted**: a point's encoding beyond its coordinate's bits, which is the sign of its other
  coordinate.

## What is not settled

- **An output's $\text{ρ}$.** The [hash to the twist](output-rho.md) has its own list of what is
  not settled.
- **The shape.** Two notes in and two Ironwood notes out is the IronwoodJoinSplit's shape, taken
  here so that the statements can be compared. It has not been decided for recovery.
- **The key binding.** Orchard's $\mathsf{Commit^{ivk}}$ is not binding against a
  discrete-logarithm-breaking adversary, so a witnessed $\mathsf{ivk}$ would give a note as many
  nullifiers as wanted. Balance needs the keys derived from $\mathsf{sk}$, as ZIP 2005's Recovery
  Statement has them and the IronwoodJoinSplit's conditions for the keys do. Whether a wallet's
  Orchard keys were all derived so is to be checked against ZIP 32.
- **The leaf's hash and the tree's**, and the tree's depth.
- **Closing the pool to note creation.** The Orchard pool is closed to deposits and still allows
  payments within it, which add notes. What consensus must enforce before this statement is used:
  that no note is added to the tree, and that the old protocol's spends are no longer accepted once
  their proofs and signatures can be forged.
- **Exceptional cases of Sinsemilla.** The IronwoodJoinSplit uses exception-excluding additions in
  Sinsemilla, with an argument about who has to hash a message that meets one. That argument is to
  be checked for notes that the Orchard circuit made.
- **The argument.** It is to have the shape of ZIP 2005's informal argument for the binding of note
  commitments. Before any argument, more attempts to break the mechanism.

## References

- <a id="ref-zip2005"></a>[ZIP-2005] Daira-Emma Hopwood, Jack Grigg. ZIP 2005: Ironwood Quantum
  Recoverability. <https://zips.z.cash/zip-2005>
- <a id="ref-zcash"></a>[Zcash] Daira-Emma Hopwood, Sean Bowe, Taylor Hornby, Nathan Wilcox. Zcash
  Protocol Specification. <https://zips.z.cash/protocol/protocol.pdf>
