# Multichannel Quantum Defect Theory (MQDT)

**Summary**: Multichannel quantum defect theory extends single-channel quantum defect theory to treat coupled Rydberg series in multi-electron atoms, and is essential for predicting the Rydberg spectrum of ytterbium including singlet-triplet mixing and nuclear-spin-induced avoided crossings in ¹⁷¹Yb.

**Sources**: rydberg modelling JT 2025.pdf, omg JC 2022.pdf, rydberg-excitations JT 2022.pdf

**Last updated**: 2026-04-25

---

## Quantum defect theory basics

In a single-channel Rydberg series, the energy levels are:

E_n = E_∞ − Ry / (n − δ)²

where δ is the quantum defect (approximately constant within a series), n* = n − δ is the effective quantum number, and E_∞ is the ionization threshold. The quantum defect encodes all the short-range physics (core penetration, core polarization) in a single number.

For ytterbium, representative quantum defects (source: rydberg-excitations JT 2022.pdf, rydberg modelling JT 2025.pdf):

| Series | δ |
|---|---|
| 6sns ³S₁ | ≈ 4.438 |
| 6snp ³P₀ | ≈ 3.9 |
| 6snp ³P₁ | ≈ 3.7 |
| 6snd ³D | ≈ 2.7 |

## Why MQDT is needed for Yb

Single-channel QDT breaks down in ytterbium for two reasons:

### 1. Singlet-triplet mixing
Yb is a two-electron system where LS coupling is not perfect. The "singlet" ¹S Rydberg series and "triplet" ³S series can mix via configuration interaction, creating perturbed series where individual levels shift from the single-channel prediction. The mixing is parameterized by a mixing angle θ, which MQDT determines from polarizability measurements of specific Rydberg levels (source: rydberg modelling JT 2025.pdf). The MQDT models for all L ≤ 2 series in ¹⁷⁴Yb were validated to RMS 2–3 MHz accuracy.

### 2. Nuclear-spin hyperfine channel mixing in 171Yb
In ¹⁷¹Yb (I = 1/2), each Rydberg level splits into F = J ± 1/2 hyperfine components. The hyperfine coupling scales as A_hf ∝ (n*)⁻³, so at moderate n it can be comparable to the spacing between adjacent Rydberg levels (which scales as (n*)⁻³ as well). This means the F = 1/2 components from two adjacent series — one converging to the F = 1 Yb⁺ threshold and one to the F = 0 threshold — can mix strongly.

The result is a complex series of **avoided crossings** in the F = 1/2 Rydberg spectrum near ν ≈ 80, 100, 115 (source: rydberg modelling JT 2025.pdf). At these crossings, the character of the states changes rapidly with n, and the van der Waals C₆ coefficient and Förster defects change qualitatively.

The MQDT model for ¹⁷¹Yb (L = 0, 1 series) achieves RMS 2.3 MHz agreement with spectroscopy (source: rydberg modelling JT 2025.pdf).

## Practical importance: Förster resonances and gate design

The most direct gate-design consequence of MQDT: the **Förster defect** Δ_F = E(pair state 1) − E(pair state 2) determines whether a Rydberg pair state has anomalously large or small van der Waals interaction. If Δ_F → 0, the C₆ interaction becomes resonant dipole-dipole (C₃/r³), which can be much larger but also less well-defined.

In ¹⁷¹Yb:
- The **F = 3/2 series** (used in early Princeton gates) has a Förster defect < 10 MHz over a wide range of ν. This causes imperfect blockade, explaining the 0.9% discrepancy between measured and predicted gate error in nuclear spin qubit JT 2022.pdf (source: rydberg modelling JT 2025.pdf).
- The **F = 1/2 series**, identified by MQDT screening, has a large Förster defect and well-defined C₆, enabling a CZ gate fidelity of **99.4(1)%** (source: rydberg modelling JT 2025.pdf).

This demonstrates that MQDT is not merely academic but directly enables gate optimization.

## MQDT approach used

The Princeton group (source: rydberg modelling JT 2025.pdf) used the frame-transformation approach (Fano, Lu, Lee) with the following procedure:
1. Measure quantum defects from laser spectroscopy of an atomic beam (from n = 20 to 60)
2. Measure polarizabilities from Stark shift spectroscopy in a tweezer array
3. Determine mixing angles from polarizability ratios
4. Extend to ¹⁷¹Yb by adding hyperfine coupling in the reaction-matrix framework
5. Validate against direct microwave spectroscopy in the tweezer array

The theory group of Chris H. Greene (Purdue) contributed the formal MQDT framework applied in both rydberg modelling JT 2025.pdf and omg JC 2022.pdf.

## Related pages

- [[rydberg-atoms]]
- [[rydberg-blockade]]
- [[ytterbium-171]]
- [[ion-core-transitions]]
- [[rydberg-modelling-jt-2025]]
- [[omg-jc-2022]]
