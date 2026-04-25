# Magic Wavelength

**Summary**: A magic wavelength is a trapping laser wavelength at which the differential AC Stark shift between two qubit states vanishes, enabling state-independent trapping and high-fidelity qubit operations independent of trap depth.

**Sources**: narrow-line-cooling JT 2019.pdf, nuclear spin qubit JT 2022.pdf, mcm omg AK 2023.pdf, high F gates and mcm JT 2023.pdf

**Last updated**: 2026-04-25

---

## Concept

The AC Stark shift of an atomic level in an optical trap scales as α(ω) × I, where α(ω) is the dynamic polarizability and I is the intensity. For a qubit defined by two states |0⟩ and |1⟩, the differential light shift is:

Δν = (α₀(ω) − α₁(ω)) × I / h

At a **magic wavelength**, α₀(ω) = α₁(ω), so Δν = 0 regardless of trap depth or position. This eliminates:
- Inhomogeneous dephasing across an array (different trap depths due to intensity variation)
- Motional dephasing (coupling between qubit frequency and motional state)
- Light-shift-induced phase errors during gates

## Magic wavelengths in 171Yb

Several distinct magic conditions have been identified for different transitions in ¹⁷¹Yb:

### 532 nm — imaging and ¹S₀/³P₁ trapping

The 532 nm wavelength is magic for the ¹S₀ ground state trapping because the differential light shift of the ³P₁ (mJ = 0) excited state is only **1.6% of the ground-state trap depth** (source: narrow-line-cooling JT 2019.pdf). This near-magic condition enables [[narrow-line-cooling]] in the trap without significant perturbation of the trap potential. It is not a true magic wavelength for the qubit transition but is magic enough for imaging.

At 532 nm, the Yb⁺ ion-core polarizability α_c ≈ 107 a.u. (source: rydberg-excitations JT 2022.pdf), which is the dominant contribution to trapping of Rydberg states (see [[rydberg-atoms]]).

### 486.78 nm — Princeton nuclear spin imaging

Princeton discovered that 486.78 nm is magic for the F' = 3/2, |mF'| = 1/2 excited state of the ³P₁ transition in ¹⁷¹Yb (source: nuclear spin qubit JT 2022.pdf). This enables high-fidelity imaging of the nuclear spin qubit with:
- 25 ms imaging at **98.8(3)% combined fidelity/survival**
- Minimal differential light shift between the two mF = ±1/2 ground states during imaging

The discovery of this magic wavelength was a key enabling result of the Princeton ¹⁷¹Yb paper (source: nuclear spin qubit JT 2022.pdf).

### 759 nm — g and m qubit joint magic

The 759 nm wavelength is simultaneously magic for both the **g-qubit** (¹S₀ nuclear spin) and the **m-qubit** (³P₀ nuclear spin) (source: mcm omg AK 2023.pdf). Because neither ¹S₀ nor ³P₀ has a J-dependent differential light shift between mF = ±1/2 states at this wavelength, both qubit types experience identical trapping potentials regardless of trap depth.

This is the key enabling condition for the JILA omg architecture and yields:
- T₂* = 12(2) s for the g-qubit (vs. ~3.7 s in the 532 nm trap)
- Coherence times no longer limited by trap-depth inhomogeneity
- Elimination of the differential light shift on the clock transition qubit (o-qubit)

See [[omg-architecture]].

### Magic trapping for Rydberg states

For the 6sns ³S₁ Rydberg series, the trapping potential arises from competition between the Yb⁺ ion-core polarizability (trapping, ∝ n⁰) and the ponderomotive anti-trapping of the Rydberg electron (∝ n*²). At 532 nm, a magic trapping condition for specific ³S₁/³P₀ Rydberg pairs occurs where the differential light shift is < 10 kHz on top of a 1.4 MHz trap depth (source: rydberg-excitations JT 2022.pdf). For n ≥ 60, the net potential is trapping.

## Practical importance

The availability of magic wavelengths for multiple manifolds in ¹⁷¹Yb simultaneously is a key advantage over other platforms:
- Alkali atoms (⁸⁷Rb, Cs): magic wavelengths exist but are far from convenient visible/NIR laser sources
- ⁸⁷Sr: clock magic wavelength at 813 nm, but no equivalent for nuclear spin qubit
- ¹⁷¹Yb at 759 nm: joint magic for both ¹S₀ and ³P₀ manifolds enables the full omg architecture

## Related pages

- [[ytterbium-171]]
- [[narrow-line-cooling]]
- [[omg-architecture]]
- [[nuclear-spin-qubit]]
- [[metastable-qubit]]
- [[rydberg-atoms]]
