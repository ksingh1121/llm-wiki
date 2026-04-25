# Rydberg Atoms

**Summary**: Rydberg atoms are atoms in highly excited electronic states (large principal quantum number n) with strong long-range interactions that enable two-qubit entangling gates via the blockade mechanism; alkaline-earth-like Rydberg atoms such as ¹⁷¹Yb have unique properties arising from the Yb⁺ ion core.

**Sources**: rydberg-excitations JT 2022.pdf, nuclear spin qubit JT 2022.pdf, ion core JT 2022.pdf, rydberg modelling JT 2025.pdf, omg JC 2022.pdf, high F gates and mcm JT 2023.pdf

**Last updated**: 2026-04-25

---

## General properties

A Rydberg atom has one (or in alkaline-earth-like atoms, two) electrons in a state with principal quantum number n >> 1. Key properties scale with the effective quantum number n* = n − δ, where δ is the quantum defect:

| Property | Scaling |
|---|---|
| Binding energy | (n*)⁻² |
| Orbital radius | (n*)² |
| Polarizability (DC) | (n*)⁷ |
| Radiative lifetime | (n*)³ |
| Van der Waals C₆ coefficient | (n*)¹¹ |
| Blockade radius | (n*)^(11/6) |
| Ion-core dipole matrix element | (n*)^(−3/2) |

For typical gate parameters in ¹⁷¹Yb experiments (n ~ 60–80), the Rydberg lifetime is τ ~ 50–200 µs (source: rydberg-excitations JT 2022.pdf), and van der Waals interactions at r ~ 5–10 µm give V/2π ~ 1–100 MHz.

## Rydberg series in 174Yb and 171Yb

Ytterbium is an alkaline-earth-like two-electron atom. Rydberg series involve promoting one electron to high n while the other remains in the 6s ionic core. Relevant series:

- **6sns ³S₁**: quantum defect δ ≈ 4.438 (source: rydberg-excitations JT 2022.pdf). The primary series used for two-photon excitation from ¹S₀ and single-photon from ³P₀. The Yb⁺ core is in the 6s state.
- **6snp ³P_J**: quantum defects δ ≈ 3.9 (J=0), 3.7 (J=1), etc.
- **6snd ³D_J**: smaller quantum defects.

The presence of two-electron correlations causes significant singlet-triplet mixing (particularly for low-L series), which is treated by [[mqdt]].

In ¹⁷¹Yb, the I = 1/2 nuclear spin adds additional hyperfine structure to Rydberg levels. Each LS-coupled level splits into F = J ± 1/2 components, with hyperfine coupling scaling as A_hf ∝ (n*)⁻³. At n ~ 60–80, hyperfine splittings are tens to hundreds of MHz and cause **strong channel mixing** — the F = 1/2 channels from two adjacent series (converging to the two Yb⁺ 6s hyperfine levels) can mix and create avoided crossings (source: rydberg modelling JT 2025.pdf, omg JC 2022.pdf).

## Rydberg trapping in ytterbium

For standard alkali Rydberg atoms, the ponderomotive potential of the Rydberg electron in a focused laser beam is **anti-trapping** (the electron is pushed out of the beam focus). This means conventional optical tweezers cannot trap Rydberg atoms, forcing rapid turn-off of the trap during gate operations and causing atom loss.

In ¹⁷¹Yb, the **Yb⁺ ion core** has a large polarizability (α_c ≈ 107 a.u. at 532 nm), creating a strong trapping potential. For n ≥ 60, the ion-core trapping overcomes the ponderomotive anti-trapping, and the Rydberg atom is **stably trapped** in a standard red-detuned 532 nm tweezer (source: rydberg-excitations JT 2022.pdf). Experimental demonstration: trapped lifetime 108 µs at n = 75 vs. 28 µs untrapped; coherence T₂ = 59 µs (Hahn echo) exceeding the free lifetime.

This property is essential for high-fidelity gate protocols that require atoms to remain in the Rydberg state for extended times without loss.

## Van der Waals interactions and blockade

Two Rydberg atoms separated by distance r interact via the van der Waals potential:

V = C₆ / r⁶

where C₆ ∝ (n*)¹¹. For Rydberg blockade gates, the interaction must satisfy V >> Ω (the Rydberg Rabi frequency). This defines the blockade radius r_b = (C₆/ħΩ)^(1/6).

Near **Förster resonances** — where two-atom pair states are nearly degenerate — the interaction changes from C₆/r⁶ to C₃/r³ (resonant dipole-dipole) and can be anomalously large or small depending on the defect. In ¹⁷¹Yb:

- The F = 3/2 state used in early Princeton experiments has an anomalously **small** Förster defect (< 10 MHz over a wide range of n), causing imperfect blockade and explaining the 0.9% excess gate error in nuclear spin qubit JT 2022.pdf (source: rydberg modelling JT 2025.pdf).
- The F = 1/2 state identified in rydberg modelling JT 2025.pdf has a **large** Förster defect and a well-defined C₆, enabling a 99.4% CZ gate.

See [[rydberg-blockade]] for gate protocols.

## Ion-core transitions

A unique feature of alkaline-earth Rydberg atoms is that the ion core (Yb⁺) retains its own electronic transitions (6s → 6p₁/₂ at 369 nm, 6s → 6p₃/₂ at 329 nm). These transitions can be addressed optically while the outer electron is in the Rydberg state, enabling a light shift on |r⟩ that suppresses Rydberg excitation with far less power than ground-state shifting. See [[ion-core-transitions]].

## Related pages

- [[ytterbium-171]]
- [[rydberg-blockade]]
- [[mqdt]]
- [[ion-core-transitions]]
- [[metastable-qubit]]
- [[nuclear-spin-qubit]]
- [[rydberg-excitations-jt-2022]]
- [[rydberg-modelling-jt-2025]]
