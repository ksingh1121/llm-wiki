# Leveraging Erasure Errors in Logical Qubits with Metastable 171Yb Atoms

**Summary**: Princeton demonstrates the first logical qubit circuits with erasure conversion in ¹⁷¹Yb, using a zone-based architecture with erasure-biased transport, an amplitude-robust CZ gate, and the [[4,2,2]] error-detecting code, achieving 1.9× logical error rate improvement from erasure information and logical qubit teleportation with adaptive ancilla selection.

**Sources**: erasure JT 2026.pdf

**Last updated**: 2026-04-25

---

## Citation

Bichen Zhang, Genyue Liu, Guillaume Bornet, Sebastian P. Horvath, Pai Peng, Shuo Ma, Shilin Huang, Shruti Puri, Jeff D. Thompson.
*Leveraging Erasure Errors in Logical Qubits with Metastable ¹⁷¹Yb Atoms.*
arXiv:2506.13724v1 (2025).

## Overview

This Princeton paper implements the first complete logical qubit circuits exploiting [[erasure-conversion]] in a zone-based [[atom-transport]] architecture. It closes the loop between the theoretical proposal (erasure conversion JT-SK 2022.pdf) and the basic experimental demonstration (high F gates and mcm JT 2023.pdf) by actually running logical qubit protocols with erasure-enhanced decoding.

## Zone-based architecture

The apparatus is divided into:
- **Storage zone**: atoms at rest in ³P₀ m-qubits
- **Gate zone**: atoms transported here for Rydberg CZ gates
- **Reservoir zone**: freshly loaded atoms (see [[continuous-loading-jt-2025]])

Atoms are transported using AODs controlled by an FPGA in real time. FPGA also handles mid-circuit measurement decisions and feedforward corrections.

## Transport error budget

Coherent atom transport with ³P₀ metastable qubits:
- **Trip time**: 2.5 ms per one-way trip
- **Combined dephasing + bit-flip error per trip**: < **6 × 10⁻⁴**

This low transport error is achieved by orienting the external bias field B₀ **perpendicular** to the AOD-generated synthetic field direction. In this geometry, transport perturbations cause bit-flip toward atom loss (erasure) rather than qubit dephasing, keeping the error model erasure-dominant throughout the circuit (source: erasure JT 2026.pdf).

## Amplitude-robust (AR) CZ gate

A new gate protocol designed to suppress sensitivity to UV intensity fluctuations:
- **Standard time-optimal (TO) gate**: ε ∝ (ΔI/I)²
- **Amplitude-robust (AR) gate**: ε ∝ (ΔI/I)⁴ (4th order suppression)
- Cost: AR gate uses 60% more time in the Rydberg state (more spontaneous emission events = more erasures)

Performance comparison:
| Gate | Fidelity | Erasure fraction |
|---|---|---|
| Time-optimal (TO) | **98.9(1)%** | ~15% |
| Amplitude-robust (AR) | **98.4(1)%** | **~31%** |

The AR gate's slightly lower fidelity is offset by its higher erasure fraction and robustness to intensity variation across the array.

## [[4,2,2]] error-detecting code results

The [[4,2,2]] code encodes 2 logical qubits in 4 physical qubits with distance 2 (detects any single error). Results with different post-selection levels:

| Post-selection | Logical state prep fidelity |
|---|---|
| Parity post-selection only | 0.981(2) |
| Parity + flag qubit | 0.990(1) |
| Parity + flag + erasure information | **0.995(1)** |

**Unconditional decoding**: adding erasure information to the decoder improves the logical error rate by **1.9×** compared to parity-only decoding. This is a direct demonstration that erasure information is useful beyond simple post-selection.

## Logical qubit teleportation

Quantum teleportation of a logical qubit between two [[4,2,2]] code blocks:
- Requires entangled resource state + Bell measurement on the ancilla block
- **Without erasure information**: success probability **0.771(9)**
- **With adaptive ancilla selection** (discard ancillas where erasures were detected, use only high-fidelity ancillas): success probability **0.802(8)**

The adaptive strategy exploits the known locations of erasure errors to preferentially use ancilla blocks that suffered no detectable errors, improving success probability.

## Erasure fraction measurement

The paper characterizes the full error budget of the logical circuits:
- Gate errors: ~31% detected as erasures (AR gate)
- Transport errors: biased toward erasures (> 90% of transport errors detectable)
- Measurement errors: predominantly detectable

Overall, the dominant logical error mechanism in the [[4,2,2]] code is physical gate errors; erasure detection converts most of these to detectable syndromes.

## Path to fault tolerance

The paper projects that the demonstrated physical error rates are approaching the fault-tolerance threshold for the surface code:
- Physical gate fidelity: 98.4–98.9%
- With erasure fraction ~30–95%: effective threshold ~ 4.15% (from erasure conversion JT-SK 2022.pdf)
- Required improvement: ~2–3× reduction in physical error rate to reach comfortable sub-threshold operation

With the atom replacement system (continuous loading JT 2025.pdf) providing unlimited circuit depth, the main remaining challenge is improving gate fidelity toward the 99%+ level.

## Related pages

- [[erasure-conversion]]
- [[metastable-qubit]]
- [[atom-transport]]
- [[quantum-error-correction]]
- [[rydberg-blockade]]
- [[ytterbium-171]]
- [[erasure-conversion-jt-sk-2022]]
- [[high-f-gates-and-mcm-jt-2023]]
- [[continuous-loading-jt-2025]]
