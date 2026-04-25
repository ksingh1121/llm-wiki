# Narrow-Line Cooling and Imaging of Ytterbium Atoms in an Optical Tweezer Array

**Summary**: The founding Princeton paper (2019) demonstrating ¹⁷⁴Yb in optical tweezers using narrow-line 556 nm cooling on the ³P₁ intercombination transition at the magic wavelength 532 nm, achieving 6.4 µK temperatures and high-fidelity imaging, and outlining the roadmap for ¹⁷¹Yb qubits.

**Sources**: narrow-line-cooling JT 2019.pdf

**Last updated**: 2026-04-25

---

## Citation

S. Saskin, J. T. Wilson, B. Grinkemeyer, J. D. Thompson.
*Narrow-Line Cooling and Imaging of Ytterbium Atoms in an Optical Tweezer Array.*
Physical Review Letters **122**, 143002 (2019).

## Overview

This paper is the entry point for all subsequent Yb tweezer work from the Princeton (Thompson) group. It demonstrates:
1. Stable loading and trapping of ¹⁷⁴Yb (the most abundant isotope, spinless) in a 12×12 (144-site) 2D optical tweezer array
2. Efficient cooling and imaging using the narrow ¹S₀ → ³P₁ intercombination line at the 532 nm magic wavelength
3. The roadmap (in discussion) for extending to ¹⁷¹Yb nuclear spin qubits, Rydberg gates, and tweezer clocks

## Experimental setup

- **Trap wavelength**: 532 nm (magic wavelength for ¹S₀ → ³P₁)
- **Trap depth**: ~0.29 mK typical
- **Array geometry**: 12×12, 4 µm site spacing, stochastic loading (no deterministic single-atom filling)
- **Imaging transition**: ¹S₀ → ³P₁ (mJ = 0), 556 nm, Γ = 2π × 182 kHz

## Key results

### Cooling temperature
Near-saturation illumination on the ³P₁ mJ = 0 transition achieves atom temperatures of **6.4(5) µK**, close to the 4.4 µK Doppler limit. This is remarkable for a tweezer array where tight confinement can complicate sub-Doppler cooling.

The near-magic condition at 532 nm (differential light shift of ³P₁ mJ = 0 only 1.6% of ground state trap depth) ensures the atom experiences essentially the same confining potential in both ground and excited states, preventing heating from differential AC Stark shifts during imaging.

### Imaging fidelity
- **Loss per image (bright → dark)**: P_b→d = 4.5(3) × 10⁻³
- **False positive rate**: P_d→b < 10⁻⁴
- **Exposure time**: 20–30 ms

False positive events are dominated by quantum jumps from the metastable ³P₀ state, highlighting the need to account for ³P₀ occupation in any imaging sequence. This directly motivates the omg architecture developed later.

### Metastable state observation
The paper demonstrates passive sensitivity to ³P₀ occupation: if an atom quantum-jumps to ³P₀ during one imaging cycle, it appears dark in the next image. This is the first experimental observation of the metastable state's role in tweezer experiments and foreshadows its central importance in the omg architecture.

## Physical insight: why the narrow line works

Conventional broad-line imaging (e.g., on ¹P₁ at 399 nm, Γ = 2π × 29 MHz) deposits many photon recoil energies during imaging, heating the atom and causing trap loss. The narrow ³P₁ line scatters far fewer photons per second at the same saturation parameter, but each photon gives the atom a similar recoil. The key advantage is **Doppler cooling efficiency**: the narrow linewidth means the scattering force has a steeper velocity-dependence, cooling more efficiently to lower temperatures.

At 532 nm magic wavelength, the trap and imaging beam provide the same confinement for ground and excited states, enabling steady-state Doppler cooling without the atom exploring different trap depths.

## Roadmap outlined

The paper explicitly identifies the following extensions:
- Load ¹⁷¹Yb for I = 1/2 nuclear spin qubits
- Use Rydberg states for two-qubit entangling gates
- Apply to optical lattice clocks in arrays

All three directions were realized by subsequent papers from the same group (nuclear spin qubit JT 2022.pdf, high F gates and mcm JT 2023.pdf).

## Related pages

- [[narrow-line-cooling]]
- [[magic-wavelength]]
- [[ytterbium-171]]
- [[omg-architecture]]
- [[nuclear-spin-qubit]]
