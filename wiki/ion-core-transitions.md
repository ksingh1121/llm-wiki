# Ion-Core Transitions

**Summary**: The Yb⁺ ion-core transitions (6s → 6p at 369 nm) can be driven optically while the outer electron is in a Rydberg state, creating a light shift on |r⟩ that suppresses Rydberg excitation with ~100× less power than ground-state addressing and enabling local single-qubit gate control.

**Sources**: ion core JT 2022.pdf, rydberg-excitations JT 2022.pdf, rydberg modelling JT 2025.pdf

**Last updated**: 2026-04-25

---

## Physical mechanism

In alkaline-earth-like Rydberg atoms like ¹⁷¹Yb, when the outer electron is in a high-n Rydberg orbital, the inner electron (the Yb⁺ core) retains its own electronic structure. The Yb⁺ transitions:
- **6s → 6p₁/₂**: wavelength 369 nm, linewidth Γ_ion = 2π × 19.6 MHz
- **6s → 6p₃/₂**: wavelength 329 nm

These transitions are accessible while the atom is in the Rydberg state |r⟩, because the Rydberg electron (radius ∝ n² ≈ thousands of Bohr radii) is far from the ion core and does not significantly perturb it.

## Light shift on the Rydberg state

Illuminating a Rydberg atom at 369 nm creates an AC Stark shift on |r⟩:

δE_r = α_core(369 nm) × I / (2ε₀c)

where α_core is the Yb⁺ 6s polarizability at 369 nm. This is distinct from a light shift on the ground state |g⟩ because it directly shifts the Rydberg level rather than the ground level.

The dipole matrix element for the ion-core transition scales as (n*)^(−3/2), so the achievable light shift decreases with n. For n = 59–75, the ion-core approach still offers a large advantage.

## Power efficiency advantage

For local gate addressing (e.g., switching a CZ gate on/off by adding a light shift to one atom), the required intensity for a given gate error rate ε scales differently depending on whether you shift |g⟩ or |r⟩:

| Addressing method | Required intensity scaling |
|---|---|
| Ground-state light shift (standard) | I_c ∝ 1/ε³ |
| Ion-core Rydberg light shift | I_c ∝ 1/ε² |

This gives an **estimated >100-fold reduction** in required intensity for ε = 10⁻³ (source: ion core JT 2022.pdf). At 600 W/cm² (equivalent to 1.3 µW in a diffraction-limited 532 nm spot, far below the power needed for ground-state addressing), Rydberg excitation was suppressed to leave **98.7(2)% ground-state population** (source: ion core JT 2022.pdf).

## Autoionization satellites

At specific detunings Δ from the Yb⁺ 6s → 6p₁/₂ transition, the core-excited state can resonantly couple to autoionizing states (doubly-excited configurations). At one such satellite resonance, the photon scattering rate is **suppressed by a factor of 34** compared to the off-resonance background (source: ion core JT 2022.pdf). This "dark" resonance allows even lower scattering errors when gate control is applied, at the cost of operating at a specific detuning.

## Experimental demonstration (Princeton, PRX Quantum 2022)

Key results (source: ion core JT 2022.pdf):
- Rydberg excitation suppressed to 1.3% leakage at 600 W/cm², Δ = −5 GHz from Yb⁺ line
- Bell state fidelity with gate active: F > 0.948(12) (lower bound)
- Bell state fidelity with control field (gate off): F = 0.978(3)
- Demonstrates gate **on/off ratio**: excitation present without control, suppressed with control
- n-dependent scaling of transition frequency and linewidth directly measured

This paper introduced the ion-core addressing technique and directly underpins the zone-based and midcircuit architectures of subsequent experiments.

## Gate implications

The ion-core light shift technique is the primary mechanism for:
1. **Local addressing**: selectively suppress Rydberg excitation in unwanted atoms without perturbing the global Rydberg laser
2. **Gate switching**: turn individual CZ gates on and off in a multi-atom array
3. **Scalable architectures**: avoids the need for tightly focused, independently controlled UV addressing beams per atom

See [[rydberg-blockade]] for how this fits into gate protocols, and [[rydberg-modelling-jt-2025]] for how it combines with improved Rydberg state selection for 99.4% gates.

## Related pages

- [[rydberg-atoms]]
- [[rydberg-blockade]]
- [[ytterbium-171]]
- [[mqdt]]
- [[ion-core-jt-2022]]
