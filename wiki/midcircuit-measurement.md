# Midcircuit Measurement

**Summary**: Midcircuit operations (MCOs) in ¹⁷¹Yb tweezer arrays measure and reset ancilla qubits without disturbing data qubits, by shelving data qubits to the transparent ³P₀ state and exploiting the near-perfect cycling transition on ³P₁ for quantum-nondemolition readout.

**Sources**: mcm omg AK 2023.pdf, readout spin qubit JC 2023.pdf, two-qubit encoding JC 2024.pdf, high F entanglement AK 2025-26.pdf

**Last updated**: 2026-04-25

---

## Why midcircuit operations matter

Fault-tolerant quantum computation requires the ability to:
1. Measure syndrome qubits mid-circuit to detect errors
2. Reset measured qubits to a known state
3. Apply feedforward corrections conditioned on measurement outcomes
4. Do all this without disturbing data qubits stored nearby

In most neutral-atom platforms, measurement requires resonant imaging light that affects all atoms, making it impossible to distinguish "data" atoms from "ancilla" atoms. The ¹⁷¹Yb omg architecture solves this by making the data qubit manifold (³P₀) completely transparent to all measurement operations.

## The midcircuit operation protocol

The JILA group demonstrated the following MCO sequence (source: mcm omg AK 2023.pdf):

1. **Shelve data qubits** (clock π-pulse: ¹S₀ → ³P₀ using motional-preserving pulse)
2. **Measure/reset ancilla** (image in ¹S₀ via 556 nm, reset via optical pumping)
3. **Ground-state cool ancilla** (Raman sideband cooling: ¹S₀)
4. **Unshelve data qubits** (reverse clock π-pulse: ³P₀ → ¹S₀)

During step 2, data qubits in ³P₀ are completely spectator. Results:
- **Data qubit coherence retained**: 95% after ~20 ms MCO protocol
- **Imaging fidelity**: 99.8% site assignment, 0.19% loss per image in 3.5 ms
- MCO enables spin measurement, spin reset, and motional reset of ancilla atoms

## Motional-preserving pulse (MPP)

A key technical challenge: the clock π-pulse (¹S₀ → ³P₀ shelving) in a tight tweezer causes **motional heating** due to photon recoil and differential AC Stark shift. A standard π-pulse at 578 nm gives Δn̄ = 9(1) × 10⁻² per shelving operation.

The JILA group introduced a **CORPSE composite pulse sequence** (MPP) that suppresses this heating to Δn̄ = 4(2) × 10⁻³ per shelving — a ~20× improvement (source: mcm omg AK 2023.pdf). This is critical for preserving motional coherence in protocols requiring many shelving operations.

## QND readout via ³P₁ cycling

For quantum-nondemolition (QND) readout of the nuclear spin qubit in ¹S₀, the key requirement is a highly cyclic transition. The Covey group identified a specific cycling scheme on the ³P₁ transition (source: readout spin qubit JC 2023.pdf):

At B = 58 G, the mF = −3/2 excited state (F = 3/2 manifold of ³P₁ in ¹⁷¹Yb) decays back to mF = −1/2 (the "bright" qubit state) with near-unity probability:
- **Cyclicity**: ~10⁵ (ratio of cycling photons to qubit-depolarizing photons)
- **Qubit depolarization probability per readout photon**: ≈ 10⁻⁵
- **Scaling**: depolarization ∝ 1/B² (improving at higher fields)

This enables **repetitive QND readout** without significantly disturbing the qubit:
- **State discrimination fidelity**: 0.993(4)
- **State-averaged readout survival**: 0.994(3)
- **Qubit depolarization per 12 ms readout**: 0.004(4) (at 58 G)

## Real-time feedforward

The Covey group demonstrated real-time quantum feedforward (source: readout spin qubit JC 2023.pdf):
1. Measure nuclear spin qubit in real time (camera → FPGA → coil control)
2. Apply a correction pulse to deterministically re-prepare a target qubit state based on the outcome
3. Latency compatible with the decoherence time

This demonstrates the complete feedback loop needed for error correction: measure → process → correct.

## Fundamental demonstrations

Using QND repeated measurements, the Covey group demonstrated:
- **Non-commuting quantum measurements**: X-basis measurement after Z-measurement collapses the qubit to a new eigenstate (textbook demonstration with direct observation)
- **Quantum Zeno effect**: rapid repetitive measurements suppress qubit evolution

## Comparison of approaches

| Group | Key feature | Data qubit isolation | Readout fidelity |
|---|---|---|---|
| JILA (PhysRevX.13.041035) | Full MCO in omg architecture | ³P₀ shelving | 99.8% site |
| Covey/UIUC (PRXQuantum.4.030337) | QND repetitive readout at 58 G | Direct ¹S₀ cycling | 99.3% state |

Both approaches are complementary. The JILA approach enables full MCO within a universal circuit; the Covey approach achieves non-destructive spin readout with explicit QND character.

## Related pages

- [[omg-architecture]]
- [[ytterbium-171]]
- [[nuclear-spin-qubit]]
- [[narrow-line-cooling]]
- [[quantum-error-correction]]
- [[ququart]]
- [[mcm-omg-ak-2023]]
- [[readout-spin-qubit-jc-2023]]
