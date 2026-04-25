# High-Fidelity Gates and Mid-Circuit Erasure Conversion in an Atomic Qubit

**Summary**: First experimental realization of the ³P₀ metastable qubit in ¹⁷¹Yb with mid-circuit erasure detection, achieving T₁ = 23 s, single-qubit fidelity 99.90%, two-qubit CZ gate fidelity 98.0%, and 33% mid-circuit erasure detection — validating the erasure conversion proposal and establishing the metastable qubit as the leading platform for fault-tolerant neutral-atom computing.

**Sources**: high F gates and mcm JT 2023.pdf

**Last updated**: 2026-04-25

---

## Citation

Shuo Ma, Genyue Liu, Pai Peng, Bichen Zhang, Sven Jandura, Jahan Claes, Alex P. Burgers, Guido Pupillo, Shruti Puri, Jeff D. Thompson.
*High-Fidelity Gates and Mid-Circuit Erasure Conversion in an Atomic Qubit.*
Nature **622**, 279–284 (2023).

## Overview

This paper experimentally realizes the proposal of erasure conversion JT-SK 2022.pdf. It demonstrates:
1. The ³P₀ metastable qubit with exceptional coherence
2. High-fidelity single- and two-qubit gates using UV Rydberg excitation
3. Mid-circuit erasure detection with 20 µs fast imaging
4. Verification that erasure errors are indeed more frequent than Pauli errors

## Qubit properties

The ³P₀ nuclear spin qubit (m-qubit) in ¹⁷¹Yb:

| Property | Value |
|---|---|
| T₁ | **23(14) s** (³P₀ lifetime, hyperfine-mixing enhanced) |
| T₂* | **0.92(2) s** (magnetic-noise limited) |
| Single-qubit gate fidelity | **99.90(1)%** |

The long T₁ = 23 s confirms that the ³P₀ state is genuinely metastable at the level needed for quantum computing. The T₂* is shorter than the g-qubit (~3.7 s in JILA 2022) but still far longer than gate times.

## Two-qubit gate: UV Rydberg excitation

The gate uses **single-photon 302 nm excitation** from ³P₀ to the 6s59s ³S₁ F = 3/2 Rydberg state:
- Rabi frequency: **Ω/2π = 1.6 MHz** with only **6 mW UV power**
- Rydberg state: 6s59s ³S₁, F = 3/2, n = 59
- Gate protocol: symmetric CZ (π – 2π – π pulse sequence)

The single-photon excitation from ³P₀ is simpler than the two-photon scheme from ¹S₀, and the 6 mW power requirement is remarkably low, demonstrating the efficiency of the scheme.

**CZ gate fidelity (randomized benchmarking): 98.0(1)%**

This was the highest published Rydberg gate fidelity at time of publication, and demonstrated for the first time that the metastable encoding gave superior performance to the ground-state encoding.

## Mid-circuit erasure detection

After each gate cycle, a 20 µs 399 nm imaging pulse detects atoms that decayed to ¹S₀ during the gate:
- **Erasure detection fidelity**: 0.986 (probability of correctly identifying a decayed atom)
- **Erasure fraction detected**: ~33% of all gate errors

The detected erasure fraction (33%) is lower than the theoretical maximum (60–95%) because single-photon detection efficiency is less than 1. The estimated fraction of gate errors that are in principle detectable is ~60%.

## Error asymmetry

A significant finding: the probability of erasure during the gate depends strongly on the two-qubit input state:

- P(erasure | |1,1⟩) is **> 15× higher** than P(erasure | |0,0⟩)

This asymmetry arises because the Rydberg excitation only occurs when the qubit is in |1⟩. In the |1,1⟩ state, both atoms are excited to Rydberg, doubling the decay probability. This error asymmetry can be exploited by decoders to further improve fault-tolerance performance.

## Conditional gate fidelity

- **Conditional error rate** (conditioned on no erasure detected): **ε_c = 1.3(1) × 10⁻²**
- **Erasure error probability**: ~33% of gate errors are detected erasures
- Combined: the total gate error budget is consistent with the theoretical model

## Induced error on neighboring qubits during erasure detection

An important test: does the 20 µs 399 nm erasure detection pulse disturb neighboring qubits (which are still in ³P₀)?
- **Induced error probability on non-erased qubits**: < **10⁻⁵**

This confirms that erasure detection is truly non-destructive for qubits remaining in ³P₀.

## Impact

This paper established the metastable ³P₀ qubit as the leading encoding for fault-tolerant neutral-atom computing and directly motivated:
- rydberg modelling JT 2025.pdf: improved Rydberg state selection for 99.4% gates
- erasure JT 2026.pdf: logical qubit circuits with erasure conversion
- continuous loading JT 2025.pdf: continuous atom replacement for the metastable qubit platform

## Related pages

- [[metastable-qubit]]
- [[erasure-conversion]]
- [[rydberg-blockade]]
- [[quantum-error-correction]]
- [[ytterbium-171]]
- [[erasure-conversion-jt-sk-2022]]
- [[rydberg-modelling-jt-2025]]
- [[erasure-jt-2026]]
