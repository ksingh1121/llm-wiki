# An Architecture for Two-Qubit Encoding in Neutral Ytterbium-171 Atoms

**Summary**: The Covey group (UIUC) proposes and partially demonstrates the ququart architecture for ¹⁷¹Yb, encoding two logical qubits per atom in the four-dimensional {|g,↑⟩, |g,↓⟩, |m,↑⟩, |m,↓⟩} Hilbert space, enabling native intra-atom two-qubit gates, single-state QND readout, and demonstrations of entanglement distillation and the AKLT topological phase.

**Sources**: two-qubit encoding JC 2024.pdf

**Last updated**: 2026-04-25

---

## Citation

Zhubing Jia, William Huie, Lintao Li, Won Kyu Calvin Sun, Xiye Hu, Aakash, Healey Kogan, Abhishek Karve, Jong Yeon Lee, Jacob P. Covey.
*An Architecture for Two-Qubit Encoding in Neutral Ytterbium-171 Atoms.*
npj Quantum Information **10**, 97 (2024).

## The ququart concept

Standard neutral-atom quantum computing encodes one qubit per atom. The ¹⁷¹Yb [[omg-architecture]] provides four distinct, long-lived states per atom:

| Label | State | Description |
|---|---|---|
| |00⟩ | |¹S₀, mF = +1/2⟩ | Ground, spin up |
| |01⟩ | |¹S₀, mF = −1/2⟩ | Ground, spin down |
| |10⟩ | |³P₀, mF = +1/2⟩ | Metastable, spin up |
| |11⟩ | |³P₀, mF = −1/2⟩ | Metastable, spin down |

This 4-dimensional Hilbert space (a "ququart") encodes two complete logical qubits. Qubit 1 (electronic) = {¹S₀, ³P₀}. Qubit 2 (nuclear spin) = {↑, ↓}.

## Gate set

### Intra-ququart gates (single atom, two-qubit)

All operations within one ququart are implemented without any Rydberg excitation:
- **Nuclear spin gates** (Raman or RF): rotate within a manifold (|00⟩ ↔ |01⟩ or |10⟩ ↔ |11⟩) — acts as a single-qubit gate on qubit 2
- **Selective clock π-pulses**: transfer specific nuclear spin components between manifolds — implements a CNOT between qubit 1 (control, nuclear spin) and qubit 2 (electronic)

Combined, these generate the full SU(4) gate set within a single atom. This is a unique feature: a complete two-qubit gate without any inter-atom coupling.

### Inter-ququart gates (two atoms)

Entanglement between ququarts is generated via Rydberg blockade from ³P₀ (302 nm UV). Depending on which nuclear spin component drives the Rydberg excitation:
- **Two-qubit inter-atom gate**: CZ conditioned on a specific nuclear spin state and electronic state
- **Four-qubit gate**: with appropriate blockade conditions, a native four-qubit entangling gate involving all four levels of both ququarts

## Single-state QND readout

The state |00⟩ = |¹S₀, ↑⟩ can be read out non-destructively using the cycling ³P₁ mJ = −3/2 transition at 58 G (from the Covey group's earlier QND work, readout spin qubit JC 2023.pdf):
- |00⟩ → bright (scatters photons)
- |01⟩, |10⟩, |11⟩ → dark (no photons, qubit state preserved)

This is an **absorbing-state QND measurement**: projects onto |00⟩ (bright, absorbing) vs. all other states (dark). Repeated measurements keep |00⟩ → |00⟩ (the absorbing state).

## Demonstrated applications

### Entanglement distillation
Within a single ququart, the intra-atom two-qubit gates can distill a Bell pair from two noisy copies, entirely within one atom. This would normally require two physical qubits and inter-atom gates. The ququart implementation uses only intra-atom operations (source: two-qubit encoding JC 2024.pdf).

### Flag-based QEC
Using ququarts as ancillas, flag circuits (which catch hook errors in syndrome extraction) can be implemented with fewer atoms, because the intra-atom two-qubit gates replace some ancilla-ancilla Rydberg gates. Threshold improvement demonstrated in simulations (source: two-qubit encoding JC 2024.pdf).

### AKLT spin-1 phase
The AKLT (Affleck-Kennedy-Lieb-Tasaki) ground state of the spin-1 Heisenberg chain is a symmetry-protected topological (SPT) phase. Each spin-1 particle is naturally encoded as a ququart. The AKLT state can be prepared in a **constant-depth circuit** using ququarts (source: two-qubit encoding JC 2024.pdf), demonstrated experimentally on a small array.

### Measurement-induced phase transitions
The single-state QND readout implements an "absorbing state" dynamics: once projected to |00⟩, the state is absorbed. This maps the dynamics to a directed percolation problem, enabling experimental study of measurement-induced phase transitions and absorbing-state universality classes (source: two-qubit encoding JC 2024.pdf).

## Resource efficiency

The ququart architecture encodes two qubits per atom, nominally halving the required number of atoms for a given number of logical qubits. More importantly, the native intra-atom two-qubit gates have zero Rydberg error budget (only laser/RF noise), making them effectively perfect compared to inter-atom Rydberg gates. Error correction circuits can therefore favor architectures that maximize use of intra-atom gates.

## Related pages

- [[ququart]]
- [[omg-architecture]]
- [[metastable-qubit]]
- [[nuclear-spin-qubit]]
- [[midcircuit-measurement]]
- [[quantum-error-correction]]
- [[erasure-conversion]]
- [[ytterbium-171]]
