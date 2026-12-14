---
description: >-
  A thermocompression bonder (TCB) apparatus to study the TCB process in detail
  under a wide range of temperature, pressure and atmosphere.
---

# TCB

## Status (2026-12-14)

**Phase: design.** Nothing has been bought yet.

1. Done:
   1. Literature review of TCB physics, bond metrics and commercial machines.
   2. Five force-actuator options (tiers T1–T5) designed and priced: see [Build](build.md).
   3. Heater thermal budget: about 400 W per chuck, both chucks heated, about 800 W total.
   4. Pranav Ambhore's 2019 UCLA bonder (our reference design) measured from his CAD.
2. Decisions needed before buying:
   1. Blanket Cu films or patterned pads? This sets the force, and therefore the tier.
   2. Maximum temperature: 500 °C (latest meeting) or 400 °C (older notes).
   3. Ramp rate: 60 °C/min needs 400 W per chuck; 10 °C/min needs about 150 W.
   4. Material of Pranav's ceramic thermal break (ask Pranav).
3. Next: CAD of the full assembly, and quotes for heaters and load cells. Every buyable item is tracked on [Procurement](procurement.md).

## Intro

Thermocompression Bonding is a process used in semiconductor packaging which applies localized heat and pressure to bond two chips together.

Suppose we have two silicon dies with copper pads. The traditional way to bond them is put solder balls on the pads, then flipchip, then reflow in an oven (generalized heating, no pressure). This has issues as we move towards finer pitches:

<figure><img src="../../.gitbook/assets/tcb_eitan2015_fig3_mass_reflow_process.png" alt="C2 mass reflow process flow"><figcaption><p>The process TCB replaced: Cu pillar + solder cap (C2) mass reflow. Flux dip, place, then the whole substrate goes through a reflow oven. From Eitan &#x26; Hung, ECTC 2015, Fig. 3.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/tcb_iyer2022_fig1-5_solder_bridging.png" alt="Solder bridging after mass reflow"><figcaption><p>(a) A 50 µm Cu pillar with solder cap. (b) After mass reflow with compression, the solder extrudes. (c) Two adjacent pillars shorted. This is why solder joints stop scaling at about 50 µm pitch. From Iyer &#x26; Vaisband 2022, Fig. 1.5.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/tcb_eitan2015_fig5_reflow_defects.png" alt="Mass reflow failure modes"><figcaption><p>Mass-reflow failure modes that TCB is designed to suppress: die and substrate warpage, temperature non-uniformity, chip-gap variation, solder bridging, non-contact opens and die tilt. From Eitan &#x26; Hung, ECTC 2015, Fig. 5.</p></figcaption></figure>

Commercial TCB tools have the following issues:

1. They work at a temperature which makes it hard to scale to finer pitch interconnects: during flipchip, the refraction in the air currents makes alignment worse
2. They run fixed recipes. A tool such as the K\&S APTURA cannot run an arbitrary, user-programmed force and temperature profile, which is what we need to study the process.

Prof. Subramaniam Iyer's group at UCLA CHIPS researches TCB extensively. They proposed we build a TCB apparatus

## Specification

1. Die: 1 cm² (10 × 10 mm). Both blanket Cu films and patterned pads will be studied.
2. Temperature: room temperature to 500 °C, controlled to ±1 °C, with one heating and sensing zone.
3. Pressure: up to 350 MPa on the Cu. The force needed is $$F = P \times \phi \times 100\ \text{mm}^2$$, where $$\phi$$ is the Cu area fraction: 35 kN for a blanket film, a few hundred newtons for sparse pads.
4. Force and temperature follow user-programmed profiles, with closed-loop force control from a load cell.
5. Vacuum chamber, backfilled with Ar, N₂, Ar–H₂ or formic-acid vapour.
6. Stainless-steel chucks. The load cell is thermally isolated and water-cooled.

## Theory

Two clean pieces of the same metal want to merge, because one internal boundary costs less energy than two free surfaces. Three things stop them: surface roughness, oxide and organic films, and atoms that diffuse too slowly at a temperature the chip can survive. Solid-state Cu–Cu TCB overcomes these in stages:

<figure><img src="../../.gitbook/assets/tcb_own_bonding_mechanism_stages.png" alt="Stages of solid-state thermocompression bonding"><figcaption><p>Stages of solid-state (thermo)compression bonding. 0: rough surfaces covered in oxide and organics approach under force F and temperature T. 1: asperity tips deform plastically, crack the oxide and expose fresh metal; the real contact area is only a few percent. 2: surface and grain-boundary diffusion and creep shrink the interface voids. 3: grain boundaries migrate across the original interface, which disappears. Own drawing, after Derby &#x26; Wallach (1982) and Wikipedia's "Diffusion bonding".</p></figcaption></figure>

## Subpages

1. [Build](build.md): the reference design, the hot stack, and the five force-actuator options, each part linked to its row in Procurement.
2. [Procurement](procurement.md): every candidate part with vendor, price, specs, assignee and status.

## References

1. [Pranav Ambhore, UCLA CHIPS - MS Thesis 2020](https://s3.us-west-1.amazonaws.com/chips.user.media/page_file/Pranav%20Thesis.pdf)
2. A. Eitan and K.-Y. Hung, "Thermo-compression bonding for fine-pitch copper-pillar flip-chip interconnect: tool features as enablers of unique technology," Proc. IEEE 65th ECTC, 2015, pp. 460–464. [doi:10.1109/ECTC.2015.7159631](https://doi.org/10.1109/ECTC.2015.7159631)
3. S. S. Iyer and B. Vaisband, "Heterogeneous Integration at Scale," in *Advances in Semiconductor Technologies*, Wiley, 2022. [doi:10.1002/9781119869610.ch1](https://doi.org/10.1002/9781119869610.ch1)
4. B. Derby and E. R. Wallach, "Theoretical model for diffusion bonding," *Metal Science* 16, 1982. [doi:10.1179/030634582790427028](https://doi.org/10.1179/030634582790427028)
5. Detailed design notes, calculations and sources: [hackerfabiitb/tcb](https://github.com/hackerfabiitb/tcb) (private repository; ask for access).
