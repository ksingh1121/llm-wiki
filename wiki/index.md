# Yb171 Quantum Computing — Index

A knowledge base for AMO physics research, focused on ytterbium-based quantum systems: optical clocks, tweezers, lattices, imaging, and control.

---

## Concept Pages

### Platform and atom
- [[ytterbium-171]] — Overview of ¹⁷¹Yb as a quantum computing platform: level structure, qubit types, groups, and timeline
- [[nuclear-spin-qubit]] — I=1/2 nuclear spin qubit in ¹S₀; coherence times (up to T₂*=12 s), gate operations, and fidelities
- [[metastable-qubit]] — ³P₀ m-qubit encoding; T₁=23 s, immunity to optical operations, erasure-dominant error model
- [[omg-architecture]] — Optical-metastable-ground architecture; three qubit manifolds, state transfer, midcircuit operations
- [[narrow-line-cooling]] — ³P₁ intercombination-line Doppler cooling to ~6 µK; imaging at 532/759 nm; LAC loading
- [[magic-wavelength]] — Magic wavelengths in ¹⁷¹Yb: 532 nm (imaging), 486.78 nm (Princeton), 759 nm (joint g+m magic)

### Rydberg physics
- [[rydberg-atoms]] — Rydberg atom properties, n-scaling laws, alkaline-earth specifics, Yb Rydberg series
- [[rydberg-blockade]] — Blockade mechanism, CZ gate protocols (symmetric, time-optimal, amplitude-robust), fidelity progression to 99.78%
- [[mqdt]] — Multichannel quantum defect theory for Yb; singlet-triplet mixing; hyperfine channel mixing in ¹⁷¹Yb
- [[ion-core-transitions]] — Yb⁺ 369 nm ion-core light shift on Rydberg state; >100× power efficiency advantage; autoionization satellites

### Quantum control and readout
- [[midcircuit-measurement]] — QND readout via ³P₁ cycling; clock shelving MCO protocol; motional-preserving pulse; 95% data coherence
- [[atom-transport]] — Zone-based AOD transport; <6×10⁻⁴ error/trip; erasure-biased transport errors; continuous atom replacement

### Error correction and encoding
- [[erasure-conversion]] — Converting Rydberg gate errors to detectable erasures; threshold 0.937%→4.15%; experimental realization
- [[quantum-error-correction]] — Surface code with erasures; [[4,2,2]] code; logical qubit teleportation; zone-based QEC architecture
- [[ququart]] — Two-qubit encoding per atom in {|g,↑⟩,|g,↓⟩,|m,↑⟩,|m,↓⟩}; intra-atom gates; AKLT phase; single-state QND

---

## Paper Summary Pages

### Foundational (2019–2022)
- [[narrow-line-cooling-jt-2019]] — Saskin et al., PRL 2019. First Yb in tweezers; narrow-line cooling at 532 nm magic wavelength; 6.4 µK
- [[rydberg-excitations-jt-2022]] — Wilson et al., PRL 2022. Rydberg states trapped in tweezers via Yb⁺ core; lifetime 4× enhanced at n=75
- [[yb-nuclear-spin-qubit-ak-2022]] — Jenkins et al. (JILA), PRX 2022. First ¹⁷¹Yb nuclear spin qubits; 96% loading; T₂*=3.7 s; strong-drive Raman gates
- [[nuclear-spin-qubit-jt-2022]] — Ma et al. (Princeton), PRX 2022. Universal gate set; 99.959% single-qubit; first Rydberg CZ (83% Bell); 486 nm magic wavelength
- [[ion-core-jt-2022]] — Burgers et al. (Princeton), PRX Quantum 2022. Ion-core Rydberg control; 98.7% suppression at 600 W/cm²; >100× power efficiency
- [[omg-jc-2022]] — Chen et al. (UIUC/Purdue), PRA 2022. Theoretical analysis of omg architecture; Rydberg structure, error budgets, magic polarization

### OMG and readout (2022–2023)
- [[erasure-conversion-jt-sk-2022]] — Wu et al. (Princeton/Yale), Nat. Commun. 2022. Erasure conversion proposal; Re=0.98; threshold 0.937%→4.15%; surface code simulations
- [[mcm-omg-ak-2023]] — Lis et al. (JILA), PRX 2023. Full omg midcircuit operations; 759 nm magic trap; T₂*=12 s; 99.968% g-qubit fidelity
- [[readout-spin-qubit-jc-2023]] — Huie et al. (UIUC), PRX Quantum 2023. QND repetitive readout; cyclicity ~10⁵; readout fidelity 0.993; Zeno effect

### Erasure conversion and advanced gates (2023–2024)
- [[high-f-gates-and-mcm-jt-2023]] — Ma et al. (Princeton), Nature 2023. First experimental ³P₀ erasure conversion; T₁=23 s; CZ 98.0%; 33% erasure detected
- [[rydberg-modelling-jt-2025]] — Peper et al. (Princeton), PRX 2025. MQDT spectroscopy; F=3/2 Förster resonance identified; CZ gate 99.4%
- [[two-qubit-encoding-jc-2024]] — Jia et al. (UIUC), npj Quant. Info. 2024. Ququart architecture; intra-atom two-qubit gates; AKLT phase; single-state QND

### Fault-tolerant circuits (2025 preprints)
- [[high-f-entanglement-ak-2025-26]] — Senoo et al. (JILA), arXiv 2025. Unified platform; 99.78% loss-detected gate; 20-atom GHZ; multi-qubit mapping across all manifolds
- [[erasure-jt-2026]] — Zhang et al. (Princeton), arXiv 2025. First logical qubits with erasure; [[4,2,2]] code; 1.9× improvement; zone-based transport
- [[continuous-loading-jt-2025]] — Li et al. (Princeton), arXiv 2025. Continuous atom replacement at 30 cycles/s; 1 ms load time; zero disturbance to ³P₀ qubits
