# Midcircuit Operations Using the OMG Architecture in Neutral Atom Arrays (JILA 2023)

**Summary**: Full experimental demonstration of the omg architecture in a 48-site ¹⁷¹Yb array, including midcircuit spin measurement, spin reset, and motional reset of ancilla qubits while preserving 95% data qubit coherence, using 759 nm magic-wavelength traps and motional-preserving clock pulses.

**Sources**: mcm omg AK 2023.pdf

**Last updated**: 2026-04-25

---

## Citation

Joanna W. Lis, Aruku Senoo, William F. McGrew, Felix Rönchen, Alec Jenkins, Adam M. Kaufman.
*Midcircuit Operations Using the omg Architecture in Neutral Atom Arrays.*
Physical Review X **13**, 041035 (2023).

## Overview

This paper is the definitive experimental realization of the [[omg-architecture]] in ¹⁷¹Yb, demonstrating that the three manifolds (optical, metastable, ground) can be independently controlled and that midcircuit operations (MCOs) are achievable with high data-qubit fidelity. The platform uses a 48-site 2D tweezer array at 759 nm — the joint magic wavelength for both g and m qubits.

## 759 nm magic-wavelength trap

A key upgrade from earlier Princeton and JILA work: the tweezer trap wavelength is moved from 532 nm to **759 nm**, which is simultaneously magic for both the ¹S₀ nuclear spin (g-qubit) and ³P₀ nuclear spin (m-qubit). Benefits:
- Eliminates trap-depth-dependent differential light shifts on both qubit types
- **T₂* (g-qubit) = 12(2) s** — record for nuclear spin qubits in tweezers
- **T₂ (m-qubit) = 7.2(6) s**
- Enables stable two-manifold operations without site-to-site frequency variation

## Gate fidelities across all manifolds

| Gate | Fidelity | Method |
|---|---|---|
| g-qubit single-qubit (Fg) | **99.968(3)%** | Randomized benchmarking |
| m-qubit single-qubit (Fm) | **99.12(4)%** | Randomized benchmarking |
| o-qubit (clock) single-qubit (Fo) | **99.804(8)%** | Randomized benchmarking |

The g-qubit fidelity 99.968% is among the highest ever measured. The m-qubit fidelity is lower due to laser noise in the 1389 nm Raman drive used for nuclear spin operations within ³P₀.

## Motional-preserving pulse (MPP)

A critical technical innovation: the clock π-pulse for shelving data qubits to ³P₀ must not heat the atom's motion, otherwise the atom falls out of the Lamb-Dicke regime and subsequent cooling is less effective. The paper introduces a **CORPSE composite pulse** for the clock transition that achieves:
- **Motional heating (standard π-pulse)**: Δn̄ = 9(1) × 10⁻²
- **Motional heating (MPP)**: Δn̄ = 4(2) × 10⁻³ per shelving operation

A 20× reduction. This is critical for MCO protocols that require many shelving/unshelving cycles.

## Midcircuit operation demonstrations

Full MCO protocols were demonstrated, including:

**Midcircuit spin measurement**:
1. Shelve data qubits (MPP clock π-pulse to ³P₀)
2. Image ancilla atoms in ¹S₀ (3.5 ms, 99.8% site fidelity, 0.19% loss per image)
3. Unshelve data qubits (reverse MPP clock π-pulse)
4. Measure data qubit coherence via Ramsey

**Midcircuit spin reset**: after measurement, an optical pump resets the ancilla to |0⟩.

**Midcircuit motional reset (ground-state cooling)**: Raman sideband cooling of ancilla in ¹S₀ while data qubits are in ³P₀.

Results:
- **Data qubit coherence retained**: **95%** after ~20 ms MCO protocol (including shelving, imaging, unshelving)
- The 5% loss is dominated by technical noise (magnetic fluctuations, MPP imperfections) and will improve with further optimization

## Imaging performance

The JILA omg platform achieves fast, high-fidelity imaging:
- **Photons collected per atom per image**: ~20
- **Image duration**: **3.5 ms** (vs. 25 ms in earlier Princeton work)
- **Site assignment fidelity**: **99.8%**
- **Atom loss per image**: **0.19%**

Faster imaging (vs. Princeton's 25 ms) is enabled by operating at 759 nm magic wavelength, which eliminates differential light shifts that would broaden the imaging transition.

## Platform summary

This paper establishes the JILA ¹⁷¹Yb platform as the first to demonstrate all three components of the omg architecture simultaneously:
- Universal gates in all three manifolds (g, m, o)
- Coherent state transfer between manifolds via clock pulses
- Midcircuit operations with preserved data qubit coherence

This directly enables the multi-qubit mapping and GHZ state experiments reported in high F entanglement AK 2025-26.pdf.

## Related pages

- [[omg-architecture]]
- [[nuclear-spin-qubit]]
- [[metastable-qubit]]
- [[magic-wavelength]]
- [[midcircuit-measurement]]
- [[narrow-line-cooling]]
- [[ytterbium-171]]
- [[high-f-entanglement-ak-2025-26]]
