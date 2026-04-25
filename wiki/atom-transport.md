# Atom Transport

**Summary**: Zone-based architectures using AOD-controlled tweezer transport shuttle ¹⁷¹Yb atoms between a storage zone (idle qubits) and a gate zone (active operations), enabling connectivity between arbitrary pairs of qubits while maintaining coherence, with transport errors biased toward detectable atom loss.

**Sources**: erasure JT 2026.pdf, continuous loading JT 2025.pdf, high F entanglement AK 2025-26.pdf

**Last updated**: 2026-04-25

---

## Zone-based architecture

For large-scale fault-tolerant quantum computation, a reconfigurable connectivity is needed: any qubit must be able to interact with any other qubit, without requiring all-to-all physical connections. In neutral-atom arrays, this is achieved by physically transporting atoms between zones:

- **Storage zone**: atoms idle in their tweezers, maintaining coherence
- **Gate zone**: selected pairs of atoms brought together for Rydberg entangling gates
- **Reservoir zone**: freshly loaded atoms waiting to replace lost qubits (see [[continuous-loading-jt-2025]])

The first implementation in ¹⁷¹Yb using metastable qubits was demonstrated by Princeton (source: erasure JT 2026.pdf).

## AOD-based transport

Atoms are transported by dynamically repositioning tweezer traps using acousto-optic deflectors (AODs). An AOD steers a laser beam by changing the RF drive frequency, allowing continuous, programmable 2D repositioning. Key parameters from Princeton (source: erasure JT 2026.pdf):

- **Transport distance**: ~100 µm per trip (storage ↔ gate zone)
- **Trip time**: 2.5 ms
- **Combined dephasing + bit-flip error per one-way trip**: < 6 × 10⁻⁴
- **FPGA control**: real-time reconfiguration synchronized with gate operations

## Erasure-biased transport errors

A critical design feature of the Princeton transport implementation: errors during transport are biased toward **atom loss** (erasure) rather than coherent dephasing. This is achieved by carefully orienting the magnetic bias field:

The 3P₀ nuclear spin qubit (m-qubit) experiences a vector light shift from the moving tweezer beam. If the bias field B₀ is parallel to the AOD-controlled synthetic field direction, this creates a fluctuating quantization axis during transport, causing dephasing. Instead, Princeton orients B₀ **perpendicular** to the AOD synthetic field:

B_SLM ∥ B_AOD ⊥ B₀

In this geometry, transport-induced perturbations cause the effective field to rotate, which projects states outside the qubit subspace — appearing as atom loss rather than dephasing. This makes transport errors erasure-detectable, consistent with the overall erasure conversion strategy (source: erasure JT 2026.pdf).

## Amplitude-robust CZ gate

Related to transport, Princeton also developed an **amplitude-robust (AR) CZ gate** (source: erasure JT 2026.pdf) for use in the gate zone. The AR gate uses phase-modulated Rydberg drives to suppress sensitivity to intensity fluctuations:

| Gate type | Error sensitivity | Fidelity | UV time |
|---|---|---|---|
| Time-optimal (TO) | ε ∝ (ΔI/I)² | 98.9(1)% | baseline |
| Amplitude-robust (AR) | ε ∝ (ΔI/I)⁴ | 98.4(1)% | +60% |

The AR gate is nearly unchanged in fidelity when UV intensity is deliberately varied by large amounts, providing robustness against intensity inhomogeneity across the array. The AR gate also produces ~31% erasure fraction from gate errors.

## Continuous atom replacement

Atom loss accumulates during deep circuits, eventually emptying computation zones. The Princeton group solved this with a continuous-feed reservoir system (source: continuous loading JT 2025.pdf):

- **Reservoir distance**: ~300 µm from computation zone
- **Loading rate**: up to 500 cycles/second (1 ms loading time)
- **Full qubit preparation**: 30–50 cycles/second (imaging + cooling + 3P₀ initialization)
- **Disturbance to existing qubits**: None — ³P₀ qubits are completely immune to the loading and preparation light
- Coherence verification: T₂* = 0.69 s (reload) vs. 0.73 s (control), T₂,Hahn = 5.4 s (reload) vs. 7.1 s (control) — statistically identical (source: continuous loading JT 2025.pdf)

See [[continuous-loading-jt-2025]] for details.

## Loss-resolved spin readout during transport

Atoms loaded from the reservoir need their spin state initialized. The Princeton group uses a loss-resolved two-image Raman readout:
1. Apply a Raman pulse to transfer |0⟩ → ¹S₀ bright state; image
2. Apply second pulse to transfer |1⟩ → ¹S₀ bright state; image
3. Both outcomes identified; atom loss between images is flagged as erasure

Correct outcome probability: **99.27(10)%** conditioned on no loss.

## JILA transport

The JILA 2025 paper (source: high F entanglement AK 2025-26.pdf) demonstrated atom rearrangement in a 2D array using AODs for quantum simulation and computing protocols, including construction of 2D ladder geometry configurations for GHZ state preparation. Specific transport error budget was not the focus.

## Related pages

- [[ytterbium-171]]
- [[metastable-qubit]]
- [[erasure-conversion]]
- [[quantum-error-correction]]
- [[omg-architecture]]
- [[erasure-jt-2026]]
- [[continuous-loading-jt-2025]]
