# Magic Secret Sharing (MSS)

Magic Secret Sharing (MSS) is a quantum cryptographic protocol where the secret is the computational capability (“magic”) of a quantum state rather than its identity. This repository contains Qiskit implementations, simulations, and IBM Quantum hardware experiments for threshold-controlled sharing of non-stabilizer resources.

## Features

- GHZ-based \((n-1,n)\) threshold magic sharing
- Phase-gate magic injection
- Wigner-distance magic quantification
- IBM Quantum hardware experiments
- Non-Markovian magic revival analysis
- Applications to blind quantum computation (BQC)

## Key Idea

Unauthorized parties locally obtain the maximally mixed state \(I/2\), which contains zero magic resource. Authorized coalitions reconstruct the non-stabilizer state:

\[
P(\phi)|+\rangle
\]

enabling non-Clifford quantum computation.

## Repository Structure

```text
src/              Core MSS implementations
notebooks/        Simulations and experiments
hardware/         IBM Quantum execution scripts
tomography/       State reconstruction utilities
plots/            Figures and analysis
