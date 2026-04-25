# Erasure Conversion for Fault-Tolerant Quantum Computing in Alkaline Earth Rydberg Atom Arrays

**Summary**: A theoretical proposal showing that encoding ¹⁷¹Yb qubits in the ³P₀ metastable state converts ~95% of gate errors into detectable erasures, raising the surface code fault-tolerance threshold from 0.937% to 4.15% and halving the physical qubit overhead required for a given logical error rate.

**Sources**: erasure conversion JT-SK 2022.pdf, erasure conversion JT-SK 2022 SM.pdf

**Last updated**: 2026-04-25

---

## Citation

Yue Wu, Shimon Kolkowitz, Shruti Puri, Jeff D. Thompson.
*Erasure Conversion for Fault-Tolerant Quantum Computing in Alkaline Earth Rydberg Atom Arrays.*
Nature Communications **13**, 4657 (2022).

(Note: erasure conversion JT-SK 2022 SM.pdf is the supplementary material for this paper.)

## Core proposal

The dominant error mechanism in Rydberg-blockade two-qubit gates is **spontaneous decay** of the Rydberg state during the gate. In standard qubit encodings (¹S₀ nuclear spin), this decay typically depolarizes the qubit — a Pauli error with unknown type and location.

The proposal: encode qubits in the **³P₀ metastable nuclear spin** instead of the ¹S₀ ground state. Gates are then driven by single-photon UV excitation (³P₀ → 6sn s ³S₁). When the Rydberg state decays, where does the atom end up?

## Error channel analysis

Decay channels from the Rydberg state during a ³P₀-based gate (source: erasure conversion JT-SK 2022.pdf):

| Decay channel | Fraction | Final state | Detectable? | Error type |
|---|---|---|---|---|
| Blackbody radiation (BBR) to ¹S₀ | ~61% | Ground state (bright) | Yes (399 nm imaging) | Erasure |
| Radiative decay to ¹S₀ | ~34% | Ground state (bright) | Yes (399 nm imaging) | Erasure |
| Decay back into ³P₀ qubit manifold | ~5% | Qubit space | No | Pauli error |

Total erasure fraction: **Re ≈ 0.95** theoretically; accounting for detection efficiency, **Re ≈ 0.98** is achievable.

Erasure detection: atoms that decayed to ¹S₀ (the bright ground state) scatter strongly on the 399 nm ¹P₁ transition, appearing bright in a 20 µs imaging pulse. Atoms remaining in ³P₀ appear dark.

## Surface code simulations

Circuit-level Monte Carlo simulations of the surface code with mixed Pauli + erasure noise (source: erasure conversion JT-SK 2022.pdf):

### Threshold improvement

| Re (erasure fraction) | Surface code threshold |
|---|---|
| 0 (pure Pauli, standard) | 0.937% |
| 0.5 | ~1.7% |
| 0.9 | ~3.0% |
| 0.98 | **4.15%** |

4.4× improvement in threshold. This means the platform can tolerate ~4× higher physical gate error rates and still achieve fault-tolerant computation.

### Resource reduction

Sub-threshold logical error rate comparison at fixed physical error rate:
- Erasure-enhanced d = 5 code (Re = 0.98): logical error rate suppression exponent ν ≈ 4.35
- Pure Pauli d = 7 code: equivalent ν ≈ 4.35
- Conclusion: the erasure-enhanced d = 5 code achieves the same performance as a pure-Pauli d = 7 code using only ~(5/7)² ≈ **half the physical qubits**

## Fast erasure detection

The proposed detection scheme:
1. Apply a 20 µs 399 nm pulse after each gate cycle
2. Atoms that decayed to ¹S₀ scatter ~50 photons (bright); atoms in ³P₀ scatter zero (dark)
3. Single-photon detection (EMCCD or SPAD array) distinguishes bright from dark in real time
4. Location of erasure recorded for decoder

The short detection time (20 µs) is compatible with syndrome extraction circuits that run on ~ms timescales.

## Experimental realization

This proposal was experimentally confirmed in high F gates and mcm JT 2023.pdf (Princeton, 2023), which demonstrated:
- ³P₀ qubits with T₁ = 23 s
- Two-qubit gate fidelity 98.0%
- Mid-circuit erasure detection with fidelity 0.986
- Detected erasure fraction ~33% (limited by single-photon detection efficiency; estimated true fraction ~60%)

The full logical qubit circuit with erasure correction was demonstrated in erasure JT 2026.pdf (Princeton, 2025).

## Significance

This paper provided the theoretical roadmap that drove the entire experimental program toward the ³P₀ metastable qubit encoding. It showed that a platform-specific error structure (erasure-dominant) could dramatically relax fault-tolerance requirements, making near-term fault-tolerant computing more achievable.

## Related pages

- [[erasure-conversion]]
- [[metastable-qubit]]
- [[quantum-error-correction]]
- [[ytterbium-171]]
- [[rydberg-blockade]]
- [[high-f-gates-and-mcm-jt-2023]]
- [[erasure-jt-2026]]
