# Spectroscopy and Modeling of 171Yb Rydberg States for High-Fidelity Two-Qubit Gates

**Summary**: Comprehensive MQDT spectroscopy and modeling of ¹⁷¹Yb (and ¹⁷⁴Yb) Rydberg states identifies the F = 3/2 Rydberg state as having an anomalously small Förster defect (explaining prior gate limitations), and enables selection of an F = 1/2 state that achieves a CZ gate fidelity of 99.4% — the neutral-atom state of the art.

**Sources**: rydberg modelling JT 2025.pdf

**Last updated**: 2026-04-25

---

## Citation

Michael Peper, Yiyi Li, Daniel Y. Knapp, Mila Bileska, Shuo Ma, Genyue Liu, Pai Peng, Bichen Zhang, Sebastian P. Horvath, Alex P. Burgers, Jeff D. Thompson.
*Spectroscopy and Modeling of ¹⁷¹Yb Rydberg States for High-Fidelity Two-Qubit Gates.*
Physical Review X **15**, 011009 (2025).

## Motivation

Early Princeton gates used the 6sn s ³S₁ F = 3/2 Rydberg state. The measured gate fidelity of 83% (Bell state) in nuclear spin qubit JT 2022.pdf was about 0.9% worse than predicted, with the discrepancy unexplained. This paper provides the spectroscopic and theoretical tools to understand and fix this.

## MQDT models for 174Yb

The paper develops the first comprehensive [[mqdt]] models for all L = 0 and L = 1 Rydberg series in ¹⁷⁴Yb (no nuclear spin):
- Quantum defects from laser spectroscopy (atomic beam, n = 20 to 60)
- Singlet-triplet mixing angles from polarizability measurements in tweezer array
- Model accuracy: RMS 2–3 MHz agreement with spectroscopy

The ¹⁷⁴Yb models provide the baseline for extension to ¹⁷¹Yb.

## MQDT models for 171Yb: hyperfine channel mixing

Extension to ¹⁷¹Yb (I = 1/2) requires treating the nuclear-spin-induced hyperfine channel mixing. The F = J ± 1/2 components from two adjacent Rydberg series (converging to the F = 1 and F = 0 Yb⁺ thresholds) can mix when the hyperfine splitting ≈ level spacing ∝ (n*)⁻³.

Results:
- **Avoided crossings** in the F = 1/2 spectrum near ν ≈ 80, 100, 115
- **RMS energy deviation** of MQDT model: 2.3 MHz (validated against microwave spectroscopy in tweezer)
- **Quantum defects and mixing parameters** fully characterized for gates design use

## Discovery: F = 3/2 Förster resonance

The MQDT analysis reveals why the F = 3/2 state gave suboptimal blockade: it has an anomalously **small Förster defect** (< 10 MHz) over a wide range of n. Near a Förster resonance, the blockade changes character from C₆/r⁶ to C₃/r³, with the interaction becoming sensitive to molecular orientation and less well-defined. This causes:
- Partial double-excitation probability (imperfect blockade)
- Gate error 0.9% higher than expected from Rydberg lifetime alone

This definitively explains the discrepancy in nuclear spin qubit JT 2022.pdf.

## F = 1/2 state: high-fidelity gates

MQDT screening identified F = 1/2 hyperfine states that have:
- Large Förster defect (well away from any near-degenerate pair state)
- Well-defined, isotropic C₆ coefficient
- Appropriate Rabi frequency and blockade ratio for the given interatomic distance

**Experimental result**: CZ gate fidelity of **99.4(1)%** using the F = 1/2 state (randomized benchmarking). This is the neutral-atom state of the art at the time of publication.

**Error budget** (all sources identified):
- Rydberg spontaneous emission during gate: ~0.3%
- Doppler broadening (motional decoherence): ~0.3%
- All other sources: < 0.1%
- Total: ~0.6% — **fully explained, no unknown systematics**

This represents the first neutral-atom gate where the error budget is completely understood and accounted for, and where the error is below 1%.

## Stark shift and magnetic moment measurements

Beyond energies, the paper also measures:
- **DC and AC polarizabilities** of selected Rydberg states in the tweezer array (from microwave Rabi frequencies with applied DC field)
- **Magnetic moments** (g-factors) from Zeeman spectroscopy
- These measurements validate the MQDT models beyond just energy levels

## Related pages

- [[mqdt]]
- [[rydberg-blockade]]
- [[rydberg-atoms]]
- [[ytterbium-171]]
- [[metastable-qubit]]
- [[nuclear-spin-qubit]]
- [[nuclear-spin-qubit-jt-2022]]
- [[high-f-gates-and-mcm-jt-2023]]
