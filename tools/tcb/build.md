---
description: How the TCB is built - the reference design, the shared hot stack, and five force-actuator options.
---

# Build

This page is about **what to build**. Every part is linked by its ID to its row on [Procurement](procurement.md), which tracks vendors, prices and who is buying what. Each force option (tier) is a separate machine; all of them share the same hot stack and controller.

## Reference design

We start from Pranav Ambhore's 2019 bonder at UCLA CHIPS ([MS thesis 2020](https://s3.us-west-1.amazonaws.com/chips.user.media/page_file/Pranav%20Thesis.pdf), §4). Dimensions below are measured from his CAD.

<figure><img src="../../.gitbook/assets/tcb_pranav2020_fig19_bonder_cad.png" alt="Pranav's bonder CAD"><figcaption><p>Pranav Ambhore's 2019 custom bonder (thesis Fig. 19).</p></figcaption></figure>

1. Two stainless-steel chucks, Ø38.1 mm (top 63.5 mm tall, bottom 50.8 mm), each with one Ø12.7 mm × 38 mm cartridge-heater bore and a thermocouple slot near the sample face. Both chucks heated from one controller.
2. Force from a pneumatic tie-rod cylinder (max 4.5 kN), set by hand with a regulator; an Arduino timed the press stroke.
3. Load cell at the bottom, protected by a Ø38.1 × 25.4 mm ceramic block (material unknown) and a water-cooled sleeve.
4. Stainless vacuum chamber, Ø6″ × 9.5″, O-ring sealed, ~10⁻³ Torr expected. Cooling and chamber were unfinished when the thesis ended.

What we change and why:

1. **Programmable force with a load-cell loop** instead of a hand-set regulator: the reason for building our own tool.
2. **A thermal break on the top side too.** Pranav's top chuck connects straight to the cylinder rod, leaking 11–31 W at 500 °C into the cylinder seals.
3. **Guide sleeve must not touch the chucks.** His slotted sleeve touches both and sits on the water-cooled part (up to ~25 W lost).
4. **More heater power.** His 38 mm bores fit only a ½″ × 1.5″ heater (≈ 200 W, ≈ 25 °C/min near 500 °C). We want 400 W per chuck: two ½″ × 1.5″ bores per chuck, or one 2.5″ bore in an ≈ 80 mm chuck.
5. **Higher force range** where blanket films need it (tiers T3–T5).

## Force budget: which tier

The force needed is $$F\,[\text{N}] = P\,[\text{MPa}] \times \phi \times 100\ \text{mm}^2$$, where $$\phi$$ is the Cu area fraction of the 1 cm² die.

| Case | $$\phi$$ | 50 MPa | 150 MPa | 350 MPa | Tier |
| --- | --- | --- | --- | --- | --- |
| Sparse pads (or a 1 mm² test die) | 0.01 | 50 N | 150 N | 350 N | T1 or T2 (soft spring) |
| Dense pads | 0.2 | 1 kN | 3 kN | 7 kN | T2, T2b or T3 |
| Blanket Cu, full 1 cm² | 1.0 | 5 kN | 15 kN | **35 kN** | T3, T4 or T5 |

1. Recommendation: **sparse pads → T2 with a soft spring** (20–500 N, sub-newton steps, about a tenth of T1's price). T1 only if you need force response faster than ~10 ms or below ~5 N.
2. **Blanket → T4**, the cheapest way to 35 kN. T3 if oil near the cleanroom is unacceptable and ~30 kN is enough.
3. Decision pending: blanket vs pads.

## Hot stack

<figure><img src="../../.gitbook/assets/tcb_own_tier_common_hotstack.png" alt="Common hot stack"><figcaption><p>The hot stack shared by every tier (schematic, not to scale).</p></figcaption></figure>

Heat stays in a small, thermally isolated stack inside the chamber, so the press frame stays cold. The load cell measures force at the die, after the bellows and seals, so their friction drops out of the control loop.

1. **Heaters:** Incoloy cartridge heaters, 400 W per chuck, both chucks heated at one set-point (≈ 800 W total, 230 V, 3.5 A). Keep watt density ≤ ~100 W/in² in vacuum; swaged ceramic-insulated leads; ream bores to H7. Options: [P01](procurement.md#heating-and-temperature), [P02](procurement.md#heating-and-temperature), [P03](procurement.md#heating-and-temperature), [P04](procurement.md#heating-and-temperature).
2. **Temperature sensing:** type-K mineral-insulated thermocouples [P05](procurement.md#heating-and-temperature), one MAX31856 per thermocouple [P06](procurement.md#heating-and-temperature) (or [P07](procurement.md#heating-and-temperature)), switched by an SSR [P08](procurement.md#heating-and-temperature).
3. **Why heat both chucks:** heating only one side leaves the bond 18–104 °C below the set-point, and the error changes with force. Two loops at the same set-point keep it near 0 K.
4. **Thermal breaks** (top and bottom), sized by stress, not by chuck diameter: Macor [P09](procurement.md#thermal-break-anvils-and-seat) or [P10](procurement.md#thermal-break-anvils-and-seat); alumina [P11](procurement.md#thermal-break-anvils-and-seat), [P12](procurement.md#thermal-break-anvils-and-seat). At 500 °C in vacuum a Macor break loses 60–110 W per chuck; alumina 350–450 W.
5. **Water-cooled plates** [P13](procurement.md#thermal-break-anvils-and-seat), 0.1–0.9 L/min, keep the load cell below ~40 °C.
6. **Anvils** touching the die (350 MPa): tungsten carbide [P14](procurement.md#thermal-break-anvils-and-seat) or hardened tool steel [P15](procurement.md#thermal-break-anvils-and-seat), lapped flat to ≤ 1 µm.
7. **Self-levelling spherical seat** for the upper anvil: [P16](procurement.md#thermal-break-anvils-and-seat), [P17](procurement.md#thermal-break-anvils-and-seat), [P18](procurement.md#thermal-break-anvils-and-seat). Lock it with set screws before ramping force when bonding pads.
8. **Gap sensor (LVDT):** [P19](procurement.md#sensors) or [P20](procurement.md#sensors).
9. **Vacuum:** chamber and gas system [P33](procurement.md#vacuum); force rod through a bellows that only seals, never carries load: [P34](procurement.md#vacuum), [P35](procurement.md#vacuum) or [P36](procurement.md#vacuum). Ceramic-sleeved power and thermocouple feedthroughs [P37](procurement.md#vacuum) (230 V AC can arc at 0.1–10 Torr). If the load cell must sit in high vacuum: [P21](procurement.md#sensors).
10. **Controller:** Teensy 4.1 [P38](procurement.md#controller-and-electronics) running the 1 kHz force loop, temperature loops and recipe playback; ADS1256 24-bit ADC [P39](procurement.md#controller-and-electronics) for the load cell.

Hot-stack cost: ≈ ₹0.6–2.2 L, plus quotes.

## T1 voice coil

<figure><img src="../../.gitbook/assets/tcb_own_tier1_voicecoil.png" alt="T1 voice-coil press"><figcaption><p>T1: voice-coil micro-press, 1 to ~300 N.</p></figcaption></figure>

Force equals a constant times coil current, with no gearing or friction: the cleanest force actuator. Machine ≈ ₹1.9–2.6 L excluding the hot stack.

1. Voice-coil actuator (continuous rating must exceed the hold force): [P43](procurement.md#actuators-and-drives), [P44](procurement.md#actuators-and-drives), [P45](procurement.md#actuators-and-drives).
2. Crossed-roller slide: [P74](procurement.md#frames-guides-and-presses), [P75](procurement.md#frames-guides-and-presses).
3. Load cell 5–50 kg: [P22](procurement.md#sensors), [P30](procurement.md#sensors), [P28](procurement.md#sensors).
4. Current driver: [P40](procurement.md#controller-and-electronics) with [P41](procurement.md#controller-and-electronics); power supply [P42](procurement.md#controller-and-electronics).
5. Frame: four-pillar die set [P70](procurement.md#frames-guides-and-presses) or [P71](procurement.md#frames-guides-and-presses).

Tradeoff: frictionless, > 100 Hz force bandwidth, < 0.1 N resolution; but the coil heats during long holds and the imported actuator is most of the cost.

## T2 stepper and spring

<figure><img src="../../.gitbook/assets/tcb_own_tier2_stepper_screw.png" alt="T2 stepper, ballscrew and disc springs"><figcaption><p>T2: closed-loop stepper + ballscrew + disc-spring stack, 20 N to 5 kN.</p></figcaption></figure>

The screw compresses a disc-spring stack, which turns position steps into fine force steps (a series elastic actuator). Without the spring, one 1.56 µm microstep on the stiff stack would be a 100–300 N jump. Machine ≈ ₹34–78k excluding the hot stack.

1. Closed-loop NEMA23 stepper: [P46](procurement.md#actuators-and-drives) or [P47](procurement.md#actuators-and-drives); 2:1 belt [P51](procurement.md#actuators-and-drives).
2. Ballscrew SFU1605 with BK/BF supports: [P48](procurement.md#actuators-and-drives) or [P49](procurement.md#actuators-and-drives).
3. Disc springs (stiff stack 5 N/µm for 5 kN, soft 0.5 N/µm for ≤ 500 N): [P50](procurement.md#actuators-and-drives).
4. Load cell: [P23](procurement.md#sensors), [P24](procurement.md#sensors), [P25](procurement.md#sensors), [P29](procurement.md#sensors), [P28](procurement.md#sensors); or 5–50 kg for sparse pads [P22](procurement.md#sensors).
5. Frame: die set [P70](procurement.md#frames-guides-and-presses) or [P71](procurement.md#frames-guides-and-presses); optional rail [P76](procurement.md#frames-guides-and-presses) or [P77](procurement.md#frames-guides-and-presses).

Tradeoff: cheapest and all Indian parts; swap the spring stack and load cell to change range. The 5 mm-lead screw back-drives, so keep the motor energised.

## T2b pneumatic

<figure><img src="../../.gitbook/assets/tcb_own_tier2b_pneumatic.png" alt="T2b electro-pneumatic press"><figcaption><p>T2b: electro-pneumatic press, 50 N to ~4.7 kN on lab air.</p></figcaption></figure>

A proportional regulator sets air pressure from a 0–10 V command; the Teensy trims it from the load cell. Closest to Pranav's design. Machine ≈ ₹63k plus the cylinder.

1. Electro-pneumatic regulator: [P53](procurement.md#actuators-and-drives) (preferred) or [P52](procurement.md#actuators-and-drives).
2. Cylinder Ø100 mm (4.7 kN at 6 bar), low-friction preferred: [P54](procurement.md#actuators-and-drives). Pranav's cylinder for comparison: [P55](procurement.md#actuators-and-drives).
3. Air preparation: [P56](procurement.md#actuators-and-drives).
4. Load cell: [P23](procurement.md#sensors), [P24](procurement.md#sensors), [P25](procurement.md#sensors), [P29](procurement.md#sensors), [P28](procurement.md#sensors).
5. Frame: [P70](procurement.md#frames-guides-and-presses) or [P71](procurement.md#frames-guides-and-presses).

Tradeoff: naturally smooth and fast (~0.1 s), but force is capped by the air supply and normal cylinder seals add 1–3% stick-slip.

## T3 servo and ballscrew

<figure><img src="../../.gitbook/assets/tcb_own_tier3_servo_screw.png" alt="T3 servo, planetary gearbox and ballscrew"><figcaption><p>T3: AC servo + 20:1 planetary + Ø32 ballscrew, 0.5 to ~30–40 kN.</p></figcaption></figure>

T2 scaled up; the servo drive runs in torque mode with the Teensy closing the force loop. The ballscrew's static rating is the real limit: plan ≈ 30 kN with SFU3205, SFU4005 for 40 kN. Machine ≈ ₹1.2–1.5 L realistic.

1. 750 W servo with holding brake and analog torque input: [P57](procurement.md#actuators-and-drives) or [P58](procurement.md#actuators-and-drives) ([P59](procurement.md#actuators-and-drives) rejected).
2. Planetary gearbox 20:1, ≥ 36 N·m: [P60](procurement.md#actuators-and-drives) or [P61](procurement.md#actuators-and-drives).
3. Ballscrew SFU3205/4005: [P62](procurement.md#actuators-and-drives), MISUMI quote [P48](procurement.md#actuators-and-drives) ([P63](procurement.md#actuators-and-drives) rejected); supports [P64](procurement.md#actuators-and-drives).
4. Frame: [P72](procurement.md#frames-guides-and-presses) or [P73](procurement.md#frames-guides-and-presses).
5. Load cell 5 t: [P26](procurement.md#sensors), [P27](procurement.md#sensors), [P31](procurement.md#sensors). Optional spring stack [P50](procurement.md#actuators-and-drives).

Tradeoff: all-electric (no oil near the cleanroom), repeatable, same code as T2; reaching 35 kN needs a bigger screw and careful bearing design.

## T4 hydraulic

<figure><img src="../../.gitbook/assets/tcb_own_tier4_minicarver.png" alt="T4 servo-driven hydraulic press"><figcaption><p>T4: "mini-Carver", a motor-driven screw pump feeding a hydraulic ram, 1 to ~50 kN.</p></figcaption></figure>

A motor turns a screw-type pressure generator (master), which drives a 10 t ram (slave). 35 kN needs only 250 bar. Machine ≈ ₹1.1–1.3 L plus hoses.

1. Frame: [P73](procurement.md#frames-guides-and-presses).
2. Ram: [P65](procurement.md#hydraulics), [P66](procurement.md#hydraulics) or [P67](procurement.md#hydraulics).
3. Master pump: [P68](procurement.md#hydraulics), driven by a stepper [P46](procurement.md#actuators-and-drives) / [P47](procurement.md#actuators-and-drives) and gearbox [P61](procurement.md#actuators-and-drives) / [P60](procurement.md#actuators-and-drives). Close the gap with the hand pump first; the master only trims pressure.
4. Pressure transmitter [P32](procurement.md#sensors); load cell 5 t [P26](procurement.md#sensors), [P27](procurement.md#sensors) or [P31](procurement.md#sensors).
5. Hoses, valves, oil: [P69](procurement.md#hydraulics).

Tradeoff: cheapest path to 35 kN, all Indian parts; but ram seal friction (1–5% hysteresis), trapped air, and oil. Not for forces below ~1 kN.

## T5 lab press

<figure><img src="../../.gitbook/assets/tcb_own_tier5_repurposed.png" alt="T5 repurposed lab press"><figcaption><p>T5: a repurposed heated lab press with T4's motor-driven master pump, 2 to ~100 kN.</p></figcaption></figure>

Keep the press frame and ram, replace the hand pump with T4's master, put the vacuum chamber and hot stack between the (unheated) platens. A stock Carver only reaches 343 °C, in air, with gauge-based force and a 4.4 kN minimum on auto models. Machine ≈ ₹1.75–2.9 L plus freight.

1. Press: [P78](procurement.md#frames-guides-and-presses), [P79](procurement.md#frames-guides-and-presses), [P80](procurement.md#frames-guides-and-presses), [P81](procurement.md#frames-guides-and-presses), [P82](procurement.md#frames-guides-and-presses).
2. Master pump, motor, gearbox, transducer: as T4 ([P68](procurement.md#hydraulics), [P46](procurement.md#actuators-and-drives), [P61](procurement.md#actuators-and-drives), [P32](procurement.md#sensors)), plus [P66](procurement.md#hydraulics) for priming and [P69](procurement.md#hydraulics).
3. Load cell 5 t: [P26](procurement.md#sensors) or [P31](procurement.md#sensors).

Tradeoff: rigid, certified frame, but in practice T4 with a nicer, more expensive frame.

## Cost roll-up

Machine + hot stack (₹0.6–2.2 L), excluding the vacuum chamber. L = lakh = ₹1,00,000.

| Tier | Machine | Total |
| --- | --- | --- |
| T1 voice coil | ₹1.9–2.6 L | ₹2.5–4.8 L |
| T2 stepper + spring | ₹0.34–0.78 L | ₹0.9–3.0 L |
| T2b pneumatic | ₹0.63 L + cylinder | ₹1.2–2.9 L |
| T3 servo + screw | ₹0.9–2.6 L | ₹1.5–4.8 L |
| T4 hydraulic | ₹1.1–1.3 L | ₹1.7–3.5 L |
| T5 lab press | ₹1.75–2.9 L + freight | ₹2.3–5.1 L |

## Open items before buying

1. Blanket vs pads (sets the tier).
2. 500 °C vs 400 °C, and the ramp rate (sets heater power).
3. Material of Pranav's ceramic block (Macor vs alumina is a 10× difference in heat loss).
4. Load cell inside or outside the vacuum.
5. T3: real load ratings of the chosen ballscrew. T4/T5: piston size and stroke volume of the Serrax pump.
6. IITB purchase section: confirm the customs duty rate for research imports before ordering from abroad.
