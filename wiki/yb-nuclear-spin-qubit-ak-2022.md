# Ytterbium Nuclear-Spin Qubits in an Optical Tweezer Array (JILA 2022)

**Summary**: The first realization of ¹⁷¹Yb nuclear spin qubits in optical tweezers by the Kaufman group at JILA, achieving near-deterministic array loading (96%), 3D motional ground-state cooling, T₂* = 3.7 s coherence, and fast Raman-driven single-qubit gates with 5.2 × 10⁻³ error — published simultaneously with the Princeton paper PhysRevX.12.021028.

**Sources**: yb nuclear spin qubit AK 2022.pdf

**Last updated**: 2026-04-25

---

## Citation

Alec Jenkins, Joanna W. Lis, Aruku Senoo, William F. McGrew, Adam M. Kaufman.
*Ytterbium Nuclear-Spin Qubits in an Optical Tweezer Array.*
Physical Review X **12**, 021027 (2022).

## Key contributions

This paper and nuclear spin qubit JT 2022.pdf (Princeton) are published back-to-back and together establish ¹⁷¹Yb as a fully operational qubit platform. JILA's specific contributions are:
1. **Near-deterministic loading** using the narrow ³P₁ line for light-assisted collisions (LAC)
2. **3D motional ground-state cooling** via Raman sideband cooling
3. **Strong-drive Raman scheme** for fast sub-µs nuclear spin gates
4. **Long coherence** in a 10×10 array

## Near-deterministic loading

The first single-atom loading scheme for alkaline-earth atoms in tweezers. The JILA scheme uses:
- **Narrow-line light-assisted collisions**: 556 nm light near the ³P₁ transition drives atom pairs to undergo molecular state collisions that expel one atom, leaving 0 or 1 atom
- **Controlled LAC**: the narrow linewidth allows precise energy resolution of the inelastic collision, making the one-atom outcome highly probable
- **Loading efficiency**: **96.0(1.4)%** for a single tweezer; **92.73(8)%** across a 10×10 (100-site) array

This was the first demonstration of near-unity filling for alkaline-earth atoms, comparable to what had been achieved for alkali atoms using similar LAC schemes.

## Motional ground-state cooling

After LAC loading, Raman sideband cooling on the ¹S₀ nuclear spin transitions (driven through ³P₁) cools the atoms to near the 3D motional ground state:
- **n̄_r = 0.14** (radial mode)
- **n̄_z = 0.13** (axial mode)

This is important for two reasons: (1) it reduces motional dephasing of the qubit, and (2) it ensures the atom is in a well-defined motional state for subsequent gate operations (which are Lamb-Dicke limited).

## Nuclear spin qubit coherence

The nuclear spin qubit in ¹S₀ is realized as:
- |0⟩ = |¹S₀, mF = +1/2⟩
- |1⟩ = |¹S₀, mF = −1/2⟩

Coherence measurements:
- **T₂*** = **3.7(4) s** (Ramsey, Gaussian decay — magnetic noise limited)
- **T₂ (echo)** = **7.9(4) s** (Hahn echo, exponential decay)

The magnetic-noise-dominated decoherence gives a Gaussian T₂* decay, while the echo removes low-frequency noise to reveal the longer exponential T₂. Both are orders of magnitude longer than any gate timescale.

## Strong-drive Raman scheme

The nuclear Zeeman splitting at low B field (~1 G) is only a few kHz. Driving individual transitions requires either very precise frequency control or operating in a regime where both mF transitions are driven simultaneously. JILA's **strong-drive scheme** operates with Raman Rabi frequency Ω_R >> ΔN (nuclear Zeeman splitting):

- **π/2 gate time**: **170 ns** (extremely fast — avoids laser phase noise accumulation)
- **Randomized benchmarking error per Clifford gate**: **5.2(5) × 10⁻³**

The dominant error source is laser intensity noise, which can be reduced in future work to reach the coherence-limited regime.

## Comparison with Princeton (PhysRevX.12.021028)

| Feature | JILA | Princeton |
|---|---|---|
| Loading scheme | LAC on ³P₁ | Direct loading + imaging |
| Loading efficiency | 92.7% (array), 96% (single) | Not separately stated |
| Gate scheme | Raman (170 ns π/2) | RF (slower) |
| Single-qubit fidelity | 5.2×10⁻³ error | 99.959(6)% (higher) |
| T₂* | 3.7 s | 1.24 s |
| T₂ (echo) | 7.9 s | ~5 s |
| Magic wavelength used | 532 nm | 486.78 nm (discovered) |

JILA demonstrated better loading and longer T₂* at lower B field; Princeton achieved higher single-qubit gate fidelity and discovered the 486 nm magic wavelength for nuclear spin imaging.

## Related pages

- [[nuclear-spin-qubit]]
- [[ytterbium-171]]
- [[narrow-line-cooling]]
- [[omg-architecture]]
- [[rydberg-blockade]]
- [[nuclear-spin-qubit-jt-2022]]
