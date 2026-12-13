# Application Circuits and Reported Performance

The standard Orchard Action's variable-base multiplication uses the Halo 2 affine double-and-add
gadget. Its incomplete rounds use the Eisenträger–Lauter–Montgomery two-slope formula for $2A + P$,
eliding the intermediate $y$ coordinate of $A + P$. The final rounds use complete addition.
Recovery's $[\mathsf{ivk}]\, g_d$ uses incomplete ELM steps in the main loop and complete operations
at the boundaries. Its fixed-base multiplications, including Sinsemilla blinding, use four-bit
windows and complete addition in the last offset-correcting window.

The benchmark reuses a key. Synthesis measures advice generation. Proving includes binary witness
preparation and serialization. Peak memory footprint is sampled during proving.

Benchmarks on an M3 Pro, single-threaded:

| Circuit | Pallas backend | Synthesis | Prove (with zero knowledge) | Synthesis + prove | Decode + verify | Proof bytes | Peak memory footprint |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Recovery JoinSplit | Portable | 16.3 ms | 0.335 s | 0.351 s | 87 ms | 62,894 | 191 MiB |
| Recovery JoinSplit | ARM64 assembly | 13.8 ms | 0.330 s | 0.343 s | 86 ms | 63,054 | 241 MiB |
