# Magic Secret Sharing (MSS)

Magic Secret Sharing (MSS) is a quantum cryptographic protocol in which the
secret is the computational capability ("magic") of a quantum state rather than
its identity. This repository contains the Qiskit implementation and the
IBM Quantum hardware experiments reported in
[arXiv:2605.16614](https://arxiv.org/abs/2605.16614).

## Key idea

Any unauthorised party holds the maximally mixed state $I/2$, which carries zero
magic: no operation, free or otherwise, can extract computational advantage from
it. The authorised coalition reconstructs

$$P(\varphi)\lvert +\rangle, \qquad C(\varphi) = \frac{|\sin\varphi| + |\cos\varphi| - 1}{2},$$

enabling a logical $T$ gate by gate teleportation. Standard quantum secret
sharing protects the *identity* of a secret state; MSS protects the ability to
*compute* with it.

## Contents

- `(n-1,n)` threshold magic sharing from a GHZ state and a single phase gate
- Wigner-distance quantification of magic by linear programming against the
  single-qubit stabilizer polytope
- Tomographic reconstruction with parametric bootstrap uncertainties
- Phase-calibration diagnostics
- IBM Quantum hardware experiments (Heron r2)
- Application to multi-server blind quantum computation

## Results (ibm_marrakesh, 4096 shots, qubits 2/1/3)

| $\varphi$ | $C_{\rm theory}$ | $C(\rho_C)$ | $\sigma_C$ | Fidelity | $C(\rho_B)$ |
|---|---|---|---|---|---|
| $\pi/8$  | 0.153 | 0.128 | 0.016 | 0.973 | $<10^{-6}$ |
| $\pi/4$  | 0.207 | 0.194 | 0.016 | 0.959 | $<10^{-6}$ |
| $\pi/3$  | 0.183 | 0.159 | 0.016 | 0.965 | $<10^{-6}$ |
| $3\pi/4$ | 0.207 | 0.188 | 0.016 | 0.959 | $<10^{-6}$ |

Security holds in every run and was independently reproduced on a second qubit
assignment. The residual deficit in $C(\rho_C)$ is accounted for by depolarising
noise alone, to within $1.1\sigma$.

## Files

| File | Description |
|---|---|
| `mqss_complete_marrakesh_v2.ipynb` | Main experiment. Pinned qubit layout, tomography, LP computation of $C$, bootstrap uncertainties, phase diagnostic, paired delay test. |
| `mqss_complete_ibm_kingston.ipynb` | Second-backend comparison. Not a replication of the results above; retained as an independent dataset. |

## Reproducing

Requires `qiskit`, `qiskit-ibm-runtime`, `numpy`, `scipy`, `matplotlib`, and an
IBM Quantum account.

Run cells 2–17 for the standard protocol: circuit construction, layout pinning
(asserts that no SWAP routing is inserted), tomography, LP computation of $C$,
bootstrap, and the phase-calibration check. Raw counts are saved to disk
automatically so that the analysis can be re-run without further hardware time.

The hardware job identifier is given in the manuscript; the raw counts can be
retrieved from IBM Quantum with it.

## Citation

```bibtex
@article{Dutta2026MSS,
  title  = {Magic Secret Sharing: Threshold Control of Quantum Computational
            Power via GHZ Entanglement},
  author = {Dutta, Soumyojyoti and Tushar},
  journal = {arXiv:2605.16614 [quant-ph]},
  year   = {2026}
}
```

## License

Apache-2.0
