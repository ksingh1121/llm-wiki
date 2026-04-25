# Ququart

**Summary**: A ququart in ¹⁷¹Yb encodes two complete logical qubits in the four-dimensional Hilbert space {|¹S₀,↑⟩, |¹S₀,↓⟩, |³P₀,↑⟩, |³P₀,↓⟩} of a single atom, enabling native two-qubit intra-atom gates, compact error correction, and quantum simulation with reduced hardware overhead.

**Sources**: two-qubit encoding JC 2024.pdf, omg JC 2022.pdf, high F entanglement AK 2025-26.pdf

**Last updated**: 2026-04-25

---

## The ququart space

A single ¹⁷¹Yb atom in the [[omg-architecture]] has four addressable, long-lived states:

| Label | State | Electronic | Nuclear spin |
|---|---|---|---|
| |00⟩ | |¹S₀, mF = +1/2⟩ | g-qubit |↑⟩ |
| |01⟩ | |¹S₀, mF = −1/2⟩ | g-qubit |↓⟩ |
| |10⟩ | |³P₀, mF = +1/2⟩ | m-qubit |↑⟩ |
| |11⟩ | |³P₀, mF = −1/2⟩ | m-qubit |↓⟩ |

This is a 4-dimensional (ququart) Hilbert space. The first qubit (logical) is encoded in the electronic manifold (¹S₀ vs ³P₀), and the second qubit is encoded in the nuclear spin.

## Intra-ququart gates (single-atom, two-qubit)

Two-qubit gates within a single atom are implemented using combinations of:
- **Nuclear spin rotations** (Raman or RF): rotate within a manifold (|00⟩ ↔ |01⟩ or |10⟩ ↔ |11⟩) — these are "single-qubit" rotations on qubit 2, conditioned on qubit 1 being in g or m
- **Clock π-pulses** (578 nm): transfer between manifolds selectively, e.g., |01⟩ ↔ |11⟩ or |00⟩ ↔ |10⟩, depending on nuclear spin state — these implement a CNOT on qubit 1 conditioned on qubit 2

The combination of clock and nuclear-spin gates generates the full SU(4) gate set within the ququart, without any inter-atom interactions (source: two-qubit encoding JC 2024.pdf).

## Inter-ququart gates (two-atom, up to four-qubit)

Entangling operations between two ququarts are achieved via Rydberg blockade excitation from ³P₀ (302 nm UV):
- **Two-qubit inter-atom gate**: blockade on the |m,x⟩ component (where x = ↑ or ↓); results in a native CZ on the "clock qubit" pair, conditioned on specific nuclear spin states
- **Four-qubit gate**: by choosing the Rydberg blockade condition to depend on the full ququart state, native four-qubit entangling operations are accessible

This native four-qubit gate is hardware-impossible for qubit-based encodings (source: two-qubit encoding JC 2024.pdf).

## Single-state QND readout

A key feature of the ququart: the state |00⟩ = |g,↑⟩ can be read out non-destructively using a cycling transition on ³P₁ at 58 G (same as the Covey QND scheme — see [[midcircuit-measurement]]). This is a **single-state projective measurement**: it projects onto |00⟩ vs. "not |00⟩" without distinguishing the other three states.

This is physically a "quantum non-demolition absorbing-state measurement": if the atom is in |00⟩, it scatters photons indefinitely (bright); if in any other state, it scatters nothing (dark), and the measurement does not disturb those states (source: two-qubit encoding JC 2024.pdf).

## Applications

### Entanglement distillation
Within a single ququart, intra-atom two-qubit gates can distill Bell pairs from multiple noisy copies without any inter-atom operations. This is impossible with single-qubit atoms and requires multiple physical qubits per atom in a qubit-based architecture (source: two-qubit encoding JC 2024.pdf).

### Flag-based quantum error correction
Using ququarts as ancillas with native intra-atom two-qubit gates, flag circuits (which detect hook errors in syndrome extraction) can be implemented with fewer physical atoms. The threshold improves relative to qubit-based ancillas because fewer inter-atom gates are needed (source: two-qubit encoding JC 2024.pdf).

### AKLT spin-1 phase
The Affleck-Kennedy-Lieb-Tasaki (AKLT) state — a symmetry-protected topological (SPT) phase of spin-1 particles — can be prepared in a constant-depth circuit using ququarts, because each ququart naturally encodes a spin-1 particle. Demonstrated with a shallow circuit on a small array (source: two-qubit encoding JC 2024.pdf).

### Measurement-induced phase transitions
The single-state QND readout implements an "absorbing state" dynamic: once a ququart is measured to be in |00⟩ and reset, it stays there. This maps to directed percolation universality, enabling study of measurement-induced phase transitions and absorbing-state dynamics in a programmable quantum system (source: two-qubit encoding JC 2024.pdf).

## Related pages

- [[ytterbium-171]]
- [[omg-architecture]]
- [[metastable-qubit]]
- [[nuclear-spin-qubit]]
- [[midcircuit-measurement]]
- [[erasure-conversion]]
- [[quantum-error-correction]]
- [[two-qubit-encoding-jc-2024]]
