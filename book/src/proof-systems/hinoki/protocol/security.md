# Security

Hinoki is an experimental backend behind `unstable-hinoki`. The prototype has hash-based polynomial
commitments and openings without an ECDLP assumption. The parameter analysis uses Johnson-based BEEP
query bounds and proof-of-work budgets. These bounds rest on [Theorem 4.6 of
BEEP](https://eprint.iacr.org/2026/2930), which holds at the Johnson radius. BitZ itself uses
unique decoding at 128 bits. The analysis estimates about 128 bits of classical security in the
random-oracle model. The two query stages give about 111 bits each, and 18-bit grinding supplies the
rest. Other rounds use up to 17 bits of proof of work to reach the same level. The three fingerprint
primes give about 168 bits. Coefficients are reduced modulo the Pallas modulus first, so the
residual stays under 280 bits and at most four such primes divide it. A composed analysis still
needs to establish round-by-round soundness, end-to-end classical security, and zero knowledge.
