# Analyzing the Rydberg-Based Optical-Metastable-Ground Architecture for 171Yb Nuclear Spins

**Summary**: A comprehensive theoretical analysis of the omg architecture for ¹⁷¹Yb nuclear spin qubits by the Covey group (UIUC) and the Greene group (Purdue), covering Rydberg state structure, clock transition shelving, magic polarization conditions, and quantitative error budgets for all major operations.

**Sources**: omg JC 2022.pdf

**Last updated**: 2026-04-25

---

## Citation

Neville Chen, Lintao Li, William Huie, Mingkun Zhao, Ian Vetter, Chris H. Greene, Jacob P. Covey.
*Analyzing the Rydberg-Based Optical-Metastable-Ground Architecture for ¹⁷¹Yb Nuclear Spins.*
Physical Review A **105**, 052438 (2022).

## Overview

This paper is the theoretical companion to the JILA and UIUC experimental programs. It provides a rigorous analysis of all the operations in the [[omg-architecture]] and serves as a reference framework for interpreting and designing experiments. Key topics:

1. Rydberg state structure and blockade conditions in ¹⁷¹Yb
2. Clock transition operations (shelving, magic polarization)
3. Nuclear spin gate operations in all manifolds
4. Quantitative error budgets

## Rydberg state structure of 171Yb

The ¹⁷¹Yb Rydberg system involves two electrons (outer Rydberg electron + Yb⁺ core) plus the I = 1/2 nuclear spin. This creates a **three-spin-1/2 system**, with total angular momentum F = L + S_electron + S_core + I.

The paper analyzes the F = 3/2 manifold of the 6sn s ³S₁ series as the primary target for nuclear spin entangling gates, confirming:
- The F = 3/2 hyperfine component is well-suited for entangling nuclear spin qubits due to its unique spin configuration
- Strong hyperfine-induced coupling between the F = 1/2 channels (via [[mqdt]] frame transformation)

The MQDT analysis applies the Fano/Lu/Lee frame transformation approach, predicting the complex avoided crossings in the F = 1/2 series (later confirmed spectroscopically in rydberg modelling JT 2025.pdf). The theory group of Chris H. Greene (Purdue) also contributed the MQDT framework in ion core JT 2022.pdf.

## Clock transition analysis

Detailed analysis of clock (578 nm) pulse operations for shelving data qubits to ³P₀:

### Photon recoil heating
Each clock photon absorbed heats the atom by ~1 recoil energy. In a tight tweezer (trap frequency ω_trap), this changes the motional quantum number by Δn̄ ~ η² (Lamb-Dicke parameter squared). The paper calculates this contribution and identifies it as the dominant source of motional heating during shelving.

### Magic polarization condition
At high magnetic fields B ~ 200–500 G, a **magic polarization angle** exists for Raman drives in the metastable manifold at which the differential AC Stark shift on the m-qubit exactly cancels its Zeeman splitting. At this angle, the Raman drive implements a pure σ_x rotation without any light-shift phase accumulation. This condition is:
- Field range: B = 200–500 G (high-field regime)
- Identified analytically from the tensor/vector polarizability structure of ³P₀

This result was a prediction of this paper, later relevant to the m-qubit gate operations in mcm omg AK 2023.pdf.

## Nuclear spin operations

### Raman gate analysis
Detailed multilevel dynamics of Raman transitions in both the g-qubit (¹S₀) and m-qubit (³P₀) manifolds, including:
- Polarization purity requirements
- Spontaneous emission from intermediate states
- Motional sideband heating during Raman pulses
- Comparison of Λ-system configurations using ³P₁ or ¹P₁ as intermediate state

### Optimal Rydberg blockade conditions
Analysis of which Rydberg state maximizes blockade fidelity for given interatomic distance and laser parameters. Specifically identifies the F = 3/2 manifold of the ³S₁ series as the optimal target and provides the first quantitative analysis of blockade fidelity for ¹⁷¹Yb nuclear spin qubits.

## Error budget framework

The paper provides a unified error budget for all major operations:

| Operation | Error source | Predicted error |
|---|---|---|
| g-qubit single-qubit gate | Laser phase noise, motional dephasing | ~10⁻³–10⁻² |
| Clock shelving | Motional heating (photon recoil) | ~η² per pulse |
| Rydberg blockade CZ | Rydberg decay, Doppler, laser noise | ~0.5–2% |
| QND readout | Off-resonant scattering from adjacent transitions | ~10⁻⁵ per photon |

These predictions were validated by subsequent experiments from both the JILA and UIUC groups.

## Significance

This paper provided the theoretical framework that:
- Guided the UIUC experimental program (readout spin qubit JC 2023.pdf, two-qubit encoding JC 2024.pdf)
- Correctly predicted key experimental requirements (magic polarization, F = 3/2 Rydberg state)
- Established quantitative error budgets that were largely confirmed by subsequent measurements

## Related pages

- [[omg-architecture]]
- [[mqdt]]
- [[rydberg-blockade]]
- [[metastable-qubit]]
- [[nuclear-spin-qubit]]
- [[ytterbium-171]]
- [[midcircuit-measurement]]
- [[mcm-omg-ak-2023]]
