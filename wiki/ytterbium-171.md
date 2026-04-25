# Ytterbium-171

**Summary**: ¹⁷¹Yb is a fermionic alkaline-earth-like isotope (I = 1/2 nuclear spin) that has emerged as a leading neutral-atom platform for quantum computing, combining exceptional qubit coherence, a rich multi-manifold structure, and a tractable Rydberg spectrum.

**Sources**: yb nuclear spin qubit AK 2022.pdf, nuclear spin qubit JT 2022.pdf, narrow-line-cooling JT 2019.pdf, mcm omg AK 2023.pdf, rydberg modelling JT 2025.pdf, high F gates and mcm JT 2023.pdf, high F entanglement AK 2025-26.pdf, omg JC 2022.pdf

**Last updated**: 2026-04-25

---

## Electronic structure

¹⁷¹Yb has a [Xe]4f¹⁴6s² ground-state configuration. As an alkaline-earth-like atom, it has two valence electrons coupling to spin-0 in the singlet ¹S₀ ground state. The nuclear spin I = 1/2 is the only angular momentum in ¹S₀, making it ideal for long-lived nuclear spin qubits.

Key electronic levels relevant to quantum computing:

- **¹S₀**: Singlet ground state. No electronic hyperfine coupling (S = 0), giving extraordinary nuclear spin coherence times (T₂* up to 12 s).
- **³P₀**: Metastable clock state with effective lifetime τ ≈ 20 s in ¹⁷¹Yb (shortened from the forbidden J = 0 → 0 transition by hyperfine mixing unique to ¹⁷¹Yb). Completely immune to optical cooling and imaging light. See [[metastable-qubit]].
- **³P₁**: Intercombination transition at 556 nm, Γ = 2π × 182 kHz. Used for [[narrow-line-cooling]], imaging, and quantum-nondemolition readout.
- **¹P₁**: Broad blue transition at 399 nm, Γ = 2π × 29 MHz. Used for MOT loading, atom detection, and erasure detection.
- **Rydberg series**: 6sns ³S₁ and related series used for two-qubit entangling gates. The Yb⁺ ion core provides unique trapping and local addressing capabilities. See [[rydberg-atoms]], [[mqdt]], and [[ion-core-transitions]].

## Why 171Yb is special

The combination of features in ¹⁷¹Yb is unique among neutral-atom platforms:

**1. I = 1/2 nuclear spin qubit in ¹S₀ (g-qubit):** The absence of electronic hyperfine coupling in ¹S₀ decouples the nuclear spin from the electronic environment. Coherence times T₂* = 3.7–12 s have been demonstrated (source: yb nuclear spin qubit AK 2022.pdf, mcm omg AK 2023.pdf), far exceeding gate times of µs–ms. See [[nuclear-spin-qubit]].

**2. Metastable ³P₀ state (m-qubit and o-qubit):** Provides two additional qubit manifolds — the nuclear spin in ³P₀ (m-qubit, T₁ = 23 s) and the clock transition itself (o-qubit). Qubits stored in ³P₀ are invisible to all standard laser operations, enabling the [[omg-architecture]].

**3. Rydberg trapping:** Unlike alkali Rydberg atoms, the Yb⁺ ion core polarizability (α_c ≈ 107 a.u. at 532 nm) can trap Rydberg states with n ≥ 60 in optical tweezers. This enables extended interaction times and eliminates atom loss during gate operations (source: rydberg-excitations JT 2022.pdf).

**4. Erasure-dominant errors:** Encoding qubits in ³P₀ leads to ~95% of gate errors being detectable leakage out of the qubit manifold, enabling [[erasure-conversion]] and dramatically improved fault-tolerance thresholds (threshold: 0.937% → 4.15%) (source: erasure conversion JT-SK 2022.pdf).

**5. Ququart structure:** The four-dimensional Hilbert space {|¹S₀,↑⟩, |¹S₀,↓⟩, |³P₀,↑⟩, |³P₀,↓⟩} of a single ¹⁷¹Yb atom encodes two complete qubits, enabling a [[ququart]] architecture (source: two-qubit encoding JC 2024.pdf).

## Key transitions and wavelengths

| Transition | Wavelength | Linewidth | Use |
|---|---|---|---|
| ¹S₀ → ³P₁ | 556 nm | 2π × 182 kHz | Cooling, imaging, QND readout |
| ¹S₀ → ¹P₁ | 399 nm | 2π × 29 MHz | MOT, erasure detection |
| ¹S₀ → ³P₀ | 578 nm | ~10 nHz (¹⁷¹Yb) | Clock transition, qubit shelving |
| ³P₀ → 6sns ³S₁ | 302 nm | — | Single-photon Rydberg excitation (metastable qubit) |
| ¹S₀ → 6sns ³S₁ | ~325 nm | — | Two-photon Rydberg excitation (ground qubit) |
| Yb⁺: 6s → 6p₁/₂ | 369 nm | — | Ion-core Rydberg light shift |

Magic wavelengths: 532 nm (¹S₀/³P₁ imaging), 759 nm (both g and m manifolds), 486.78 nm (Princeton, for ¹S₀ nuclear spin imaging). See [[magic-wavelength]].

## Qubit types in 171Yb

| Qubit type | Manifold | Basis states | T₂* | Role |
|---|---|---|---|---|
| g-qubit | ¹S₀ nuclear spin | mF = ±1/2 | up to 12 s | Long-storage data qubit |
| m-qubit | ³P₀ nuclear spin | mF = ±1/2 | ~0.9 s | Metastable data/erasure qubit |
| o-qubit | Clock transition | ¹S₀ ↔ ³P₀ | ~7 s (T₂) | Ancilla / optical qubit |
| r-qubit | Rydberg | ¹S₀/³P₀ → Rydberg | µs | Entangling gates only |

## Research groups

- **Princeton (Thompson group)**: First Yb tweezers (2019), nuclear spin qubits and Rydberg gates (2022), ion-core addressing (2022), MQDT spectroscopy (2025), erasure conversion theory and experiment (2022–2023), logical qubits (2025), atom replacement (2025).
- **JILA (Kaufman group)**: Nuclear spin qubits (2022), omg architecture and midcircuit operations (2023), multi-qubit mapping (2025).
- **UIUC (Covey group)**: Repetitive readout (2023), ququart architecture (2024).

## Related pages

- [[nuclear-spin-qubit]]
- [[metastable-qubit]]
- [[omg-architecture]]
- [[rydberg-atoms]]
- [[erasure-conversion]]
- [[ququart]]
- [[narrow-line-cooling]]
- [[magic-wavelength]]
- [[quantum-error-correction]]
- [[mqdt]]
