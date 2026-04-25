# Erasure Conversion

**Summary**: Erasure conversion transforms dominant gate errors (Rydberg state decay) into detectable "erasure" errors at known locations, dramatically improving fault-tolerance thresholds — from 0.937% to 4.15% for the surface code — by encoding qubits in the metastable ³P₀ state of ¹⁷¹Yb.

**Sources**: erasure conversion JT-SK 2022.pdf, high F gates and mcm JT 2023.pdf, erasure JT 2026.pdf, high F entanglement AK 2025-26.pdf

**Last updated**: 2026-04-25

---

## What are erasure errors?

In quantum error correction, errors fall into two broad categories:
- **Pauli errors**: The qubit remains in the qubit subspace but acquires an unknown X, Y, or Z error. The decoder must infer the location from syndrome measurements.
- **Erasure errors**: The qubit leaves the qubit subspace to a detectable state. The location of the error is known, so the decoder only needs to determine the error type (not location).

Erasure errors are far easier to correct: for the surface code, the threshold under pure erasures is ~50% (limited by percolation), compared to ~1% for Pauli errors. Even a partial erasure fraction Re substantially helps, with the surface code threshold increasing from ~0.94% for Re = 0 to ~4.15% for Re = 0.98 (source: erasure conversion JT-SK 2022.pdf).

## The 171Yb erasure scheme

The proposal (source: erasure conversion JT-SK 2022.pdf) encodes qubits in the **nuclear spin of the ³P₀ metastable state**:

- |0⟩ = |³P₀, mF = +1/2⟩
- |1⟩ = |³P₀, mF = −1/2⟩

The dominant two-qubit gate error mechanism is **Rydberg state decay** during the gate (the atom spontaneously decays from |r⟩ during the UV Rydberg excitation). What happens to the atom after decay determines whether the error is an erasure:

| Decay channel | Fraction | Final state | Detectable? |
|---|---|---|---|
| Blackbody radiation (BBR) to ¹S₀ | ~61% | ¹S₀ (bright) | Yes — atom visible to 399 nm imaging |
| Radiative decay to ¹S₀ | ~34% | ¹S₀ (bright) | Yes |
| Decay back to ³P₀ qubit manifold | ~5% | ³P₀ (qubit) | No — Pauli error |

Total detectable fraction: ~95%, giving an erasure fraction Re ≈ 0.98 in practice (accounting for some detection inefficiency). Atoms that decay to ¹S₀ are detected by rapid 399 nm fluorescence imaging (20 µs, fidelity 0.986) (source: high F gates and mcm JT 2023.pdf).

## Surface code improvement

Monte Carlo simulations (source: erasure conversion JT-SK 2022.pdf) show that with Re = 0.98:
- **Threshold** increases from 0.937% (standard depolarizing) to **4.15%** — a 4.4× improvement
- **Sub-threshold suppression**: logical error rate exponent increases from ν = 3 (d=5, Pauli) to ν ≈ 4.35, equivalent to a pure-Pauli code of distance d = 7 using only d = 5 physical qubits (~half the resources)

## Experimental realization

The first experimental demonstration (source: high F gates and mcm JT 2023.pdf, Princeton, 2023):
- Metastable ³P₀ qubit with T₁ = 23(14) s, T₂* = 0.92(2) s
- Two-qubit CZ gate fidelity: **98.0(1)%** via randomized benchmarking
- Erasure detection: 20 µs 399 nm imaging with fidelity 0.986
- Detected erasure fraction: ~33% (limited by single-photon detection efficiency; estimated true fraction ~60%)
- Conditional gate error (no erasure detected): ε_c = 1.3(1) × 10⁻²
- Additional finding: erasure probability is asymmetric — P(erasure | |11⟩) > 15× P(erasure | |00⟩), providing further bias for decoders

## Logical qubits with erasure

The first logical qubit circuits with erasure conversion (source: erasure JT 2026.pdf, Princeton, 2025):
- **[[4,2,2]] error-detecting code**: logical state prep fidelity 0.981 (parity post-selection) → 0.990 (with flag qubit) → 0.995 (with erasure information)
- 1.9× improvement in unconditional logical error rate from erasure information
- Logical qubit teleportation success probability improved from 0.771 to 0.802 by adaptive ancilla selection (discard ancillas with erasures)

Loss-detected gate fidelity in the JILA platform (source: high F entanglement AK 2025-26.pdf): 99.78(4)% for m-qubit, with >90% of Rydberg decay detected as atom loss.

## Error asymmetry and biased erasure

Princeton found that the amplitude-robust (AR) CZ gate biases errors toward erasures even more strongly than the standard gate. The AR gate (source: erasure JT 2026.pdf) spends 60% more time in the Rydberg state (more decay events = more erasures), with ~31% of gate errors detected as mid-circuit erasures.

## Related pages

- [[ytterbium-171]]
- [[metastable-qubit]]
- [[omg-architecture]]
- [[quantum-error-correction]]
- [[rydberg-blockade]]
- [[erasure-conversion-jt-sk-2022]]
- [[high-f-gates-and-mcm-jt-2023]]
- [[erasure-jt-2026]]
