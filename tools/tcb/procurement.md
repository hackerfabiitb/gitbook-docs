---
description: Every candidate part for the TCB, with vendor, price, specs, assignee and status.
---

# Procurement

This page is only about **buying**. Which parts make up each machine option is on [Build](build.md); each part there links back to its ID here.

1. **Status values:** Option (a candidate, not chosen) · Lead (link not yet checked) · Quote needed · To make (in-house) · To specify · Reference (Pranav's part, for comparison) · Rejected · then Shortlisted → Ordered → Received.
2. **Assignee:** put your name on a row before you chase a quote or order it.
3. **Prices** were found in Nov–Dec 2026 and are not quotes. IndiaMART and TradeIndia prices usually exclude 18% GST and are "starting from" prices (±50%). Imports: landed ≈ ×1.24 if IITB imports it, ×1.28 as a normal commercial import, ×1.40 or more by Shipito for US sellers that don't ship to India; shipping not included. ₹88/US$, ₹117/£, ₹102/€.
4. "Used in" links to the build option that needs the part. Hot stack = parts every option needs.

Source of truth: `docs/procurement.csv` in the private [hackerfabiitb/tcb](https://github.com/hackerfabiitb/tcb) repository; this page is generated from it by `docs/gen_gitbook.py`. Edit the CSV, not this page.

## Heating and temperature

| ID | Item | Used in | Vendor | Price | Specs / notes | Assignee | Status |
| -- | ---- | ------- | ------ | ----- | ------------- | -------- | ------ |
| P01 | Cartridge heater, generic | [Hot stack](build.md#hot-stack) | [IndiaMART (various sellers)](https://m.indiamart.com/impcat/cartridge-heaters.html) | ₹380–650 each, ex-GST, 'starting from' | Ask seller to confirm Incoloy sheath and max temperature. Need ½″ (12.7 mm) Ø; Pranav's 38 mm bores take ½″ × 1.5″ ≈ 200 W. Generic heaters often fail early above 350 °C: buy spares. | — | Option |
| P02 | Cartridge heater, Incoloy, 760 °C, 300 W | [Hot stack](build.md#hot-stack) | [element14 India](https://in.element14.com/c/automation-process-control/process-controllers-programmers-indicators/industrial-heaters/cartridge-heaters) | ₹16,409 each | Branded; ships within India. Check length fits the bore and watt density ≤ ~100 W/in² in vacuum. | — | Option |
| P03 | Cartridge heater (lead) | [Hot stack](build.md#hot-stack) | [Mr Heater](https://www.mrheater.in/products/cartridge-heater) | not checked | Lead from TODO list. Need quote for ½″ × 1.5″ 200 W (or ½″ × 2.5″ 400 W), 230 V, Incoloy, swaged ceramic-insulated leads. | — | Lead |
| P04 | Cartridge heater (lead) | [Hot stack](build.md#hot-stack) | [Mahendra Thermo](https://www.mahendrathermo.co.in/cartridge-heaters.htm) | not checked | Lead from TODO list; same spec as above. | — | Lead |
| P05 | Thermocouple, type K, mineral-insulated, Ø1–1.5 mm | [Hot stack](build.md#hot-stack) | Mumbai instrumentation shop | quote | One near the die face and one per heated chuck (Pranav: Ø2 mm slots near the sample face). | — | Quote needed |
| P06 | MAX31856 thermocouple amplifier board | [Hot stack](build.md#hot-stack) | [Robocraze](https://robocraze.com/products/smartelex-max31856-temperature-pcb-breakout-board-with-spi-interface) | ₹390 | SPI, cold-junction compensation. One per thermocouple. | — | Option |
| P07 | MAX31856 board, Adafruit original | [Hot stack](build.md#hot-stack) | [Adafruit](https://www.adafruit.com/products/3263) | US$17.50 (import) | Same chip as above; no need to import. | — | Option |
| P08 | Solid-state relay, zero-cross, 25 A, with heatsink | [Hot stack](build.md#hot-stack) | Lamington Road electronics shops | quote | Fotek-style. Time-proportional PWM for PID. | — | Quote needed |

## Thermal break, anvils and seat

| ID | Item | Used in | Vendor | Price | Specs / notes | Assignee | Status |
| -- | ---- | ------- | ------ | ----- | ------------- | -------- | ------ |
| P09 | Macor sheet 100 × 100 × 10 mm | [Hot stack](build.md#hot-stack) | [RS Components UK (1583196)](https://uk.rs-online.com/web/p/ceramic-sheets/1583196) | £240.36 ≈ ₹28,100; ≈ ₹34,900 landed (×1.24) | Machinable glass-ceramic, k ≈ 1.5 W/m·K, compressive ≈ 345 MPa, 800 °C max. One sheet makes both breaks. Never under the die. | — | Option |
| P10 | Macor sheet 100 × 100 × 3 mm | [Hot stack](build.md#hot-stack) | [RS Components UK (1583168)](https://st1-uk.rs-online.com/web/p/ceramic-sheets/1583168) | £96.10 ≈ ₹11,200; ≈ ₹13,900 landed | As above, thinner. | — | Option |
| P11 | Alumina plate (thermal break) | [Hot stack](build.md#hot-stack) | Indian technical-ceramics suppliers | quote | Stronger than Macor but k ≈ 15–25 W/m·K (≈10× more heat loss); diamond-ground only. | — | Quote needed |
| P12 | Alumina disc (lead) | [Hot stack](build.md#hot-stack) | [Antslab](https://www.antslab.in/product/alumina-disc-lid-for-alumina-crucible/) | not checked | Lead from TODO list; check diameter and thickness against Ø38 × 25 mm. | — | Lead |
| P13 | Water-cooled plates (Al or Cu, drilled channel) | [Hot stack](build.md#hot-stack) | In-house (HackerFab / IITB central workshop) | stock + fittings | Keep load cell and frame below ~60 °C. Water 0.1–0.9 L/min is enough. | — | To make |
| P14 | Tungsten-carbide anvil blank | [Hot stack](build.md#hot-stack) | [TradeIndia](https://www.tradeindia.com/products/tungsten-carbide-c12017564.html) | ≈ ₹19,500/kg (material only) | ≈ 15 × 15 mm face, lapped flat ≤ 1 µm over 10 mm. A 20 × 20 × 10 mm piece is ≈ 62 g; grinding and lapping cost: quote. | — | Option |
| P15 | Tool-steel anvil, D2/H13, 58–62 HRC | [Hot stack](build.md#hot-stack) | Tool-room shop | quote | Alternative to WC; lapped flat. | — | Quote needed |
| P16 | Spherical washer pair DIN 6319 form C + D | [Hot stack](build.md#hot-stack) | [norelem](https://norelem.de/en/Product-overview/Flexible-standard-component-system/07000/Nuts-screws-washers-securing-elements/Spherical-washers-DIN-6319-edition-10-01/p/agid.4144) | from €0.33 (import); Indian distributor: quote | Self-levelling seat for the upper anvil. Size so the static rating ≫ max force. Lock with 3 set screws for pad bonding. | — | Option |
| P17 | Spherical washer pair, conical seat, M22, 146 kN static | [Hot stack](build.md#hot-stack) | [Halder](https://halderusa.com/PM/Standard-Parts/Clamping-Elements/Spherical-Plain-Washers/Spherical-Washers-Conical-Seats-DIN-6319/23050.0122) | price on request | Rated for the 35 kN blanket case. | — | Quote needed |
| P18 | Spherical washer pair DIN 6319 | [Hot stack](build.md#hot-stack) | Indian fastener shops | quote | Local stock. | — | Quote needed |

## Sensors

| ID | Item | Used in | Vendor | Price | Specs / notes | Assignee | Status |
| -- | ---- | ------- | ------ | ----- | ------------- | -------- | ------ |
| P19 | LVDT displacement sensor, ±1–2.5 mm, DC in/out | [Hot stack](build.md#hot-stack) | [IndiaMART (various sellers)](https://m.indiamart.com/impcat/lvdt-transducers.html) | ₹3,000–8,000, ex-GST | Measures platen gap (creep, thermal growth). | — | Option |
| P20 | LVDT Omega LD621A-10 | [Hot stack](build.md#hot-stack) | [Omega India](https://in.omega.com/pptst/LD600A.html) | US$730.53 ≈ ₹64,300; ≈ ₹79,700 landed | Branded, sub-µm resolution. | — | Option |
| P21 | Vacuum-compatible (hermetic) load cell | [Hot stack](build.md#hot-stack) | — | quote | Only if the load cell must sit in high vacuum. Otherwise keep a normal cell behind the water-cooled plate (rough vacuum) or outside the chamber. | — | Quote needed |
| P22 | Load cell, S-type, 5–50 kg | [T1](build.md#t1-voice-coil), [T2](build.md#t2-stepper-and-spring) | [IndiaMART (various sellers)](https://m.indiamart.com/impcat/s-load-cell.html) | ₹1,500–5,000; precision 100 N 0.2% class ≈ ₹45,000 | Sparse-pad range. Avoid piezo force sensors (drift during long holds). | — | Option |
| P23 | Load cell, S-type, 500 kg (≈ 4.9 kN) | [T2](build.md#t2-stepper-and-spring), [T2b](build.md#t2b-pneumatic) | [Probots](https://probots.co.in/industrial-grade-load-cell-s-type-500-kg-weight-sensor-s-bar.html) | ₹4,899 | — | — | Option |
| P24 | Load cell, Sensortronics 60001 S-beam | [T2](build.md#t2-stepper-and-spring), [T2b](build.md#t2b-pneumatic) | [KP Automation (IndiaMART)](https://m.indiamart.com/kpautomationandcontrol/s-beam-load-cell.html) | ₹4,550 | Capacity not stated: ask. | — | Option |
| P25 | Load cell, compression canister | [T2](build.md#t2-stepper-and-spring), [T2b](build.md#t2b-pneumatic) | [TradeIndia](https://www.tradeindia.com/products/compression-column-type-canister-load-cell-c119936.html) | ₹18,290 | — | — | Option |
| P26 | Load cell, M460, 5 t compression | [T3](build.md#t3-servo-and-ballscrew), [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | [IndiaMART](https://m.indiamart.com/proddetail/m460-load-cell-ddr-2857741654630.html) | ₹28,500 | For the blanket (35 kN) tiers. | — | Option |
| P27 | Load cell, 5 t mini pancake | [T3](build.md#t3-servo-and-ballscrew), [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | [IndiaMART](https://m.indiamart.com/proddetail/mini-pancake-compression-load-cell-2852402230912.html) | ₹2,500 | Suspiciously cheap: ask for the calibration certificate. | — | Option |
| P28 | Load cell, Sensomatic SB-S (50 kgf / 750 kgf / 2.5 tf) | [T1](build.md#t1-voice-coil), [T2](build.md#t2-stepper-and-spring), [T2b](build.md#t2b-pneumatic) | [Sensomatic (dealer: Sensotronic)](https://sensomaticloadcell.net/wp-content/uploads/2025/08/Sensomatic-Catalog.pdf) | price on request | Shortlisted capacities from TODO list; specs in the linked catalogue. | — | Quote needed |
| P29 | Load cell, Sensomatic BT-MINI 1000 kgf | [T2](build.md#t2-stepper-and-spring), [T2b](build.md#t2b-pneumatic) | [Sensomatic (dealer: Sensotronic)](https://sensomaticloadcell.net/wp-content/uploads/2025/08/Sensomatic-Catalog.pdf) | price on request | Miniature compression cell. | — | Quote needed |
| P30 | Load cell, Sensomatic BT-Sub mini 50 kgf | [T1](build.md#t1-voice-coil) | [Sensomatic (dealer: Sensotronic)](https://sensomaticloadcell.net/wp-content/uploads/2025/08/Sensomatic-Catalog.pdf) | price on request | Sparse-pad range. | — | Quote needed |
| P31 | Load cell, Sensomatic DESB-S 4.5 tf | [T3](build.md#t3-servo-and-ballscrew), [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | [Sensomatic (dealer: Sensotronic)](https://sensomaticloadcell.net/wp-content/uploads/2025/08/Sensomatic-Catalog.pdf) | price on request | Blanket range. | — | Quote needed |
| P32 | Pressure transmitter WIKA S-20, 0–400 bar | [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | [Moglix](https://www.moglix.com/wika-s-20-pressure-transmitter-range-0-400-bar/mp/msn75dqp6wrg92) | ₹11,038 | Oil-pressure inner loop and redundant force reading. | — | Option |

## Vacuum

| ID | Item | Used in | Vendor | Price | Specs / notes | Assignee | Status |
| -- | ---- | ------- | ------ | ----- | ------------- | -------- | ------ |
| P33 | Vacuum chamber, pump, gauges, gas lines, formic-acid bubbler | [Hot stack](build.md#hot-stack) | — | not specified yet | Same for every tier. Pranav: SS cylinder Ø6″ OD × 9.5″, O-ring sealed, 2 windows, 6 ports, ~10⁻³ Torr. | — | To specify |
| P34 | KF-40 flexible bellows hose | [Hot stack](build.md#hot-stack) | [Ideal Vacuum (US)](https://www.idealvac.com/printRegproductb.asp?pid=3709) | US$282.32 ≈ ₹24,800; ≈ ₹34,800 via Shipito (×1.40) | Weld to own rod flange. Seal only, not structural. Atmosphere adds ≈ 127 N on a 40 mm bellows. | — | Option |
| P35 | Push-pull feedthrough Accu-Glass PHTL-K40-2 | [Hot stack](build.md#hot-stack) | [Accu-Glass](https://beta.swarm.accuglassproducts.com/motion-and-manipulation/push-pull-feedthroughs/phtl-k40-2) | US$994 ≈ ₹87,500; ≈ ₹1.08 L landed | Rated only ≈ 22 N axial: use as a seal, force goes through a separate guided rod. | — | Option |
| P36 | Wilson-type sliding O-ring seal | [Hot stack](build.md#hot-stack) | — | quote | Cheaper; friction irrelevant once the load cell is inside. | — | Quote needed |
| P37 | Power and thermocouple feedthroughs, ceramic sleeving | [Hot stack](build.md#hot-stack) | — | quote | Sleeve every live heater terminal (Paschen breakdown at 0.1–10 Torr with 230 V AC). | — | Quote needed |

## Controller and electronics

| ID | Item | Used in | Vendor | Price | Specs / notes | Assignee | Status |
| -- | ---- | ------- | ------ | ----- | ------------- | -------- | ------ |
| P38 | Teensy 4.1 microcontroller | [Hot stack](build.md#hot-stack) | [Robocraze](https://robocraze.com/products/teensy-4-1-development-board) | ₹2,759 | Runs the 1 kHz force loop, temperature loops and recipe playback. SparkFun US$31.50: buy in India. | — | Option |
| P39 | ADS1256 24-bit ADC module | [Hot stack](build.md#hot-stack) | [DNA Technology](https://www.dnatechindia.com/modules/ads-1256-24-bit-adc-module-buy-india.html) | ₹1,699.20 | Load-cell bridge, up to 30 kS/s (HX711 is too slow). | — | Option |
| P40 | Cytron MD20A H-bridge, 6–30 V, 20 A | [T1](build.md#t1-voice-coil) | [ThingBits](https://www.thingbits.in/products/cytron-md20a-6-30v-20a-dc-motor-driver) | ₹1,758.20 | PWM driver; build the current loop yourself (shunt + current-sense amp). | — | Option |
| P41 | Current-sense amplifier (INA240) or linear amplifier | [T1](build.md#t1-voice-coil) | — | quote | For the voice-coil current loop. | — | Quote needed |
| P42 | 24–48 V DC power supply | [T1](build.md#t1-voice-coil) | — | quote | Voice-coil supply. A 48 V supply could also run DC heaters (≈ 17 A for 800 W) to avoid the Paschen risk. | — | Quote needed |

## Actuators and drives

| ID | Item | Used in | Vendor | Price | Specs / notes | Assignee | Status |
| -- | ---- | ------- | ------ | ----- | ------------- | -------- | ------ |
| P43 | Voice-coil actuator BEI Kimco LA30-43-000A, 445 N peak | [T1](build.md#t1-voice-coil) | [Master Electronics](https://masterelectronics.com/en/productdetail/sensata-bei-kim/la3043000a-57300514.html) | US$1,571.74 ≈ ₹1.38 L; ≈ ₹1.72 L landed | Continuous rating not confirmed (expect ≈ ⅓ of peak): check datasheet. Stroke ≥ 5 mm. | — | Option |
| P44 | Voice-coil actuator Moticont LVCM-095-038-01, 102.7 N continuous | [T1](build.md#t1-voice-coil) | [Moticont (US)](https://www.moticont.com/lvcm-095-038-01.htm) | quote | Probably needs Shipito. | — | Quote needed |
| P45 | Voice-coil actuator H2W NCC08, 1,330 N continuous | [T1](build.md#t1-voice-coil) | [H2W Technologies](https://www.newequipment.com/home/product/55094832/26361-worlds-highest-force-voice-coil-actuator) | quote | Pushes T1 into kN range at high cost. | — | Quote needed |
| P46 | Closed-loop NEMA23 stepper kit, 3 N·m, with driver | [T2](build.md#t2-stepper-and-spring), [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | [StepperOnline](https://www.omc-stepperonline.com/ts-series-3-0-nm-424-92oz-in-1-axis-closed-loop-stepper-cnc-kit-nema-23-motor-driver-w-2m-cable-1-cl57t-s30a) | US$72.78 ≈ ₹8,200 (ships to India) | Encoder prevents silent step loss. | — | Option |
| P47 | Integrated closed-loop NEMA23 stepper | [T2](build.md#t2-stepper-and-spring), [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | [ThinkRobotics](https://thinkrobotics.com/products/integrated-closed-loop-stepper-motor-with-driver) | ₹7,599.99 | Check torque; may be below 3 N·m. | — | Option |
| P48 | Rolled ballscrew SFU1605 (Ø16, 5 mm lead), cut to length | [T2](build.md#t2-stepper-and-spring) | [MISUMI India](https://in.misumi-ec.com/pr/blog/linear-motion/ball-screws-rolled-vs-precision/) | from ₹8,544 | ≈ 7.7 kN dynamic / 13 kN static (typical; check). ≈ 200 mm long. Also quote Ø32/Ø40 for T3. | — | Option |
| P49 | SFU1605 kit: screw, BK/BF supports, nut housing, coupler (1500 mm) | [T2](build.md#t2-stepper-and-spring) | [Cart2India](https://cart2india.com/ball-screws/bevdicnc-ball-screw-kit-sfu16051500mm59055inch-ball-screws-bkbf-end-support-ball-nut-housing-shaft-coupler-for-cnc-machine-diydiameter-16mm-lead-5mm/00000000004389878810) | ₹17,800 | Shorter lengths cheaper. | — | Option |
| P50 | Belleville disc springs, DIN 2093 | [T2](build.md#t2-stepper-and-spring), [T3](build.md#t3-servo-and-ballscrew) | [IndiaMART (various sellers)](https://m.indiamart.com/impcat/disc-springs.html) | ₹51–100 each, ex-GST | 10–30 pieces. Size so load at 75% flat ≥ max force; stack in series for stiffness (5 N/µm stiff, 0.5 N/µm soft). | — | Option |
| P51 | 2:1 HTD/GT2 timing belt and pulleys | [T2](build.md#t2-stepper-and-spring) | — | quote | Doubles screw force to ≈ 6.8 kN (derate to 5 kN). | — | Quote needed |
| P52 | Electro-pneumatic regulator SMC ITV2050 | [T2b](build.md#t2b-pneumatic) | [Automation Distribution (US)](https://automationdistribution.com/itv2050-322l4) | US$379.50 ≈ ₹46,800 via Shipito; list US$787.80 at Motion | 0–10 V command to outlet pressure. List price: https://www.motion.com/products/sku/13717638 | — | Option |
| P53 | Electro-pneumatic regulator SMC ITV series | [T2b](build.md#t2b-pneumatic) | SMC Pneumatics India | quote | Probably the best route: no import duty. | — | Quote needed |
| P54 | Pneumatic cylinder Ø100 mm, short stroke (low-friction preferred) | [T2b](build.md#t2b-pneumatic) | Janatics or SMC India | quote | 4.7 kN at 6 bar. Rolling-diaphragm/air-spring avoids seal stick-slip. | — | Quote needed |
| P55 | Pneumatic tie-rod cylinder McMaster 4917K361 (Pranav's) | [T2b](build.md#t2b-pneumatic) | [McMaster-Carr (US)](https://www.mcmaster.com/4917K361) | not checked | Reference design only: 4.5 kN max in Pranav's thesis. US-only shipping (Shipito). | — | Reference |
| P56 | Filter-regulator and clean dry air supply | [T2b](build.md#t2b-pneumatic) | — | quote | — | — | Quote needed |
| P57 | AC servo drive Delta ASD-B2 (motor separate) | [T3](build.md#t3-servo-and-ballscrew) | [IndustryBuying](https://www.industrybuying.com/ac-servo-drive-delta-IND.SER.68486406) | 400 W ₹25,959; 1 kW ₹28,319 | Need 750 W, 2.39 N·m motor with holding brake; drive needs analog torque input. | — | Option |
| P58 | Delta B2 servo motor + driver set | [T3](build.md#t3-servo-and-ballscrew) | [Aaron Automation (TradeIndia)](https://aaronautomation.tradeindia.com/delta-servo-asd-b2-series-motor-and-driver-7744205.html) | ₹28,000 | Power rating not stated: ask. | — | Option |
| P59 | 750 W AC servo kit | [T3](build.md#t3-servo-and-ballscrew) | [eBay (US)](https://www.ebay.com/p/2178666935) | US$599.99 ≈ ₹73,900 via Shipito | Not worth it; Delta is sold in India. | — | Rejected |
| P60 | Planetary gearbox PRF80-L2-20 (20:1) | [T3](build.md#t3-servo-and-ballscrew), [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | [TradeIndia](https://www.tradeindia.com/products/planetary-gearbox-reducer-for-servo-motor-prf80-l2-20-90-19-pcd-high-torque-low-backlash-c10858050.html) | ₹11,300 | Need ≥ 36 N·m continuous output: confirm. Input flange must match motor. | — | Option |
| P61 | Planetary gearbox 20:1 | [T3](build.md#t3-servo-and-ballscrew), [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | [Om Automation (IndiaMART)](https://m.indiamart.com/omautomationprojects/servo-gearbox.html) | ₹6,500 | Confirm rated torque. | — | Option |
| P62 | Rolled ballscrew SFU3205 / SFU4005 | [T3](build.md#t3-servo-and-ballscrew) | [Automech (TradeIndia)](https://www.tradeindia.com/products/precision-rolled-ball-screws-9353344.html) | ₹2,500–3,250 (MOQ applies) | Static rating 30–60 kN depending on maker: get real Ca/C0a. Plan ≈ 30 kN with SFU3205, SFU4005 for 40 kN. | — | Option |
| P63 | SFU3205 C7 700 mm with BK/BF | [T3](build.md#t3-servo-and-ballscrew) | [Cart2India](https://www.cart2india.com/ball-screws/metal-ball-screw-nut-ball-screw-sfu3205-c7-with-3205-flange-single-bkbf20-end-machined-for-cnc700mm/00000000004389874497) | ₹93,500 | Heavy import markup: avoid. | — | Rejected |
| P64 | BK25/BF25 end supports | [T3](build.md#t3-servo-and-ballscrew) | — | quote | Check thrust-bearing rating like the screw. | — | Quote needed |

## Hydraulics

| ID | Item | Used in | Vendor | Price | Specs / notes | Assignee | Status |
| -- | ---- | ------- | ------ | ----- | ------------- | -------- | ------ |
| P65 | 10 t low-profile hydraulic ram (single-acting) | [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | [Cart2India](https://cart2india.com/lifting-cylinders/hyadshen-10ton-hydraulic-cylinder-jacklow-profile-hydraulic-ram-jackhydraulic-porta-power-ram-lifting-jackindustrial-mini-hydraulic-cylinder/00000000004390888360) | ₹13,300 | ≈ 1,400 mm² piston: 35 kN at 250 bar. | — | Option |
| P66 | 10 t ram + hand-pump kit | [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | [Ubuy India](https://www.ubuy.co.in/product/QCTCCKS2A-10-ton-hydraulic-cylinder-jack-sets-2-stroke-porta-power-ram-jack-kit-with-cp-180-hydraulic-hand-pump-industrial-mini-acting-lifting-cylinders-for) | ₹14,225 | Hand pump useful for priming the gap. | — | Option |
| P67 | Hydraulic ram, Enerpac / Indian Hi-Tech | [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | — | quote | — | — | Quote needed |
| P68 | Screw-type pressure generator Serrax HPC700S, 0–700 bar | [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | [Aajjo](https://www.aajjo.com/product/serrax-hydraulic-pressure-comperator-hpc700s-0-to-700-bar-pressure-range-0-700-bar-in-delhi-serrax-technologies) | ₹23,500 | Master pump; replace hand wheel with stepper + gearbox. Piston Ø, pitch and stroke volume unknown: measure. | — | Option |
| P69 | Hose, quick couplers, needle/bleed valve, hydraulic oil | [T4](build.md#t4-hydraulic), [T5](build.md#t5-lab-press) | Mumbai hydraulics shop | quote | — | — | Quote needed |

## Frames, guides and presses

| ID | Item | Used in | Vendor | Price | Specs / notes | Assignee | Status |
| -- | ---- | ------- | ------ | ----- | ------------- | -------- | ------ |
| P70 | Four-pillar die set, small | [T1](build.md#t1-voice-coil), [T2](build.md#t2-stepper-and-spring), [T2b](build.md#t2b-pneumatic) | [Paras Presstech (IndiaMART)](https://m.indiamart.com/paraspresstechautomation/pillar-die-sets.html) | ₹12,000 | Ready-made parallel press frame with guide pillars. | — | Option |
| P71 | Four-pillar die set | [T1](build.md#t1-voice-coil), [T2](build.md#t2-stepper-and-spring), [T2b](build.md#t2b-pneumatic) | [JS Tooling (IndiaMART)](https://m.indiamart.com/js-tooling-systems/pillar-die-set.html) | ₹30,000 | — | — | Option |
| P72 | Heavy four-pillar die set, 400 × 500 | [T3](build.md#t3-servo-and-ballscrew) | [IndiaMART (Vadodara)](https://m.indiamart.com/city/vadodara/die-sets.html) | ₹50,000 | — | — | Option |
| P73 | 20 t H-frame hydraulic press (use frame only) | [T3](build.md#t3-servo-and-ballscrew), [T4](build.md#t4-hydraulic) | [IndustryBuying](https://www.industrybuying.com/lp/20-ton-hydraulic-press) | ₹21,239–29,499 | Discard bottle jack. Frame flexes: keep force measurement in the stack. | — | Option |
| P74 | Crossed-roller slide, THK-type | [T1](build.md#t1-voice-coil) | [IndiaMART (various sellers)](https://m.indiamart.com/impcat/crossed-roller-slides.html) | ₹6,000 | Keeps the voice coil centred. | — | Option |
| P75 | Crossed-roller slide Del-Tron LPT-2065SS | [T1](build.md#t1-voice-coil) | [DirectIndustry (US vendor)](https://www.directindustry.com/prod/deltron/product-7138-1882209.html) | US$447 ≈ ₹55,000 via Shipito | — | — | Option |
| P76 | Profile linear guide rail HGR15 | [T2](build.md#t2-stepper-and-spring) | [IndiaMART](https://m.indiamart.com/proddetail/hgr-15-linear-guide-rail-2857504688248.html) | ₹1,700 | Optional; guide only, takes no press force. | — | Option |
| P77 | Linear rail (lead) | [T2](build.md#t2-stepper-and-spring) | [Amazon.in](https://amzn.in/d/080VC7AB) | not checked | Lead from TODO list. Guide only, takes no press force. | — | Lead |
| P78 | Heated lab press, Metwiz 20 t, 200 × 200 mm | [T5](build.md#t5-lab-press) | [IndiaMART (laboratory presses)](https://m.indiamart.com/impcat/laboratory-presses.html) | ₹98,000 | Use frame and ram only; its platens (often ≤ 250 °C) stay off. | — | Option |
| P79 | Heated lab press, Impress Engineers | [T5](build.md#t5-lab-press) | [IndiaMART (laboratory presses)](https://m.indiamart.com/impcat/laboratory-presses.html) | ₹2,00,000 | — | — | Option |
| P80 | Used Carver 4122 heated press | [T5](build.md#t5-lab-press) | [Surplus Record (US)](https://surplusrecord.com/listing/carver-4122-heated-press-5-2-kw-23-amps-230-v-1030658/) | US$1,903 ≈ ₹1.67 L; ≈ ₹2.14 L landed (×1.28) + freight | Heavy: needs a freight forwarder, not Shipito. | — | Option |
| P81 | Carver 3772 heating/cooling platens with digital control | [T5](build.md#t5-lab-press) | [DynaPrice (US)](https://marketplace.dynaprice.com/items/169818/carver+3772+heating+cooling+platens+with+digital+control) | US$2,650 ≈ ₹2.33 L before duty | Only if Carver's own heated platens are wanted. | — | Option |
| P82 | New Carver press (India distributor) | [T5](build.md#t5-lab-press) | [FITCO, Ahmedabad (TradeIndia)](https://www.tradeindia.com/products/astm-c2045257.html) | quote | Far above the used price. | — | Quote needed |
