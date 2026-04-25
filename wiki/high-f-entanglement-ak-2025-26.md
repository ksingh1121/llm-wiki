# High-Fidelity Entanglement and Coherent Multi-Qubit Mapping in an Atom Array (JILA 2025)

**Summary**: The Kaufman group (JILA) demonstrates a unified ¹⁷¹Yb platform with coherent qubit mapping across all four qubit types (g, m, o, r), achieving 99.78% error-detected two-qubit gate fidelity for the m-qubit, generating and mapping 20-atom GHZ states, and observing non-Hermitian Rydberg dynamics with > 90% loss-detection efficiency.

**Sources**: high F entanglement AK 2025-26.pdf

**Last updated**: 2026-04-25

---

## Citation

Aruku Senoo, Alexander Baumgärtner, Joanna W. Lis, Gaurav M. Vaidya, Zhongda Zeng, Giuliano Giudici, Hannes Pichler, Adam M. Kaufman.
*High-Fidelity Entanglement and Coherent Multi-Qubit Mapping in an Atom Array.*
arXiv:2506.13632v2 (2025).

## Overview

This paper represents the full maturation of the JILA ¹⁷¹Yb platform, integrating quantum computing (high-fidelity gates with erasure detection), quantum simulation (GHZ states, non-Hermitian dynamics), and metrology (metrological entanglement via qubit mapping) into a single apparatus. All four qubit types — g, m, o, r — are used coherently.

## Loss-detectable spin measurement

The central enabling technique: **loss-detectable spin readout** using clock shelving:

1. Apply clock π-pulse to transfer |0⟩_m (³P₀, ↑) → |0⟩_g (¹S₀, ↑)
2. Image in ¹S₀ basis — detects whether the atom is in |0⟩_g
3. Apply second clock π-pulse to return |0⟩_g → |0⟩_m
4. Rydberg decay events during the sequence appear as atom loss (erasure)

**>90% of Rydberg decay events are detected as atom loss** in this sequence. This is the JILA analog of the Princeton mid-circuit erasure detection.

## Error-detected gate fidelity: 99.78%

Using a time-optimal gate (TOG) protocol for the m-qubit and loss/erasure post-selection:

- **Loss-detected CZ fidelity**: **99.78(4)%** (conditioned on no loss)
- Gate protocol: GRAPE-optimized time-optimal pulse
- This is the highest published Rydberg gate fidelity in any neutral-atom system

For comparison: Princeton's 99.4% (PhysRevX.15.011009) was also conditioned on no detected errors. The JILA result reaches 99.78% for the m-qubit.

## Non-Hermitian Rydberg dynamics

A fundamental observation: when only a small fraction of atoms are in the Rydberg state (weak excitation limit), the effective Rydberg lifetime is **extended** because most atoms are not in |r⟩.

Experimental measurement of the effective Rydberg state lifetime:
- For a pure Rydberg state: effective lifetime **1.2(2) ms** (consistent with 96.1(7)% decay detection efficiency)
- Non-Hermitian evolution: when the system is in a superposition of |g⟩ and |r⟩, the apparent Rydberg fraction decays at a rate determined by the probability of being in |r⟩ × the Rydberg decay rate

This is a demonstration of **quantum-jump non-Hermitian dynamics** at the single-atom level, detectable because of the high loss-detection efficiency.

## Bell state fidelity: m-qubit

High-fidelity Bell states generated in the m-qubit (³P₀ nuclear spin) manifold:
- **Loss-detected Bell state fidelity**: **98.6(3)%**
- Transferred to the o-qubit (clock transition) with **93.8(6)%** fidelity via clock π-pulse mapping

The fidelity reduction from 98.6% to 93.8% during mapping reflects clock pulse imperfections (~1% per pulse), setting a target for future improvement.

## 20-atom GHZ state

A 20-atom GHZ state is prepared in the Z₂-ordered (antiferromagnetic) Rydberg manifold:
- **Array geometry**: 2D ladder (two rows of 10 atoms each), optimized for Z₂ order
- **Protocol**: disorder-robust GRAPE-optimized pulse via adiabatic sweep through the Z₂ transition
- **Result**: Z₂-ordered state population **78(3)%** (with loss detection) vs. **53(3)%** (without)

The 25-percentage-point improvement from loss detection demonstrates that Rydberg decay events during the preparation protocol are a major error source, and that post-selection on no-loss events dramatically improves the state quality.

After preparation in the Rydberg manifold, the GHZ state is **mapped to the m-qubit** (long-lived ³P₀ nuclear spin) via the omg clock mapping, enabling metrological use of the entangled state.

## Multi-qubit mapping coherence

The paper demonstrates coherent mapping across all qubit types:
- r-qubit (Rydberg) → m-qubit (³P₀): via de-excitation (Rydberg → ³P₀)
- m-qubit → g-qubit (¹S₀): via clock π-pulse
- m-qubit → o-qubit: via partial clock rotation

Each mapping step has a characterized fidelity. The chain r → m → g is demonstrated for GHZ states.

## Related pages

- [[omg-architecture]]
- [[metastable-qubit]]
- [[nuclear-spin-qubit]]
- [[rydberg-blockade]]
- [[erasure-conversion]]
- [[ytterbium-171]]
- [[mcm-omg-ak-2023]]
