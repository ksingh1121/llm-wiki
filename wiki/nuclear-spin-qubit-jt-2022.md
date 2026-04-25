# Universal Gate Operations on Nuclear Spin Qubits in 171Yb (Princeton 2022)

**Summary**: The first universal gate set for ¹⁷¹Yb nuclear spin qubits from the Thompson group at Princeton, achieving 99.959% single-qubit fidelity, T₂* = 1.24 s, and the first Rydberg-blockade two-qubit CZ gate in ¹⁷¹Yb (83% Bell state fidelity) — published simultaneously with PhysRevX.12.021027 from JILA.

**Sources**: nuclear spin qubit JT 2022.pdf

**Last updated**: 2026-04-25

---

## Citation

Shuo Ma, Alex P. Burgers, Genyue Liu, Jack Wilson, Bichen Zhang, Jeff D. Thompson.
*Universal Gate Operations on Nuclear Spin Qubits in an Optical Tweezer Array of ¹⁷¹Yb Atoms.*
Physical Review X **12**, 021028 (2022).

## Key contributions

1. Discovery of the **486.78 nm magic wavelength** for ¹⁷¹Yb nuclear spin imaging
2. World-record single-qubit gate fidelity **99.959(6)%** for nuclear spin qubits
3. First two-qubit CZ gate via Rydberg blockade in ¹⁷¹Yb (83% Bell state fidelity)
4. First coherent control using **ion-core light shift** (Yb⁺ 369 nm) to suppress Rydberg excitation
5. Qubit coherence times T₁ = 13–27 s, T₂* = 1.24(5) s, T₂(echo) ≈ 5(1) s

## 486.78 nm magic wavelength

Princeton discovered a new magic wavelength for ¹⁷¹Yb at λ = 486.78 nm. At this wavelength, the trap provides equal light shifts for the mF = ±1/2 ground states during imaging via the F' = 3/2, |mF'| = 1/2 component of ³P₁. This enables:
- High-fidelity imaging of the nuclear spin qubit state during the trap
- **98.8(3)% combined fidelity/survival** with 25 ms exposure

Without this magic condition, differential light shifts during imaging would perturb the nuclear spin state, reducing readout fidelity.

## Nuclear spin qubit coherence

Qubit: |0⟩ = |¹S₀, mF = +1/2⟩, |1⟩ = |¹S₀, mF = −1/2⟩ at B ~ 3 G.

| Property | Value |
|---|---|
| T₁ | 13–27 s |
| T₂* | 1.24(5) s |
| T₂ (echo) | ~5(1) s |

No electronic hyperfine coupling in ¹S₀ means the qubit is limited by external magnetic field fluctuations, not fundamental spin-environment coupling.

## Single-qubit gates: 99.959% fidelity

Single-qubit gates are driven by direct RF pulses at the nuclear Zeeman frequency. Princeton achieves the highest fidelity by:
- High-stability RF oscillator (low phase noise)
- Careful magnetic shielding to reduce B-field noise
- Operation at a field where the Zeeman frequency is stable

**Randomized benchmarking fidelity**: **99.959(6)%** per Clifford gate (limited by T₂*, magnetic noise, and RF pulse imperfections). This remains among the highest single-qubit fidelities ever measured in a neutral-atom system.

## Two-qubit CZ gate

The first Rydberg two-qubit gate in ¹⁷¹Yb uses the **6s74s ³S₁ F = 3/2** Rydberg state, via two-photon excitation from ¹S₀:
- ¹S₀ → intermediate state → 6s74s ³S₁ F = 3/2

Gate protocol: standard symmetric CZ (π on control, 2π on target, π on control).

Results:
- **Bell state fidelity**: **83(2)%** (lower bound, conservative)
- Estimated error contributions: spontaneous emission ~3%, laser noise, Doppler decoherence

The 83% fidelity was below theoretical expectations. Later work (rydberg modelling JT 2025.pdf) identified the cause: the F = 3/2 state has an anomalously small Förster defect, causing imperfect blockade. See [[rydberg-blockade]] and [[mqdt]].

## Ion-core gate control

Princeton also demonstrated the first use of the **Yb⁺ ion-core 369 nm transition** to coherently suppress Rydberg excitation while the atom is in |r⟩. This validates the technique introduced theoretically in the companion paper PRXQuantum.3.020326 (submitted simultaneously). By applying 369 nm light to a specific atom, its Rydberg excitation is shifted off resonance, effectively "switching off" the gate for that atom.

## Related pages

- [[nuclear-spin-qubit]]
- [[ytterbium-171]]
- [[rydberg-blockade]]
- [[ion-core-transitions]]
- [[magic-wavelength]]
- [[yb-nuclear-spin-qubit-ak-2022]]
- [[rydberg-modelling-jt-2025]]
- [[ion-core-jt-2022]]
