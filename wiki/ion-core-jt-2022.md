# Controlling Rydberg Excitations Using Ion-Core Transitions in Alkaline-Earth Atom-Tweezer Arrays

**Summary**: Introduces and demonstrates the ion-core light-shift technique for local Rydberg gate control in ¹⁷¹Yb, achieving 98.7% ground-state population with 600 W/cm² at 369 nm and Bell state fidelity toggled between 0.948 and 0.978, with >100× power efficiency compared to ground-state addressing.

**Sources**: ion core JT 2022.pdf

**Last updated**: 2026-04-25

---

## Citation

Alex P. Burgers, Shuo Ma, Sam Saskin, Jack Wilson, Miguel A. Alarcón, Chris H. Greene, Jeff D. Thompson.
*Controlling Rydberg Excitations Using Ion-Core Transitions in Alkaline-Earth Atom-Tweezer Arrays.*
PRX Quantum **3**, 020326 (2022).

## Core idea

To apply two-qubit entangling gates in a neutral-atom array, one must selectively entangle specific pairs while leaving other atoms unaffected. For alkali atoms, this requires tightly focused addressing beams on the ground state, with intensity requirements scaling as I ∝ 1/ε³ (where ε is the gate error). This places extreme demands on optics and beam power.

In alkaline-earth-like Rydberg atoms (particularly ¹⁷¹Yb), the **Yb⁺ ion core** provides an alternative: optical transitions within the core at 369 nm (6s → 6p₁/₂) can be driven while the outer electron is in the Rydberg state |r⟩. This shifts |r⟩ off-resonance with the Rydberg excitation laser, suppressing excitation with much less power (I ∝ 1/ε²).

## Power efficiency

Theoretical analysis (source: ion core JT 2022.pdf, supported by theory from Chris H. Greene at Purdue):

| Addressing method | Required intensity | Scaling with error ε |
|---|---|---|
| Ground-state light shift | I ∝ 1/ε³ | Cubic |
| Ion-core Rydberg light shift | I ∝ 1/ε² | Quadratic |

For ε = 10⁻³ (gate error target), the ion-core method requires **> 100× less intensity**. For ε = 10⁻³ and typical parameters: ~1.3 µW focused to a diffraction-limited spot (vs. ~130 µW for ground-state addressing).

Physical origin of improved scaling: shifting |r⟩ rather than |g⟩ directly detuned the Rydberg excitation laser, requiring only a shift of ~Ω (Rabi frequency), while shifting |g⟩ requires a much larger AC Stark shift to achieve the same effect on the gate.

## Experimental demonstration

### Rydberg excitation suppression
- Applied 369 nm light at Δ = −5 GHz from Yb⁺ 6s → 6p₁/₂ line
- At **600 W/cm²** (1.3 µW in a diffraction-limited spot): **98.7(2)% ground-state population** (i.e., Rydberg excitation suppressed by 75×)
- Demonstrates gate switching: excitation present without control field, suppressed with control field

### Bell state fidelity
- **Gate on** (no control field): Bell state fidelity > 0.948(12)
- **Gate off** (control field applied): Bell state fidelity = 0.978(3)
- The higher fidelity when gate is off reflects that without the Rydberg excitation, the qubit remains coherent

### n-dependent scaling
The ion-core dipole matrix element and transition frequency are measured for multiple n values of the 6sn s ³S₁ series, confirming the expected (n*)⁻³ scaling of the dipole moment (consistent with the Rydberg electron being far from the core).

## Autoionization satellites

At specific detunings from the Yb⁺ line, the core-excited state couples to **autoionizing states** (configurations with both electrons excited above the threshold). At one such satellite:
- **Photon scattering rate suppressed by 34×** compared to off-resonance background
- This "dark satellite" resonance allows even lower scattering errors at the cost of operating at a specific, characterized detuning

## Theoretical framework (Greene group)

The paper develops a theoretical model of the ion-core addressing efficiency that accounts for:
- The n-dependence of the ion-core transition matrix element (∝ (n*)^(−3/2))
- The linewidth of the |r⟩ → |r'⟩ transition induced by the ion-core decay
- The autoionization spectrum and satellite structure

This provides a quantitative guide for optimizing the addressing wavelength and power.

## Impact

This technique directly enables:
- Local Rydberg gate addressing without high-power UV focusing optics
- The zone-based architecture in erasure JT 2026.pdf (where specific atoms in the gate zone are addressed)
- The suppressible gate scheme used in nuclear spin qubit JT 2022.pdf

## Related pages

- [[ion-core-transitions]]
- [[rydberg-blockade]]
- [[rydberg-atoms]]
- [[ytterbium-171]]
- [[mqdt]]
- [[nuclear-spin-qubit-jt-2022]]
