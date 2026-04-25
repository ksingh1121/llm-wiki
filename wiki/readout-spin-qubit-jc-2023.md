# Repetitive Readout and Real-Time Control of Nuclear Spin Qubits in 171Yb Atoms

**Summary**: The Covey group (UIUC) demonstrates quantum-nondemolition repetitive readout of ¹⁷¹Yb nuclear spin qubits with state discrimination fidelity 0.993 and qubit depolarization only 0.004 per readout at 58 G, and demonstrates the quantum Zeno effect and real-time feedforward control.

**Sources**: readout spin qubit JC 2023.pdf

**Last updated**: 2026-04-25

---

## Citation

William Huie, Lintao Li, Neville Chen, Xiye Hu, Zhubing Jia, Won Kyu Calvin Sun, Jacob P. Covey.
*Repetitive Readout and Real-Time Control of Nuclear Spin Qubits in ¹⁷¹Yb Atoms.*
PRX Quantum **4**, 030337 (2023).

## Key idea

Quantum error correction requires **quantum-nondemolition (QND) readout** — measuring the qubit without destroying it — so that the same qubit can be used in further computation after measurement. For the ¹⁷¹Yb nuclear spin qubit, this requires finding a transition that:
1. Allows many photons to be scattered (high fluorescence) for unambiguous detection
2. Returns the atom to the same qubit state with near-certainty after each photon emission (high cyclicity)
3. Does not cause qubit depolarization (bit flips between mF = ±1/2)

## Physical mechanism: cycling transition at 58 G

At **B = 58 G**, the hyperfine manifold of the ³P₁ excited state is sufficiently resolved that individual Zeeman transitions can be addressed selectively. The Covey group identifies the **mF = −3/2 component of the F = 3/2 manifold** of ³P₁ in ¹⁷¹Yb as a near-perfect cycling transition for the |mF = −1/2⟩ ground state:

- **Cyclicity**: ~10⁵ (the atom scatters ~100,000 photons before undergoing a qubit-depolarizing event)
- **Qubit depolarization per photon**: ≈ 10⁻⁵
- **Scaling**: depolarization ∝ 1/B² (improves at higher fields due to better resolution of adjacent transitions)

## Readout performance

| Metric | Value |
|---|---|
| State discrimination fidelity | **0.993(4)** |
| Readout survival (state-averaged) | **0.994(3)** |
| Qubit depolarization per readout (12 ms) | **0.004(4)** |
| B field | 58 G |

The depolarization 0.004 per readout means the qubit can be measured approximately **250 times** before a depolarization event, vastly exceeding the requirements for syndrome extraction in a quantum error correction cycle.

## Qubit coherence at 58 G

At 58 G (higher than most other experiments which use ~1–3 G):

| Property | Value |
|---|---|
| T₂* | 0.37(1) s (Gaussian, magnetic noise limited) |
| T₂ (echo) | 1.40(5) s |
| T₁ | ~200 s |

The shorter T₂* compared to low-field experiments (3.7 s at JILA) reflects first-order Zeeman sensitivity at high field. The echo removes low-frequency noise, recovering T₂ = 1.4 s. T₁ = 200 s sets the ultimate limit.

## Quantum Zeno effect

Using repetitive QND measurements, the paper demonstrates the **quantum Zeno effect**: when the qubit undergoes free Rabi oscillations and is interrupted by rapid measurements, the oscillations are suppressed. The rate of oscillation suppression scales with measurement frequency, in quantitative agreement with theory.

This is a direct demonstration of the backaction of QND measurement on quantum dynamics, with textbook clarity.

## Non-commuting measurements

Sequential measurements in non-commuting bases (e.g., Z-basis followed by X-basis) are demonstrated to produce the expected collapse behavior: an X-basis measurement after Z collapses the qubit to a new eigenstate of X, erasing the Z information. Measured with high statistical significance.

## Real-time feedforward

The full feedback loop is demonstrated:
1. Measure nuclear spin qubit state with QND readout
2. Camera output → FPGA processing → classical decision
3. Apply correction RF pulse to deterministically re-prepare a target qubit state

This closes the feedback loop in real time, demonstrating the complete toolbox for syndrome-based error correction: measure → process → correct.

## Connection to ququart and MCO

The same cycling transition and cyclicity properties underlie the single-state QND readout in the [[ququart]] architecture (source: two-qubit encoding JC 2024.pdf). The QND readout at 58 G is also compatible with the [[omg-architecture]] midcircuit operation schemes, providing an alternative imaging approach to the shelving-based JILA scheme.

## Related pages

- [[nuclear-spin-qubit]]
- [[midcircuit-measurement]]
- [[ytterbium-171]]
- [[narrow-line-cooling]]
- [[quantum-error-correction]]
- [[ququart]]
