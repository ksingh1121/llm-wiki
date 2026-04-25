# Rydberg Blockade

**Summary**: The Rydberg blockade is the suppression of double Rydberg excitation in an atom pair due to the strong van der Waals interaction V >> ħΩ, enabling high-fidelity two-qubit CZ gates; in ¹⁷¹Yb, careful Rydberg state selection using MQDT to avoid anomalous Förster resonances has pushed gate fidelity to 99.4%.

**Sources**: nuclear spin qubit JT 2022.pdf, rydberg modelling JT 2025.pdf, high F gates and mcm JT 2023.pdf, ion core JT 2022.pdf, high F entanglement AK 2025-26.pdf, erasure JT 2026.pdf

**Last updated**: 2026-04-25

---

## Physical mechanism

When two atoms are both driven toward a Rydberg state |r⟩, their van der Waals interaction:

V = C₆ / r⁶

shifts the doubly-excited state |r,r⟩ by V. In the **blockade regime** V >> ħΩ (where Ω is the Rydberg Rabi frequency), the |r,r⟩ state is off-resonance and cannot be populated. Only one of the two atoms can be excited at a time.

The blockade radius r_b is defined as the distance where V = ħΩ:

r_b = (C₆ / ħΩ)^(1/6)

For typical Yb experiments: n ~ 60–80, Ω/2π ~ 1–2 MHz, r ~ 5–10 µm, V/2π ~ 10–100 MHz >> Ω.

## CZ gate protocols

### Symmetric CZ gate
The standard Rydberg CZ gate sequence is:
1. π-pulse on control atom: |1⟩_ctrl → |r⟩_ctrl
2. 2π-pulse on target atom: blocked if ctrl in |r⟩, completing 2π rotation if ctrl in |0⟩
3. π-pulse on control: |r⟩_ctrl → |1⟩_ctrl
4. Apply overall phase correction

This implements a CZ gate with an additional phase on |1,1⟩ from the blockade shift.

### Time-optimal gate (TOG)
A numerically optimized pulse shape (GRAPE-like) that minimizes the gate time subject to the constraint of perfect CZ fidelity in the ideal blockade limit. Used by JILA (source: high F entanglement AK 2025-26.pdf) for the m-qubit: 99.78(4)% error-detected gate fidelity.

### Amplitude-robust (AR) gate
A phase-modulated CZ protocol that suppresses sensitivity to intensity fluctuations at the cost of 60% more time in the Rydberg state. Error sensitivity improved from ε ∝ (ΔI/I)² to ε ∝ (ΔI/I)⁴. Used by Princeton (source: erasure JT 2026.pdf): F_AR = 98.4(1)%, with ~31% erasure fraction.

## Rydberg state selection in 171Yb

The choice of Rydberg state (n and F quantum number) strongly affects gate fidelity through the Förster defect:

**Förster resonance**: occurs when the pair state |r,r⟩ is nearly degenerate with another pair state |r',r''⟩ connected by dipole-dipole coupling. Near resonance, the interaction character changes from C₆/r⁶ (van der Waals) to C₃/r³ (resonant dipole-dipole), with an anomalously large or small effective C₆.

### F = 3/2 state (used in early Princeton experiments)
The F = 3/2 hyperfine component of the 6s n s ³S₁ series in ¹⁷¹Yb has an anomalously **small** Förster defect (< 10 MHz) over a wide range of n, discovered by MQDT analysis (source: rydberg modelling JT 2025.pdf). This causes:
- Imperfect blockade (partial double-excitation at certain interatomic spacings)
- The 0.9% excess gate error observed in nuclear spin qubit JT 2022.pdf that was unexplained at the time
- CZ gate fidelity limited to ~83% (Bell state) in the ground qubit experiments

### F = 1/2 state (used in newer experiments)
MQDT screening identified the F = 1/2 state with a **large Förster defect** and well-defined C₆. Using this state, Princeton achieved (source: rydberg modelling JT 2025.pdf):
- CZ gate fidelity: **99.4(1)%** — neutral-atom state of the art
- All remaining error fully explained by known sources: Rydberg lifetime (~0.3%) and Doppler broadening (~0.3%)

## Gate fidelity progression

| Year | Group | Qubit type | Rydberg state | Gate fidelity | Ref |
|---|---|---|---|---|---|
| 2022 | Princeton | g-qubit (¹S₀) | 6s74s ³S₁ F=3/2 | 83(2)% (Bell) | PhysRevX.12.021028 |
| 2023 | Princeton | m-qubit (³P₀) | 6s59s ³S₁ F=3/2 | 98.0(1)% (RB) | s41586-023-06438-1 |
| 2025 | Princeton | g-qubit (¹S₀) | 6s ns ³S₁ F=1/2 | 99.4(1)% (RB) | PhysRevX.15.011009 |
| 2025 | JILA | m-qubit (³P₀) | — | 99.78(4)% (loss-detected) | 2506.13632v2 |

The dramatic improvement from 2022 to 2025 reflects: (1) improved qubit encoding (g → m), (2) Rydberg state switching (F=3/2 → F=1/2), (3) loss/erasure detection post-selection.

## Error budget for 99.4% CZ gate

For the F=1/2 state result (source: rydberg modelling JT 2025.pdf):
- Rydberg spontaneous emission during gate: ~0.3%
- Doppler broadening: ~0.3%
- Residual from other sources: < 0.1%
- Total: ~0.6% per CZ gate — fully accounted for, no unknown systematics

## Related pages

- [[rydberg-atoms]]
- [[mqdt]]
- [[metastable-qubit]]
- [[nuclear-spin-qubit]]
- [[ion-core-transitions]]
- [[erasure-conversion]]
- [[atom-transport]]
- [[rydberg-modelling-jt-2025]]
- [[high-f-gates-and-mcm-jt-2023]]
