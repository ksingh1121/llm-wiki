# OMG Architecture

**Summary**: The optical-metastable-ground (omg) architecture in ¹⁷¹Yb uses three distinct electronic manifolds — the ¹S₀ ground state, the ³P₀ metastable state, and the clock transition — as independent qubit registers that are transparent to each other's control operations, enabling midcircuit measurement and reset within a single atomic species.

**Sources**: mcm omg AK 2023.pdf, omg JC 2022.pdf, high F entanglement AK 2025-26.pdf, readout spin qubit JC 2023.pdf, two-qubit encoding JC 2024.pdf

**Last updated**: 2026-04-25

---

## The three manifolds

The omg architecture exploits the level structure of ¹⁷¹Yb to define four qubit types within a single atom:

| Qubit | Manifold | Basis | T₂* | Control field |
|---|---|---|---|---|
| **g-qubit** (ground) | ¹S₀ nuclear spin | mF = ±1/2 | up to 12 s | RF / Raman at 556 nm |
| **m-qubit** (metastable) | ³P₀ nuclear spin | mF = ±1/2 | ~0.9 s | RF / Raman at 1389 nm |
| **o-qubit** (optical) | ¹S₀ ↔ ³P₀ clock transition | |g,↑⟩ ↔ |m,↑⟩ (or ↓) | 578 nm clock laser |
| **r-qubit** (Rydberg) | ¹S₀ or ³P₀ → Rydberg | transient | µs | UV laser |

The key insight is that:
- Atoms in **³P₀** are completely invisible to all ¹S₀ operations (cooling, imaging, Raman gates on g-qubit). The ³P₀ → ¹S₀ electric dipole transition is forbidden (J = 0 → 0).
- Atoms in **¹S₀** are unaffected by Rydberg excitation from ³P₀ (300 nm UV) and by most m-qubit control.
- Each manifold has its own [[magic-wavelength]] condition, enabling state-independent trapping.

## State transfer: clock shelving

Transferring population between g and m manifolds is done via the **clock transition** (578 nm, ¹S₀ ↔ ³P₀). This is an electric octupole / magnetic dipole transition with a natural linewidth of ~10 nHz in ¹⁷¹Yb, so it is fully coherent on experimental timescales.

**Motional-preserving pulse (MPP)**: A plain π-pulse on the clock transition causes motional heating (Δn̄ = 9(1) × 10⁻²) due to the photon recoil and differential AC Stark shift in the Lamb-Dicke regime. The JILA group introduced a CORPSE-based composite pulse (MPP) that reduces this to Δn̄ = 4(2) × 10⁻³ per shelving operation (source: mcm omg AK 2023.pdf), crucial for preserving motional coherence in midcircuit protocols.

## Midcircuit operations (MCO)

The omg architecture enables midcircuit operations — measuring ancilla qubits without disturbing data qubits — within a single atomic species:

1. **Shelve data qubits**: Apply clock π-pulse (MPP) to transfer data-qubit atoms to ³P₀
2. **Operate on ancilla**: Image / reset ancilla atoms remaining in ¹S₀ using ³P₁ cycling
3. **Unshelve data qubits**: Apply reverse clock π-pulse to return data qubits to ¹S₀

During step 2, the data qubits in ³P₀ are **completely transparent** to the 556 nm imaging light and Raman reset pulses. Demonstrated MCO results from JILA (source: mcm omg AK 2023.pdf):
- Data qubit coherence: 95% retained after ~20 ms MCO protocol
- Imaging: ~20 photons in 3.5 ms with 99.8% site fidelity, 0.19% loss per image
- Single-qubit gate fidelities: Fg = 99.968(3)%, Fm = 99.12(4)%, Fo = 99.804(8)%

## Gate fidelities across manifolds

| Gate type | Fidelity | Source |
|---|---|---|
| g-qubit single-qubit | 99.968(3)% | mcm omg AK 2023.pdf |
| m-qubit single-qubit | 99.12(4)% | mcm omg AK 2023.pdf |
| o-qubit (clock) single-qubit | 99.804(8)% | mcm omg AK 2023.pdf |
| g-qubit T₂ | 12(2) s | mcm omg AK 2023.pdf |
| m-qubit T₂ | 7.2(6) s | mcm omg AK 2023.pdf |

The lower m-qubit single-qubit fidelity relative to g reflects current limitations in the 1389 nm Raman drive (laser noise), not a fundamental limitation.

## Connection to ququart and erasure architectures

The omg architecture is the foundation for two advanced architectures:

- **[[ququart]]**: Treating all four states {|g,↑⟩, |g,↓⟩, |m,↑⟩, |m,↓⟩} as a ququart (4-dimensional qubit), enabling two-qubit encoding per atom.
- **[[erasure-conversion]]**: Encoding qubits in ³P₀ (m-qubit) makes gate errors predominantly appear as detectable leakage to ¹S₀, enabling fault-tolerant erasure correction.

## Magic-wavelength considerations

The 759 nm trap wavelength is magic for **both** the g-qubit and m-qubit: neither the ¹S₀ nor ³P₀ nuclear spin sees a differential light shift between mF = ±1/2 states. This eliminates the trap-depth-dependent dephasing and is what enables T₂* = 12 s for the g-qubit (source: mcm omg AK 2023.pdf). See [[magic-wavelength]].

## Related pages

- [[ytterbium-171]]
- [[nuclear-spin-qubit]]
- [[metastable-qubit]]
- [[midcircuit-measurement]]
- [[magic-wavelength]]
- [[erasure-conversion]]
- [[ququart]]
- [[mcm-omg-ak-2023]]
- [[omg-jc-2022]]
