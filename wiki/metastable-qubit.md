# Metastable Qubit

**Summary**: The metastable ³P₀ state of ¹⁷¹Yb provides a qubit manifold (m-qubit) that is completely invisible to optical cooling and imaging operations, has coherence times T₁ = 23 s, and encodes errors from Rydberg gates predominantly as detectable erasures, making it the foundation of the erasure conversion approach to fault-tolerant quantum computing.

**Sources**: high F gates and mcm JT 2023.pdf, erasure conversion JT-SK 2022.pdf, mcm omg AK 2023.pdf, high F entanglement AK 2025-26.pdf, erasure JT 2026.pdf, omg JC 2022.pdf

**Last updated**: 2026-04-25

---

## The ³P₀ metastable state

In ¹⁷¹Yb, the ³P₀ state has:
- **Lifetime in ¹⁷⁴Yb**: formally infinite (J = 0 → 0 electric-dipole forbidden in all orders)
- **Effective lifetime in ¹⁷¹Yb**: τ ≈ 20 s, shortened by hyperfine mixing of ³P₀ and ¹P₁ induced by the I = 1/2 nuclear spin. This hyperfine mixing is the same effect that makes the ¹⁷¹Yb clock transition weakly allowed (enabling the optical clock) and gives rise to the unique properties of ¹⁷¹Yb among Yb isotopes.
- **Electronic spin**: J = 0, so the nuclear spin I = 1/2 is the only angular momentum. Same as ¹S₀, no hyperfine coupling.

## The m-qubit

The m-qubit is defined by:
- |0⟩ = |³P₀, mF = +1/2⟩
- |1⟩ = |³P₀, mF = −1/2⟩

Coherence properties measured by Princeton (source: high F gates and mcm JT 2023.pdf):
- **T₁** = 23(14) s (spontaneous emission from ³P₀)
- **T₂*** = 0.92(2) s (magnetic-noise limited)
- **T₂ (echo)** = (not separately quoted; T₂* already long)
- **Single-qubit gate fidelity**: 99.90(1)%

Coherence properties from JILA omg paper (source: mcm omg AK 2023.pdf):
- **T₂** = 7.2(6) s
- **Single-qubit gate fidelity (Fm)**: 99.12(4)%

The m-qubit's T₂* is shorter than the g-qubit (12 s) because the ³P₀ state has a very slight magnetic-field sensitivity (through hyperfine mixing), but still far longer than typical gate times.

## Complete immunity to optical operations

Atoms in ³P₀ are completely invisible to all standard laser cooling and imaging operations:
- The ³P₀ → ¹S₀ electric dipole transition is forbidden (J = 0 → 0 in both states, no parity change at this order)
- The 556 nm ³P₁ line and 399 nm ¹P₁ line do not connect ³P₀ to any bright state accessible within a short gate time
- 759 nm tweezer light and 532 nm tweezer light are far from any ³P₀ transitions

This means atoms shelved in ³P₀ are **completely spectator** during:
- MOT loading and cooling
- Tweezer array reconfiguration
- Nuclear spin qubit operations (g-qubit gates)
- Imaging of ancilla qubits in ¹S₀

This is the operational core of the [[omg-architecture]] and [[midcircuit-measurement]].

## Rydberg excitation from ³P₀

Single-photon UV excitation at **302 nm** connects ³P₀ → 6sns ³S₁ Rydberg states. This is qualitatively different from the two-photon scheme used for the g-qubit (¹S₀ → Rydberg via an intermediate state):
- **Simpler excitation**: single-photon avoids intermediate-state scattering
- **Faster Rabi frequencies**: Ω = 2π × 1.6 MHz achieved with only 6 mW UV (source: high F gates and mcm JT 2023.pdf)
- **Erasure-dominant errors**: Rydberg decay channels are predominantly to ¹S₀ (detectable) rather than back to ³P₀ (non-detectable)

At n = 59, the used Rydberg state is 6s59s ³S₁ F = 3/2 (source: high F gates and mcm JT 2023.pdf).

## Two-qubit gate performance

| Parameter | Value | Source |
|---|---|---|
| Gate type | CZ via Rydberg blockade | — |
| Rydberg state | 6s59s ³S₁ F = 3/2 at n = 59 | high F gates and mcm JT 2023.pdf |
| Rabi frequency Ω/2π | 1.6 MHz | high F gates and mcm JT 2023.pdf |
| UV power | 6 mW | high F gates and mcm JT 2023.pdf |
| CZ fidelity (RB) | 98.0(1)% | high F gates and mcm JT 2023.pdf |
| Erasure fraction detected | ~33% | high F gates and mcm JT 2023.pdf |
| Conditional error (no erasure) | 1.3(1)% | high F gates and mcm JT 2023.pdf |
| Loss-detected fidelity (JILA 2025) | 99.78(4)% | high F entanglement AK 2025-26.pdf |

## Erasure dominance

The reason the m-qubit is so powerful for erasure conversion: when the UV excitation drives an atom to the Rydberg state |r⟩ and it spontaneously decays, ~95% of decays go to ¹S₀ (detectable bright state), not back to ³P₀. These atoms "light up" in 399 nm imaging in 20 µs. See [[erasure-conversion]] for full analysis.

## Related pages

- [[ytterbium-171]]
- [[omg-architecture]]
- [[erasure-conversion]]
- [[nuclear-spin-qubit]]
- [[rydberg-blockade]]
- [[midcircuit-measurement]]
- [[high-f-gates-and-mcm-jt-2023]]
- [[erasure-conversion-jt-sk-2022]]
