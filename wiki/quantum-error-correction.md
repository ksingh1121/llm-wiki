# Quantum Error Correction

**Summary**: Quantum error correction in ¹⁷¹Yb tweezer arrays exploits the platform's unique erasure-dominant error model to achieve dramatically improved fault-tolerance thresholds, with the [[4,2,2]] error-detecting code and [[erasure-conversion]] demonstrated experimentally in 2025.

**Sources**: erasure conversion JT-SK 2022.pdf, high F gates and mcm JT 2023.pdf, erasure JT 2026.pdf, two-qubit encoding JC 2024.pdf

**Last updated**: 2026-04-25

---

## Background: Pauli vs. erasure errors

Standard quantum error correction theory assumes **Pauli errors** — bit flips (X), phase flips (Z), or both (Y) — that keep the qubit in the qubit subspace. The decoder must determine both the location and type of each error from syndrome measurements.

**Erasure errors** occur when a qubit leaves the qubit subspace to a known, detectable location. The decoder only needs to determine the error type, not its location. For the surface code:
- Pauli threshold: ~0.94% (depolarizing noise model, circuit level)
- Erasure threshold: ~50% (percolation limit)
- Mixed threshold (erasure fraction Re = 0.98): ~4.15% (source: erasure conversion JT-SK 2022.pdf)

Sub-threshold logical error suppression is also dramatically improved: a d = 5 code with Re = 0.98 erasures achieves the same logical error rate as a pure-Pauli d = 7 code, using approximately half the physical qubits (source: erasure conversion JT-SK 2022.pdf).

## Surface code with erasures

Monte Carlo simulations for the surface code with a mixed Pauli + erasure noise model (source: erasure conversion JT-SK 2022.pdf):

| Erasure fraction Re | Threshold ε_th |
|---|---|
| 0 (pure Pauli) | 0.937% |
| 0.5 | 1.7% |
| 0.9 | 3.0% |
| 0.98 | 4.15% |

The physical gate error budget for ¹⁷¹Yb m-qubit: εphys ≈ 2% (raw), with ~33–95% converted to erasures depending on detection efficiency.

## [[4,2,2]] error-detecting code

The [[4,2,2]] code is a 4-qubit, 2-logical-qubit, distance-2 code that can detect (but not correct) any single error. It serves as a testbed for logical operations with error detection.

Experimental realization in ¹⁷¹Yb (source: erasure JT 2026.pdf):

| Post-selection level | Logical state prep fidelity |
|---|---|
| Parity post-selection only | 0.981(2) |
| Parity + flag qubit | 0.990(1) |
| Parity + flag + erasure information | 0.995(1) |

Unconditional decoding improvement from erasure information: **1.9× reduction in logical error rate**.

## Logical qubit teleportation

Teleporting a logical qubit between two [[4,2,2]] code blocks requires an entangled resource state and a measurement. With erasure information:
- Success probability without erasure: 0.771(9)
- Success probability with adaptive ancilla selection (discard ancillas with detected erasures): 0.802(8)

The "adaptive ancilla selection" strategy preferentially uses ancilla atoms with no detected erasures for the resource state, directly exploiting the known locations of errors (source: erasure JT 2026.pdf).

## Zone-based architecture for QEC

Fault-tolerant quantum computation requires executing syndrome extraction circuits repeatedly. Princeton's zone-based architecture (source: erasure JT 2026.pdf) enables this:
1. **Storage zone**: data qubits stored idle in tweezers
2. **Gate zone**: transport data and ancilla qubits, apply gates, measure ancillas
3. **Reservoir**: continuously replenish lost atoms (see [[atom-transport]])
4. **FPGA real-time processing**: decode syndromes, apply corrections in real time

Transport errors are biased toward erasures (see [[atom-transport]]), maintaining the erasure-dominant error model throughout the circuit.

## Flag qubits

Flag qubits detect "hook errors" — weight-1 faults in the syndrome extraction circuit that propagate to weight-2 data errors. In a qubit-based approach, flags require extra ancilla qubits and gates. In the ¹⁷¹Yb [[ququart]] approach (source: two-qubit encoding JC 2024.pdf), a flag can be implemented using the second logical qubit encoded in the same atom as the syndrome ancilla, reducing physical qubit overhead.

## Open questions and next steps

- Demonstrating **distance-3 (d=3) surface code** with real-time decoding and erasure-enhanced threshold
- Improving single- and two-qubit gate fidelity to << 1% to operate well below threshold
- Scaling to arrays of 100–1000 physical qubits
- Combining erasure conversion with biased noise models (where Z errors are more common than X errors) for further threshold improvements

## Related pages

- [[erasure-conversion]]
- [[ytterbium-171]]
- [[metastable-qubit]]
- [[omg-architecture]]
- [[ququart]]
- [[atom-transport]]
- [[rydberg-blockade]]
- [[erasure-conversion-jt-sk-2022]]
- [[erasure-jt-2026]]
