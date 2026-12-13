# Key Generation and Witness Synthesis

Key generation runs the circuit's `configure` and a static synthesis pass to assemble its layout.
Hinoki compiles the PLONKish layout into a `Relation` with Pallas equations, products of
expressions, lookup checks, public input bindings, and a recipe for deriving witness slots. The
compiler resolves copies through shared cells. The compiled key is reusable across proofs and binds
the layout to the transcript.

A slot `Slot { bit, width }` gives the starting bit index $u$ and the width $w$ of a value in the
witness. The corresponding Pallas value is $\sum_{k=0}^{w-1} 2^k\, b_{u+k}$. For instance, the bits
$(1, 1, 0, 1)$ in increasing index order encode 11. The equations refer to values decoded from
these slots.

For each proof, Halo 2 runs synthesis and retains the advice cells that the compiled relation
reads. Hinoki evaluates the witness recipe, packs the derived values and binary trace into one bit
array, and pads it to the grid selected by the key.
