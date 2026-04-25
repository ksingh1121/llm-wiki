# Fast, Continuous and Coherent Atom Replacement in a Neutral Atom Qubit Array

**Summary**: Princeton demonstrates continuous atom replacement for ¹⁷¹Yb metastable qubits at 30–50 cycles/second using a reservoir 300 µm from the computation zone, with 1 ms loading time and zero measurable disturbance to existing ³P₀ qubits — removing the last major obstacle to unlimited-depth fault-tolerant neutral-atom computation.

**Sources**: continuous loading JT 2025.pdf

**Last updated**: 2026-04-25

---

## Citation

Yiyi Li, Yicheng Bao, Michael Peper, Chenyuan Li, Jeff D. Thompson.
*Fast, Continuous and Coherent Atom Replacement in a Neutral Atom Qubit Array.*
arXiv:2506.15633v1 (2025).

## The problem

Fault-tolerant quantum computation requires executing many rounds of error correction. In each round, some fraction of physical qubits is lost (from Rydberg decay, background collisions, or other mechanisms). Without replacement, the qubit array slowly empties, limiting circuit depth.

Previous approaches to atom reloading required:
- 90+ ms per loading cycle (MOT collection and transport)
- Interrupting all computation (imaging light disturbs ground-state qubits)
- Spatial separation or species separation to isolate computation from reloading

For ¹S₀ ground-state qubits, reloading is fundamentally incompatible with simultaneously preserving qubit coherence, because MOT and imaging light resonantly scatter off the qubit atoms.

## The ³P₀ solution

The ¹⁷¹Yb ³P₀ metastable qubit is **completely immune** to all MOT, imaging, and cooling light. This means:
- Fresh atoms can be loaded, cooled, and initialized in ¹S₀ while existing qubits remain in ³P₀
- No spectral or spatial isolation required between reloading and computing zones
- Reloading and computation can proceed simultaneously and continuously

## Apparatus design

- **Computation zone**: main tweezer array in ³P₀ qubit operation
- **Reservoir zone**: ~300 µm from computation zone, continuously fed by a 3D MOT via a cavity-enhanced transport ODT at ~35 cm
- **Transport ODT**: brings atoms from the 3D MOT into the reservoir at high flux

## Loading performance

| Metric | Value |
|---|---|
| Loading rate | up to **500 cycles/second** |
| Loading time per atom | **1 ms** |
| Atom flux from reservoir | **7.3 × 10⁴ atoms/s** |
| No observable reservoir depletion | confirmed |
| Full qubit prep (LAC + image + cool + init to ³P₀) | **30 cycles/s** |
| With non-destructive spin readout | **50 cycles/s** |

At 30 cycles/second, a lost qubit is replaced within ~33 ms on average. For typical Rydberg gate cycle times of ~1–10 ms, this corresponds to ~3–30 gate cycles between replacement events.

## Compatibility: zero disturbance to existing qubits

The key validation: do the reloading operations (MOT, imaging light, cooling, Raman) disturb atoms already in ³P₀?

Coherence measurements with and without simultaneous reloading:

| Property | No reloading | With reloading |
|---|---|---|
| T₁ | 1.30(3) s | 1.35(4) s |
| T₂* | 0.69(2) s | 0.73(2) s |
| T₂ (Hahn) | 7(1) s | 5.4(9) s |

All differences are within 1σ statistical uncertainty. The reloading has **zero measurable effect** on qubit coherence. This is expected from the physics — ³P₀ is transparent to all reloading light — but the experimental verification is the key contribution.

## Loss-resolved spin readout

Atoms extracted from the reservoir need to be initialized into a specific spin state before use. The Princeton group uses a **two-image loss-resolved Raman readout**:

1. Apply Raman π-pulse: |0⟩ → ¹S₀ bright; image → identifies |0⟩
2. Apply second Raman π-pulse: |1⟩ → ¹S₀ bright; image → identifies |1⟩
3. Atom loss between images flagged as erasure

**Correct outcome probability**: **99.27(10)%** conditioned on no loss between images.

## Implications for fault-tolerant computing

With continuous atom replacement at 30 cycles/second:
- Circuits of **unlimited depth** are in principle achievable (atom loss rate < replacement rate for typical physical error rates)
- Combined with the erasure conversion scheme (high F gates and mcm JT 2023.pdf, erasure JT 2026.pdf), this removes both the qubit-count and circuit-depth limitations of the platform
- The remaining limitation is gate fidelity (currently 98.4–99.4%), not circuit depth or qubit number

The authors note this is the "last roadblock" for deep fault-tolerant circuits in neutral-atom systems.

## Related pages

- [[metastable-qubit]]
- [[atom-transport]]
- [[erasure-conversion]]
- [[omg-architecture]]
- [[ytterbium-171]]
- [[quantum-error-correction]]
- [[erasure-jt-2026]]
- [[high-f-gates-and-mcm-jt-2023]]
