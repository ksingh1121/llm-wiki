# Narrow-Line Cooling

**Summary**: Narrow-line Doppler cooling on the ¹S₀ → ³P₁ intercombination transition (556 nm, Γ = 2π × 182 kHz) cools ytterbium atoms to ~6 µK in optical tweezers while causing minimal trap loss, enabling both high-fidelity imaging and near-ground-state temperatures.

**Sources**: narrow-line-cooling JT 2019.pdf, yb nuclear spin qubit AK 2022.pdf, nuclear spin qubit JT 2022.pdf, mcm omg AK 2023.pdf

**Last updated**: 2026-04-25

---

## The intercombination transition

The ¹S₀ → ³P₁ transition in ytterbium at 556 nm is a spin-forbidden intercombination line:
- **Natural linewidth**: Γ = 2π × 182 kHz (about 100× narrower than the broad ¹P₁ line at 399 nm)
- **Saturation intensity**: I_sat = 0.14 mW/cm²
- **Doppler cooling limit**: T_Doppler = ħΓ/(2k_B) ≈ 4.4 µK (vs. 700 µK for the ¹P₁ transition)

The narrow linewidth places the transition near the regime where the Doppler cooling temperature approaches the recoil temperature, making it unusually efficient for cooling in tightly confining potentials like optical tweezers.

## Cooling in optical tweezers

The first demonstration of Yb in optical tweezers used this line for Doppler cooling and imaging (source: narrow-line-cooling JT 2019.pdf, Princeton, 2019). Operating near saturation intensity on the ³P₁ mJ = 0 component (which has the smallest differential light shift at 532 nm magic wavelength), they achieved:
- **Atom temperature**: 6.4(5) µK, close to the 4.4 µK Doppler limit
- **Trap loss per image**: P_b→d = 4.5(3) × 10⁻³ (bright → dark, i.e., atom leaves trap)
- **False positive rate**: P_d→b < 10⁻⁴

At 532 nm, the differential light shift of the ³P₁ mJ = 0 state is only 1.6% of the ¹S₀ trap depth (near-magic condition; see [[magic-wavelength]]), so the atom experiences essentially the same confining potential in both the ground and excited states.

## Imaging

The 556 nm cooling transition doubles as an imaging transition. Each absorbed and re-emitted photon provides position information. Experimental parameters:
- Typical exposure: 20–30 ms
- Collected photons per atom: ~20–30 (limited by collection efficiency)
- Combined fidelity/survival at Princeton (486 nm magic wavelength trap): **98.8(3)%** (source: nuclear spin qubit JT 2022.pdf)
- Imaging at JILA omg platform: ~20 photons in 3.5 ms with 99.8% site fidelity, 0.19% loss per image (source: mcm omg AK 2023.pdf)

The rapid imaging (3.5 ms vs. 25 ms) in the JILA omg platform is enabled by the joint magic condition at 759 nm, which eliminates differential light shifts that would broaden the transition and reduce signal.

## Light-assisted collisions for single-atom loading

A key application of the narrow-line transition in loading tweezer arrays: illuminating the trap with 556 nm light causes two-atom collisions to rapidly expel one atom, leaving exactly zero or one atom. This **light-assisted collision (LAC)** process is used by the JILA group to achieve near-deterministic loading:
- Single-tweezer loading efficiency: **96.0(1.4)%** (source: yb nuclear spin qubit AK 2022.pdf)
- Array loading efficiency: 92.73(8)%
- By using the ³P₁ intercombination line (rather than ¹P₁), the collisions are gentler and better controlled

This was the first demonstration of near-deterministic loading for alkaline-earth atoms in tweezers (source: yb nuclear spin qubit AK 2022.pdf).

## False positives from metastable state

A subtle but important effect: atoms that quantum-jump from ¹S₀ to the metastable ³P₀ state via off-resonant scattering will appear dark in subsequent imaging, causing false-negative events. Conversely, atoms shelved in ³P₀ for quantum computing purposes must not produce false photons during ancilla imaging — they don't, because ³P₀ is transparent to 556 nm light. This is a feature, not a bug, of the [[omg-architecture]].

The false-positive rate P_d→b < 10⁻⁴ in the original Princeton paper is dominated by atoms decaying back from ³P₀ during the image, visible as quantum jumps (source: narrow-line-cooling JT 2019.pdf).

## Sideband cooling

After Doppler cooling to ~6 µK, Raman sideband cooling on the ¹S₀ nuclear spin transition (driven through ³P₁) can cool atoms to the motional ground state. JILA demonstrated n̄_r = 0.14, n̄_z = 0.13 (source: yb nuclear spin qubit AK 2022.pdf), confirming 3D near-ground-state cooling.

## Related pages

- [[ytterbium-171]]
- [[magic-wavelength]]
- [[omg-architecture]]
- [[midcircuit-measurement]]
- [[nuclear-spin-qubit]]
- [[narrow-line-cooling-jt-2019]]
