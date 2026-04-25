# Trapping Alkaline Earth Rydberg Atoms in Optical Tweezer Arrays

**Summary**: Demonstrates that ytterbium Rydberg states (n ≥ 60) are stably trapped in conventional 532 nm optical tweezers via the Yb⁺ ion-core polarizability, extending Rydberg lifetime by 4× and achieving coherence exceeding the free-atom Rydberg lifetime, resolving a key obstacle for Rydberg-based quantum computing with alkaline-earth atoms.

**Sources**: rydberg-excitations JT 2022.pdf

**Last updated**: 2026-04-25

---

## Citation

J. T. Wilson, S. Saskin, Y. Meng, S. Ma, R. Dilip, A. P. Burgers, J. D. Thompson.
*Trapping Alkaline Earth Rydberg Atoms in Optical Tweezer Arrays.*
Physical Review Letters **128**, 033201 (2022).

## Problem addressed

For alkali Rydberg atoms (Rb, Cs), the ponderomotive potential of the Rydberg electron in a focused laser beam is **anti-trapping**: the highly delocalized electron is pushed out of the high-intensity region. This forces experimenters to turn off the optical trap during Rydberg excitation pulses, causing:
- Atom loss (atoms are not trapped during the gate)
- Motional heating as atoms fall and are recaptured
- Finite gate duration limited by how long atoms survive untrapped

Alkaline-earth-like atoms (Yb, Sr) have a second advantage: the **Yb⁺ ion core** has its own large polarizability, α_c ≈ 107 a.u. at 532 nm. For large enough n, this ion-core trapping potential exceeds the ponderomotive anti-trapping.

## Key physics

The total trap potential for a Rydberg atom in the tweezer is:

U_total = U_core + U_ponderomotive = −α_c I / (2ε₀c) + (e²/4mω²) I / (2ε₀c)

where U_core ∝ α_c (independent of n) and U_ponderomotive ∝ (n*)² (grows with n). For sufficiently small n, the ponderomotive term dominates and the atom is anti-trapped; above a crossover n_c ≈ 60, the ion-core term wins and the atom is trapped.

The paper uses the **6sns ³S₁ Rydberg series** (quantum defect δ ≈ 4.438, first identification of this series) for ¹⁷⁴Yb (no nuclear spin, spinless). The ³S₁ character is confirmed by the tensor light shift from the ponderomotive potential in the related ³P₂ states.

## Key results

- **Trapped Rydberg lifetime** at n = 75: **108 µs** (vs. 28 µs free lifetime → 4× enhancement)
- **Coherence time T₂ (Hahn echo)**: **59 µs** at n = 75 — exceeding the untrapped lifetime
- **Rydberg series identified**: 6sns ³S₁ (F = 1 in ¹⁷¹Yb)
- **Ion-core polarizability**: α_c ≈ 107 a.u. at 532 nm (measured from trap frequency in Rydberg state)
- **Crossover n_c**: n ≥ 60 gives net trapping at 532 nm trap depth ~0.3 mK

### Magic trapping condition
A specific magic trapping condition is identified for a ³S₁/³P₀ Rydberg pair: the differential light shift between these two Rydberg levels is < 10 kHz on top of a 1.4 MHz trap depth. This is the "Rydberg magic wavelength" condition and is important for operations involving the clock transition in the Rydberg manifold.

### Tensor light shift
For ³P₂ states (J = 2), a tensor component of the ponderomotive light shift is observed. This provides a direct measurement of the Rydberg electron contribution to the trap potential and confirms the physical picture.

## Implications

This result removes the primary obstacle for Rydberg-based quantum computing with alkaline-earth atoms:
- Trap can remain on during Rydberg excitation → no atom loss
- Extended coherence enables longer gate pulses and multi-step protocols
- Opens path to circular Rydberg states (which require very long coherence) and cryogenic platforms

All subsequent gate experiments in this wiki (PhysRevX.12.021028, s41586-023-06438-1, PhysRevX.15.011009) rely on this foundational result.

## Related pages

- [[rydberg-atoms]]
- [[ion-core-transitions]]
- [[ytterbium-171]]
- [[rydberg-blockade]]
- [[magic-wavelength]]
- [[mqdt]]
