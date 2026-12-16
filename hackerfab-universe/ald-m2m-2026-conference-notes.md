# ALD-M2M 2026 Conference Notes

{% file src="../.gitbook/assets/ALD-M2M 2026 - Detailed Notes (2).pdf" %}

ALD-M2M 2026 (International Workshop on Atomic Layer Deposition: Materials-to-Manufacturing), IIT Bombay, 13–15 Dec 2026.



### Speakers

| Name                    | Position                                                          | Institution                                                         | Type         |
| ----------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------- | ------------ |
| Ageeth Bol              | Professor                                                         | University of Michigan, USA                                         | Plenary      |
| Anjana Devi             | Professor                                                         | IFW Dresden and TU Dresden, Germany                                 | Plenary      |
| Jin-Seong Park          | Professor                                                         | Hanyang University, Korea                                           | Plenary      |
| Michael Nolan           | Head of Group, Materials Modelling for Devices                    | Tyndall National Institute, Cork, Ireland                           | Plenary      |
| Abhay A. Sagade         | Research Associate Professor, Physics and Nanotechnology          | SRMIST, India                                                       | Invited      |
| Christophe Vallée       | Professor                                                         | University at Albany, SUNY, USA                                     | Invited      |
| David Muñoz-Rojas       | CNRS Research Director                                            | LMGP, Université Grenoble Alpes and CNRS, France                    | Invited      |
| Hao Van Bui             | Vice Director                                                     | Phenikaa Institute for Advanced Study, Phenikaa University, Vietnam | Invited      |
| Jinesh K B              | Professor                                                         | Indian Institute of Space Science and Technology (IIST), India      | Invited      |
| Jiyeon Kim              | Senior Manager                                                    | Lam Research, USA                                                   | Invited      |
| Oliver Briel            | Director, Business Development                                    | Dockweiler Chemicals, Germany                                       | Invited      |
| Parag Banerjee          | Professor                                                         | University of Central Florida, USA                                  | Invited      |
| Ritwik Bhatia           | Staff Scientist                                                   | Veeco Instruments, USA                                              | Invited      |
| Ronald Pearlstein       | Executive Director                                                | Merck, USA                                                          | Invited      |
| Sanjay Gopinath         | VP of Global Products                                             | Lam Research, USA                                                   | Invited      |
| Shyam Surthi            | Distinguished Member of Technical Staff, Advanced NAND Technology | Micron Technology, Singapore                                        | Invited      |
| Ramkumar Vinnakota      | Senior Director, Product Management, ALD                          | Applied Materials, USA                                              | Invited      |
| Abhishek Thakur         | APS Product Manager                                               | AlixLabs AB, Sweden                                                 | Sponsor talk |
| Robert Albrecht         | Expert in Plasma Processing and Thin Film Metrology               | SENTECH Instruments GmbH, Germany                                   | Sponsor talk |
| Veeresh Deshpande       | Associate Professor, Electrical Engineering (moderator)           | IIT Bombay                                                          | Panel        |
| Aditya Sadhanala        | Assistant Professor                                               | IISc Bengaluru                                                      | Panel        |
| Dennis Hausmann         | Senior Director                                                   | Lam Research                                                        | Panel        |
| Rajesh Sathiyanarayanan | Director                                                          | Tokyo Electron India                                                | Panel        |
| Ratheesh Ravindran      | Director General                                                  | C-MET, Pune                                                         | Panel        |
| Somil Rathi             | Director and Head of Global Product Management                    | ASM America                                                         | Panel        |

Organising committee (all IIT Bombay): Saurabh Lodha (Professor, EE), Maheswaran Shanmugam (Professor, Chemistry), Gopalan Rajaraman (Professor, Chemistry), Triratna Muneshwar (Assistant Professor, Metallurgical Engineering and Materials Science), Venkatakrishnarao Dasari (Assistant Professor, Chemistry).

Jinesh K B (IIST) has built his own ALD system. His talk on the evening of 14 Dec is not covered in these notes.

## Day 1 - 13 Dec

One plenary talk on 13 Dec is covered.

### Ageeth Bol (Professor, University of Michigan) - PEALD of 2D TMDs (MoS2, WS2, WSe2)

The talk covered how her group grows 2D transition metal dichalcogenides (TMDs) by plasma-enhanced ALD (PEALD) at low temperature over 8-inch wafers. Most of the work is on MoS2.

#### Tool

Veeco Fiji G2 at UM. Remote ICP plasma, 8-inch wafer compatible, in-situ spectroscopic ellipsometry (SE) and mass spectrometry (MS), glove box attached to the load lock, H2S and H2Se chemistry.

#### Baseline MoS2 PEALD

* Precursor: Mo(NtBu)2(NMe2)2 (a bis-imido bis-amido Mo compound), with H2S + H2 + Ar plasma as co-reactant.
* Window: 100–450 °C at 100 W plasma.
* Pulse diagram shows a 6 s Mo dose and 20 s H2S plasma, with Ar purges between.
* Characterisation: TEM shows a layered film, grain size about 10–50 nm. 12 cycles gives a monolayer signature (Raman + PL). The Raman peak separation (Δ) grows with the number of layers. XPS shows stoichiometric film.
* Reference: Sharma, Bol et al., _Nanoscale_ (2018). Volume and page are unreadable.

#### Replacing H2S with TBDS

H2S is toxic and costly and risky to ship, store and use. Di-tert-butyl disulfide (TBDS) is a liquid, less toxic, and easier to ship and contain.

* New cycle: Mo precursor, then H2 plasma, then TBDS, with purges between. The H2 plasma acts as a reducing agent (Mo6+ to Mo4+) and removes Mo and TBDS ligands.
* Saturation was seen by in-situ SE for every reactant at 350 °C. Settled conditions: 15 s Mo dose, 8 s H2 plasma (300 W), 2 s TBDS dose.
* Growth per cycle (GPC) by in-situ SE: H2S process 1.7 Å/cycle, TBDS process 1.1 Å/cycle. AFM step heights after 100 cycles agree.
* In-situ mass spec tracked isobutene (m/z 56) and H2S (m/z 34) through each step. Proposed mechanism: TBDS adsorbs, the S-S bond breaks and isobutene is released, surface H combines with thiol to form H2S.
* Raman shows more intense defect-related modes for TBDS. XPS shows sulphur vacancies.
* Reference: I. E. Campbell, A. A. Bol et al., _Chem. Mater._ 2025, 37(4), 1478-1490.

#### Tuning the H2 plasma

Varied plasma power (10–300 W) and reactor pressure by changing pumping and H2 flow. Pressures ran from about 20 to about 150 mTorr. Defects drop with higher chamber pressure (rough pump, high flow) and lower plasma power. Work by P. Arellano-Vázquez, in preparation.

#### Out-of-plane “fins”

Vertical flakes grow out of the film, starting at the substrate or on the MoS2. They hurt electrical transport. Hydrogen can both promote and reduce them.

* From WS2 work: an extra plasma step C (H2, Ar or Ar/H2) after the H2S plasma cut fins (Balasubramanyam et al., _ACS Appl. Mater. Interfaces_ 2020).
* For MoS2 they added a fourth step D, an Ar plasma (ABCD process). Variables: Ar flow, power, dose time.
* Best settings: 10 sccm Ar, 50 W, 40 s. Roughness Rq fell from 2.1 nm to 0.44 nm. Particle density per µm² dropped from about 400 to about 60. Both numbers are approximate.

#### WSe2 PEALD

W precursor with 150 W H2Se plasma. Saturated growth at 300 and 400 °C, 0.24 Å/cycle, uniform over an 8-inch wafer with σ = 16% (approx.). Reference in _J. Vac. Sci. Technol. A_.

#### Why conformal TMDs matter

Logic is going vertical (planar FET, FinFET, GAAFET, CFET, then monolithic 3D), and memory already is (vertical channel DRAM, 3D NAND). Denser features need thinner, conformal films.

#### Thermal ALD

Thermal ALD with common precursors (Mo(NtBu)2(NMe2)2, Mo(CO)6) often gives amorphous MoS2 that needs an 850 °C anneal to crystallise. Her group's process uses MoO2Cl2 at 400 °C, inside the BEOL thermal budget. It runs either as PEALD (H2S/Ar plasma, 200 W) or as stop-flow thermal ALD, where the chamber is isolated from the pump during the H2S dose to build pressure. Both show substrate-enhanced growth: fast on SiO2, then slower once the surface is covered.

#### Summary

* PEALD gives 2D TMDs over large areas at low temperature with thickness control. Defect control is still being worked on.
* TBDS is a less toxic alternative to H2S.
* Hydrogen controls S content, changes the surface, and etches out-of-plane structures.
* Mild Ar plasmas are very effective against out-of-plane structures.
* Thermal ALD gives crystalline MoS2, ideal for high aspect ratio structures.
* The (PE)ALD toolbox is large, with many parameters to fine-tune materials.

## Day 2 - 14 Dec

Seven talks, plus the morning poster session.

### Anjana Devi (Professor, IFW Dresden and TU Dresden) - precursor engineering

The theme was molecular engineering as the trigger for new ALD precursors and processes.

* **Gas barrier layers.** Al2O3, SiO2/SiOx, TiO2 and their combinations on PET. The benchmark is oxygen transmission rate (OTR). Solar or electronic encapsulation needs about 10⁻³ to 10⁻¹ cm³ m⁻² day⁻¹. Food packaging needs about 10⁻¹ to 10¹.
* **Y2O3 uses.** Planar waveguides (n about 2.1). High-k gate dielectric (band gap 5.5–5.8 eV, k 14–18). Etch protection against CF4 plasma, because YF3 and YOxFy are hardly volatile. Also luminescent, protective and anti-friction layers (watch makers) and passivation (semiconductors).

#### Yttrium precursor library

Reactivity rises left to right:

| Precursor                   | Co-reactant | Window     | GPC                 |
| --------------------------- | ----------- | ---------- | ------------------- |
| \[Y(thd)3]                  | Ozone       | 350 °C     | 0.22 Å              |
| \[Y(Cp)3]                   | Water       | 250–300 °C | 1.6 Å (approx.)     |
| \[Y(DPAMD)3] (all-nitrogen) | Water       | 150–280 °C | about 1 Å (approx.) |

* All-N coordinated amidinate, guanidinate and formamidinate ligands give more reactivity and a broader ALD window. Reactivity, thermal stability and physical properties can be tuned through the ligand.
* **Zn(DMP)2.** Made from a DMP Grignard and ZnCl2. A non-pyrophoric zinc precursor, unlike DEZ. Suitable for ALD, PEALD, spatial ALD, atmospheric ALD and ALD/MLD. Reference: L. Mai, A. Devi et al., _Small_ 2020.
* **Spatial ALD (credit D. Muñoz-Rojas).** Reactants are separated in space, not time. Up to 100 times faster, at atmospheric pressure, even in open air.
* **Ruthenium.** The motivation slide was Samsung SAIT's IEDM 2025 paper: ALD Ru with over 99% texture quality on amorphous underlayers as a copper replacement below 10 nm. Most Ru precursors rely on oxidative combustion chemistry, and it is hard to get both thermal stability and high volatility. Their answer is HeRu31, with Heraeus Precious Metals: a pale yellow, non-pyrophoric liquid that vaporises cleanly at atmospheric pressure. Patent October 2024. Poster PE-1.
* **DMP ligand family.** Mg(DMP)2 with H2O gives about 2 Å/cycle. Reference: F. Preischel, A. Devi et al., _J. Am. Chem. Soc._ 2025.
* **Summary.** Three case studies: all-N rare-earth precursors for dielectrics and protective coatings, non-pyrophoric Zn precursors, and the liquid Ru precursor. DMP is a promising ligand class.
* **Notice.** 25th EuroCVD-ALD, 23–27 Aug 2027, Paris. It marks 50 years since EuroCVD started.

### Ronald Pearlstein (Executive Director, Merck) - “From Molecule to Module”

* **Metal interconnect choice.** W suits interconnects close to the transistor where later steps run hot. Cu suits low-resistivity BEOL lines. Co caps Cu against electromigration. As line widths approach the electron mean free path, resistivity rises from surface and grain-boundary scattering. Mo has lower thin-film resistivity and a shorter mean free path, and Mo films need no barrier. Barrier-free means lower line resistance and RC delay.
* **Mo from MoCl5 vs MoO2Cl2.** MoO2Cl2 has much higher vapour pressure. MoCl5 etched the TiN substrate, and the etch grew with ampoule temperature. They chose an 85–90 °C ampoule for MoCl5 to limit etching.

#### Key takeaways

* Start at the surface: in-situ data guides design. DMATMS reacts with about 30% more -OH groups than DSBAS, but its GPC is lower because of the co-reactant step.
* Design precursors iteratively: hypothesise, test, screen options with modelling, look for mechanism changes.
* Tailor the process: about 10x growth boost in narrow vias, and more than 80 nm of selective Mo from MoCl5.
* Deliver consistently: Merck's Chemkeeper Vapor 200 holds pressure within +1.8% / -4.1% of setpoint and stays stable from 450 to 1350 sccm with several chambers switching on and off.

### Parag Banerjee (Professor, University of Central Florida) - in-situ techniques + AI/ML

* **Opening.** TEM of Micron DRAM capacitors (TiN on hemispherical-grain poly-Si with 4.2 nm Al2O3), from his IEEE Electron Device Letters paper. Outline: in-situ techniques in ALD/ALE (spectroscopic ellipsometry and quadrupole mass spectrometry), in-situ + ML, AI-driven analysis, linking ab initio to in situ.
* **ALD and ALE basics.** ALD of Al2O3: 2 Al(CH3)3 + 3 H2O → Al2O3 + 6 CH4. Thermal ALE of ZnO with acetylacetone: 2 H(acac) + ZnO → Zn(acac)2↑ + H2O↑.

#### In-situ methods

| Method                            | Measures                                       | Strength                         | Limitation                                        |
| --------------------------------- | ---------------------------------------------- | -------------------------------- | ------------------------------------------------- |
| QCM                               | Mass gain per half-cycle                       | Simple, fast                     | Pressure, temperature and location sensitive      |
| FTIR                              | IR-active bonds per half-cycle                 | Chemistry revealed               | No physical information                           |
| Spectroscopic ellipsometry        | Thickness change per half-cycle                | Optical thickness, n, k          | No chemistry, issues with metals                  |
| Quadrupole mass spec              | Gas by-products per half-cycle                 | Chemistry revealed               | No physical information, needs a hot-wall reactor |
| Reflectance spectroscopy          | Al2O3, ZnO on a reciprocating wafer            | Simple, used for atmospheric ALD | Simple oxides only                                |
| XPS                               | Film and interface chemistry per cycle         | Very surface sensitive           | Pressure gap                                      |
| STM                               | TMA and water pulses on Ge                     | Early nucleation                 | Pressure gap                                      |
| Electrical resistivity            | Resistivity during oxide doping                | Direct dopant measure            | Conducting samples only                           |
| Calorimetry                       | Reaction enthalpy (Al2O3, TiO2, MnO)           | ALD thermodynamics, ties to DFT  | Needs a LiTaO3 crystal                            |
| X-ray scattering and fluorescence | Nucleation, growth, crystallinity of ZnO on Si | Excellent for early growth       | Needs a synchrotron                               |
| RHEED                             | Surface structure of Al2O3 on Si               | Very surface sensitive           | Pressure gap                                      |

* **SE speeds up process development.** ALD CeO2: saturation versus dose time, temperature window and thickness all from in-situ SE, at 0.17 nm/cycle. Golalikhani et al., _J. Vac. Sci. Technol. A_ 36, 051502 (2018).
* **Tandem SE + QMS.** CVD of a Ru carbonyl at 300 °C tracked by thickness and m/z 18 (H2O), 28 (CO), 41 (C3H5). The same pairing used on an ALE cycle. McNealy-James et al., _JVST A_ 2025.
* **Summary.** Pros: AI will democratise complex analysis. Correlations come from ML linking process variables to in-situ output. Causality will come from multiphysics and ab initio tools. Cons: things change very fast, and nobody is an expert in everything, so “trust but verify” will be hard.
* **Key takeaway.** Process maturity over time runs through chemistry screening, mechanism and kinetics, optimisation, stability, then scale-up. The curves get steeper moving from no in-situ to some, the right one, tandem, in situ + ML, and in situ + AI.

#### Additional notes from the talk

* Industry trains random forests on in-situ data to optimise process parameters.
* The same models give a “global importance map” of which parameters matter most and least. That helps find the likely cause when something goes wrong.
* CS people do not yet know why trained models give 99.99% accurate predictions. He called them “bizarre” and said they cannot be physics based.
* Some people are thinking of dropping in-situ ellipsometry and relying only on trained models. One good ellipsometer costs about USD 150k.
* Ellipsometry data is abundant. An 80/20 train/test split is standard.
* He used KNN and random forest. Random forest worked very well, and it isn't clear why.
* From molecular size and amount of compound, Claude can mimic real mass spectra before the process runs.
* For variables that are not measured accurately, placeholder variables can stand in. Not much work has been done there.
* A setback: these models only cover steady-state TTT (thickness-time-temperature, a 3D graph) behaviour, not nucleation.

### Ritwik Bhatia (Staff Scientist, Veeco Instruments) - ALD process development

* **ALD window.** Every process has a temperature range where growth saturates at one layer. Below it you get condensation or too little activation energy. Above it you get decomposition or desorption.
  * Al2O3: wide window 150–250 °C, desorption above 300 °C, incomplete reaction below 80 °C.
  * ZnO: window with GPC falling as temperature rises, incomplete reaction below 80 °C.
  * TiO2 (TDMAT + H2O): window with falling GPC at 120–250 °C, decomposition above 250 °C (Abendroth et al., _Thin Solid Films_ 2013).
* **Modelling non-idealities.** A model with five pathways: ideal ALD, decomposition, reaction with physisorbed precursor (two cases), and reaction with decomposed precursor. It is the only model that covers decomposition and physisorption. Reference: Muneshwar and Cadien, _J. Appl. Phys._ 2018. Triratna Muneshwar is on this conference's organising committee at IIT Bombay.
* **Batch HfO2.** Flow bypasses the wafer stack (about 1 m/s outside versus 2–5 cm/s between wafers), so uniformity suffers. HfO2 1σ about 4.6% (approx.); Al2O3 about 1.9%, 4–5x better. Non-ALD growth has to be accounted for.

#### Process development steps

{% stepper %}
{% step %}
### Choose precursor
{% endstep %}

{% step %}
### Choose co-reactant
{% endstep %}

{% step %}
### Work out how to get the precursor into the chamber
{% endstep %}

{% step %}
### Find a promising start temperature
{% endstep %}

{% step %}
### Run saturation curves and decide whether exposure mode is needed
{% endstep %}

{% step %}
### Map the ALD window
{% endstep %}
{% endstepper %}

#### Choosing precursor and co-reactant

* Avoid solids where possible: they clog at cold spots, and their sublimation rate drifts as the powder sinters.
* Check thermal stability on two time scales: days to months at bubbler temperature (accelerating-rate calorimetry), and seconds at the deposition temperature (TGA).
* Check vapour pressure.
* Pick the co-reactant: oxides use H2O, O3 or O2 plasma; nitrides use NH3, N2H4 or N2 plasma; metals use H2 plasma or others.
* Sources: literature, suppliers, related precursors, “your friendly neighbourhood chemistry professor”, experiments.
* **IGZO in high aspect ratio structures.** For 3D DRAM with an IGZO channel (Ha et al., IMW 2024; Rajashekhar et al., 2025, with Sandisk). 90:1 aspect ratio: good wafer-scale uniformity, 75% conformality, composition uniform along depth but not following the rule of mixtures.
* **Multicomponent films.** Doped (Al:ZnO), nanolaminate (Al2O3:ZrO2), well mixed (HfxZr1-xO2). ALD suits these and deposition is additive, with diffusion in some cases. It closes with “Or is it?”.

### Jin-Seong Park (Professor, Hanyang University) - oxide semiconductors from material to manufacturing

Much of the fine print is unreadable, so only headlines are here.

* **Industry direction.** TSMC, Samsung, SK hynix and Kioxia are all moving to oxide-semiconductor channels for memory (public IEDM/VLSI results). What they all need from deposition: conformal multi-cation films, a low thermal budget, hydrogen and process stability, low contact resistance, Å-level thickness control. His line: the open question has moved from device physics to manufacturability, which is where ALD decides the outcome.
* **Kioxia 3D OCTRAM.** Eight stacked layers of oxide-channel (IGZO) transistors (IEDM 2025).
* **Talk structure.** Proof (display) → material (four ALD levers: composition by super-cycle, atomic ordering, precursor/ligand chemistry, interface and hydrogen control) → integration (memory and logic) → manufacturing (ALD + ALE) → intelligence (AI-guided design). His closing line: materials-to-manufacturing is not one breakthrough but closing these gaps one module at a time.
* **LTPO displays.** Oxide TFTs in commercial products since the Apple Watch Series 5, which cut power. Hydrogen diffusing from SiNx and LTPS is the key reliability issue.
* **IGZO.** Single-crystal versus amorphous IGZO: deposition, structure, conduction and TFT performance.

### Shyam Surthi (Distinguished Member of Technical Staff, Micron) - ALD in memory manufacturing

* **Pitch multiplication for 2D NAND.** A low-temperature ALD oxide spacer made pitch doubling of active area, word lines and bit lines possible.
* **Micron's simpler stack.** Putting the spacer directly on resist removed one pattern transfer (resist to carbon) and two film layers.
* **Low-temp ALD oxide spacer timeline.** Took a decade: first low-temperature ALD chemistry in 1997 (Klaus, Sneh, George, Univ. of Colorado, _Science_ 1997), then lab scale, full wafer, and high-volume production in 2007.
* **3D NAND.** Cell films go vertically down the memory hole: blocking SiO2, SiN charge trap, tunnel oxide, poly-Si channel, with aspect ratios well past 100:1. Replacement-gate films go in laterally from the slit side: high-k AlOx, TiN barrier, then W fill.

#### Hardware options

No single reactor wins; each trades throughput against gas-exchange speed, chemistry range and cost.

* Batch furnace: lowest cost per wafer, slow gas exchange.
* Single wafer: sub-second gas exchange, higher cost per wafer.
* Multi-station: single-wafer control at higher throughput, but station matching is needed.
* Spatial ALD: no purge wait steps, highest throughput for thin films.
* Mini-batch: in between.

#### What next for 3D NAND

Confined charge trap (SiN cut cell by cell), air gaps between word lines, and self-aligned staircase contacts. Area-selective ALD/ALE are the enablers.

### Lam Research talk on ALD Mo for 3D NAND

Speaker most likely Sanjay Gopinath (VP Global Products, Lam). Conclusions:

* ALD Mo is the right choice for flash word-line metallisation. It has low thin-film resistivity, a high melting point (2623 °C), uses thermal ALD, and gives a barrier-free, zero-nucleation-delay process with Lam's ALTUS Halo interface treatment.
* Vapour transport modelling guides process and hardware development. The complex 3D flash array can be modelled in 1D, and 1D transient models predict how transport scales for any array geometry.
* ALTUS Halo extends to 1000-layer flash. It uses a 4-station chamber architecture with dedicated stations for key steps, scalable precursor delivery, and showerhead gas delivery for uniformity.

### Talk at 17:09 - “Types of interfaces”

One slide from the opening of a talk on interfaces. It classifies interfaces (gas-gas, gas-liquid, gas-solid, liquid-solid, solid-solid) and splits solid-solid into metal-metal, metal-semiconductor, metal-insulator, semiconductor-semiconductor, semiconductor-insulator, insulator-insulator and superconductor-to-MIS. This was very likely the start of Jinesh K B's (IIST) talk.

## Day 3 - 15 Dec

Four talks, then posters.

### Michael Nolan (Head of Group, Materials Modelling for Devices, Tyndall National Institute) - “Materials Processing from Atomistic Multiscale Simulations”

Tyndall in numbers: 650+ researchers, 150+ MSc and PhD students, 90 industry researchers in residence, €500m infrastructure investment, €60m total annual income, 80% competitive funding.

### David Muñoz-Rojas (CNRS Research Director, LMGP Grenoble) - spatial ALD

* Temporal ALD separates precursors in time with purges. Spatial ALD keeps precursors flowing in fixed zones and moves the sample between them. Up to 100x faster, at atmospheric pressure, even in open air.
* **LMGP's SALD.** Deposition from room temperature to 350 °C. Area 1 to 25 cm² (approx.). Growth up to about 1 nm/s (approx.). Works on metal, glass, plastic and paper. Thickness up to several µm.
* Materials made: ZnO, Al2O3, Al:ZnO, SiOx, Cu, Cu2O, CuO, TiO2, MgO, MgF2, SnO2, NiOx, ZrO2, CeO2, Y2O3, Pd, HfO2, Ga2Ox, Ag, AgxO, hybrids (metalcones, MOFs).
* Work areas: design and optimisation (atmospheric plasma activation, laser processing, up-scaling and simulation), fundamental studies (effect of open-air processing, new materials), and applications (transparent conductors, PV, sensors, resistive switching).

### Christophe Vallée (Professor, University at Albany, CNSE) - “Engineering plasma for atomic scale processing”

#### Plasma basics

* Three species matter. Electrons take the RF power and create ions and radicals. Positive ions drive all ion-assisted processes (PVD, RIE), so their energy and density need control. Radicals drive both deposition and etching.
* Gas, pressure, RF power and frequency, and the reactor design (CCP vs ICP) all strongly shape the process.
* Ion energy at a surface is roughly e(Vp - Vdc). Example: Vp = +20 V and Vdc = -180 V gives about 200 eV at a biased substrate. Changing bias power changes Vdc and so the ion energy.

#### Radicals vs ions in PEALD

The popular belief is that PEALD should use only radicals (O from O2 plasma, H from H2 plasma) to avoid damage and charging. Low-energy ions (about 1–30 eV) can help: they open bonds, create active sites, desorb residues and activate reactions. That gives higher GPC, denser films, lower resistivity and better control of crystallinity. ICP tools (and microwave reactors) allow precise control of ion energy. Reference: C. Vallée et al., _JVST A_ 38, 033007 (2020).

#### Ions and crystallinity

* The first papers using ions for PEALD came from Kessels' group at TU Eindhoven, with an ICP tool and RF substrate bias. TiO2 changes phase with bias voltage.
* Co films from cobaltocene with H2/N2 plasma at 80 vs 160 mTorr: the ion energy needed for crystallisation depends on pressure (ion flux). Too large a dose causes sputtering and amorphisation.

#### Ions and conformality

Co in trenches with AR 6 and 3.3. Bias of 0, 5, 15 and 40 W: at 40 W the Co is sputtered and there is nearly no deposition. The bottom/top thickness ratio improves from 0 to 15 W with H2/N2 plasma. Raising pressure with NH3 (160 mTorr) gives better conformality.

#### Gap fill

HDP-CVD style: cycle an Ar sputter step into deposition to stop the trench pinching off. This needs ion-energy control (an HDP source). Lam's Striker ALD dep-etch-dep is the commercial example.

#### Area-selective deposition

Top-down patterning is costly (masks, EUV, self-aligned multiple patterning), some materials are hard to etch, and edge placement error grows. ASD is a solution. Ions can create selectivity in several ways:

{% stepper %}
{% step %}
### Locally inhibit growth

A CFx ion implant on horizontal surfaces blocks them, so Pt ALD grows only on fin sidewalls.
{% endstep %}

{% step %}
### Selective removal

An RF substrate bias after precursor exposure and purge removes precursor weakly bound on metal (C-Y Chou et al., _Chem. Mater._ 2021).
{% endstep %}

{% step %}
### Change GPC or density locally

Push some areas outside the ALD window. Example: Ta2O5 densified by ions on top and bottom surfaces. A later dilute HF etch removes the undensified sidewall film, giving top-and-bottom selective deposition in AR 14 trenches (T. Yeghoyan et al., _JVST A_ 39, 032416 (2021)).
{% endstep %}

{% step %}
### Dep/etch super-cycles

After a few ALD cycles, unwanted nuclei appear on the no-growth surface. A short etch-back clears them, and the loop repeats until the target thickness.

* Pro: fewer defects, more selective thickness.
* Con: the etch can add defects (density, roughness, impurities) and takes time.

His group proposed adding corrective etch steps to PEALD in 2017 (R. Vallée et al., _JVST A_ 35 (2017)). Example: NF3 added to the O2 plasma every few cycles. The same idea gives topographical selectivity (only sidewalls, or only tops) if the etch is chosen to match.
{% endstep %}

{% step %}
### PEALD/quasi-ALE super-cycles

CFx deposition fluorinates the surface, then Ar ion bombardment removes it (Ta2O5 example).
{% endstep %}
{% endstepper %}

#### Conclusion

* Ions can be used in PEALD to change GPC and crystallinity, improve gap fill and make selective processes.
* Reactor design must match the application. GAA and CFET need highly isotropic radicals, so low-Te plasmas such as microwave discharges.
* Question he left: why not pulse the plasma as in pulsed RIE (about 1–10 kHz) to alternate ions and radicals in a trench and limit charging?

### Jiyeon Kim (Senior Manager, Lam Research Pathfinding) - aluminium precursors for selective dielectric-on-metal

* **Why ASD.** Devices are getting taller (3D NAND layer counts), smaller (FinFET to GAA to CFET) and stacked (3D DRAM). That strains etch and lithography, and selective deposition supplements them. Existing examples: Co capping of Cu interconnects, selective Si epitaxy.
* **Lam's 4-step loop for “infinite” selectivity.** Surface pretreatment, inhibitor deposition (vapour), film deposition (ALD/CVD), film correction (ALE/wet etch), then repeat. Two steps must be selective: the inhibitor on the no-growth surface and the ALD film on the growth surface.
* **Use case.** Dielectric-on-metal (DoM) to grow a hardmask only on the metal lines before a dry etch.
* **Focus.** Earlier Lam work handled surface prep (a mild oxidative plasma or UV/O3 removes adventitious carbon) and inhibition with alkyl-amido silanes. This talk asks whether there are better Al precursors than the DMAI/H2O baseline.
* **What causes selectivity loss.** Inadequate inhibition, not inhibitor failure. Steric repulsion means even the smallest inhibitor (DMA-SiMe3) cannot fully cover a typical PECVD SiO2 surface, so active sites remain.
* **Screening.** Options: less reactive precursors (halides are solid and corrosive; alkoxides like Al(OiPr)3 have a limited window and overlap with CVD) or bulkier precursors (amidinates, all-N amides). Candidates: TMA, TDMAA, DMAI, DMA-AMD. Target: more than 4 nm of selective Al2O3 on SiO2 (current process about 2 nm).

#### Results

| Precursor                                  | Selective thickness before loss      | Note                                                    |
| ------------------------------------------ | ------------------------------------ | ------------------------------------------------------- |
| DMAI + water (baseline, TMS-DMA inhibitor) | About 2 nm (40 cycles)               | Water contact angle drops after about 40 cycles         |
| TDMAA (Al amide)                           | Little to none                       | Grows the same on inhibited and bare surfaces, like TMA |
| Al AMD #1 (amidinate)                      | About 5 nm (about 80 cycles)         | 2.5x the baseline                                       |
| Al AMD #2 (amidinate)                      | More than 6.5 nm (up to 100+ cycles) | Over 3x; contact angle stays near 90°                   |

Cost is the same for both amidinates. DSC shows no thermal decomposition before evaporation; AMD #1 evaporates at about 200 °C and #2 at about 215 °C (approx.).

#### Next step

Scale up on a 300 mm HVM tool with Al AMD #1 and #2, and optimise preclean and inhibition. The closing slide credits Anjana Devi's group at IFW Dresden (Harish Parala, Florian Preischel and others) and Lam's Velocity Lab, including Dennis Hausmann.

## Posters

15 posters from the 14 and 15 Dec sessions. The “HF” column marks how relevant each one is to HackerFab.

| Poster                                                                   | Authors (presenter first)                                                                                               | Institution                                                        | Gist                                                                                                                                                                                                                     | HF                       |
| ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------ |
| New liquid ruthenium precursors for ALD (PE-1)                           | Harish Parala, J. Obenlüneschloß, M. Gock, M. Unkrig-Bau, D. Gaiser, Anjana Devi                                        | IFW Dresden, Heraeus, Fraunhofer IMS, TU Dresden                   | Liquid Ru precursors for barrier-free interconnects below 10 nm (the HeRu31 work from Devi's talk)                                                                                                                       | Low                      |
| Molecular engineering of Mo precursors for MoS2                          | Maxime Steinmetz, S. Cwik, J.-L. Wree, M. Nolan, H. Parala, A. Devi                                                     | IFW Dresden, Ruhr Uni Bochum, Tyndall, TU Dresden                  | Two new all-nitrogen Mo(VI) precursors, Mo(NtBu)2(dpamd)2 and Mo(NtBu)2(tBu2DAD), gram-scale synthesis, TGA, sublimes at 90 °C under vacuum                                                                              | Low                      |
| Process optimisation of MoS2 by PEALD and post-sulfurisation             | B. Raju Naik, Mamta Raturi, Sera Sen, Saurabh Lodha                                                                     | IIT Bombay EE                                                      | MoS2 by PEALD at 150/250 °C, then a 1 h H2S anneal at 800 °C. 150 °C film plus anneal matches 250 °C film; longer H2S gives bigger grains but rougher film. Has a CVD vs MOCVD vs ALD comparison table                   | Medium (IITB, same fab)  |
| Area-selective ALD for shunt-free silicon solar cells (DA-09)            | Nilesh, Namitha D'souza, Somnath C. Roy, Jatin K. Rath                                                                  | IIT Madras                                                         | Uses AS-ALD to stop TiO2 wrapping onto wafer edges and back, replacing laser scribing or chemical etch for edge isolation. Uses an Oxford FlexAL                                                                         | Low                      |
| Wafer-scale processing of goldene FETs                                   | Sudhir Sharma, Ramesh Jagannathan                                                                                       | NYU Abu Dhabi                                                      | CMOS-compatible processing of single-atom-thick gold sheets into FET arrays over 4-inch Si                                                                                                                               | Low                      |
| GROW2D: AI-driven process optimisation for ALD and 2D growth             | Raj Singh, Diya Kapoor, Gopalan Rajaraman                                                                               | IIT Bombay Chemistry                                               | Web platform that uses Bayesian optimisation and Gaussian process regression to suggest the next growth recipe. Shown on MoS2 CVD, to be extended to ALD                                                                 | High                     |
| Atomistic insights into plasma ALD of h-BN (DFT + ML)                    | Manjeet Kumar, Ronald M. Pearlstein, Haripin Chandra, Saurabh Lodha, Maheswaran Shanmugam, Gopalan Rajaraman            | IIT Bombay Chemistry                                               | DFT plus molecular ML to screen boron precursors for plasma ALD of h-BN                                                                                                                                                  | Medium                   |
| Advancing precursor design and growth kinetics in ALD: DFT to deposition | Arulkumar Rasu, Gopalan Rajaraman                                                                                       | IIT Bombay Chemistry                                               | Models metal ALD (Mo, Ti, Hf), impurity uptake (C, Cl, O) and multilayer stacks                                                                                                                                          | Medium                   |
| Liquid-metal printed HfO2 dielectric for 2D WS2 transistors              | Not recorded                                                                                                            | Funded by IIT Bombay; used the IITB Nanofab                        | Squeeze-prints a Ga2O3 skin from liquid gallium, grows ALD HfO2 on it, and transfers the stack onto WS2. Subthreshold swing down to 74.5 mV/dec, gate leakage below 10⁻⁶ A/cm²                                           | Low                      |
| Custom ALD reactor modelling (full title not recorded)                   | Abraham ... (full author list not recorded)                                                                             | NCPRE, IIT Bombay                                                  | A simulated 3.9 L custom chamber whose walls have 41x the wafer area. Sticking-probability model for TMA/H2O and a CFD mesh of 504,592 cells. Measured: TMA lingers 4–7x longer than the gas-exchange time (V/Q = 1.8 s) | Very high                |
| Single-step MOCVD route to phase-pure Cu2O for BEOL p-type oxides        | Swagatika Nayak, S. S. Priyadarsini, K. Gandheev, Anjali Nair L, Subho Dasgupta, Srinivasan Raghavan, Sushobhan Avasthi | CeNSE, IISc Bangalore                                              | Cu2O exists only in a narrow oxygen/temperature window. They hit it in one step under the 450 °C BEOL limit                                                                                                              | Low                      |
| Ultrathin ALD TiO2 and HfO2 interlayers in Pt/p-Si Schottky contacts     | C. P. Harisha, M.-H. Liao, C.-C. Kei, S. Joshi                                                                          | NIE Mysuru, NTU Taiwan, NITK, Taiwan Instrument Research Institute | 1–3 nm ALD interlayers change barrier height and inhomogeneity. TiO2 from TDMAT/H2O at 250 °C, 0.56 Å/cycle; HfO2 from TEMAH/H2O at 300 °C, 0.60 Å/cycle                                                                 | Medium (NTU Taiwan link) |
| ALD W-doped SnO2 TFTs for indium-free BEOL                               | Mansi Anil Patil, D. Dhoble, S. Kubakaddi, M. Raturi, M. A. Villena, G. Thareja, Saurabh Lodha                          | IIT Bombay EE (SLODHA, IITBNF), Univ. Granada, Applied Materials   | PEALD supercycles of TDMASn and a W precursor with O2 plasma at 150 °C, tracked by in-situ ellipsometry                                                                                                                  | High (IITB, in-situ SE)  |
| Work-function-driven contacts in ALD ZnO:HfOx UV photodetectors          | Meenakshi, Prathap Pathi                                                                                                | CSIR-NPL New Delhi, AcSIR                                          | Hf in ALD ZnO shifts the work function and the Al contact behaviour in MSM UV detectors                                                                                                                                  | Low                      |
| ZnON poster (full title not recorded)                                    | Not recorded                                                                                                            | Not recorded                                                       | Why nitrogen in ZnO: tunes band gap, improves properties, XPS evidence                                                                                                                                                   | Low                      |

The Schottky interlayer poster lists National Taiwan University. An NTU Taiwan master's student at the workshop has also built his own ALD and may be connected to that group.

## Notebook

Handwritten notes, typed up. Uncertain words are marked \[?].

### Ageeth Bol (2D materials + ALD)

* 3D Si gets defective below 5 nm, and charge-carrier mobility drops.
* 2D materials: a monolayer, usually larger atomic mass, high mobility and low leakage. imec has 2D materials on its roadmap.
* Scotch-tape method: very crystalline output and a fairly easy process, but poor thickness control.
* Large-scale synthesis is by CVD at around 1000 °C. Yields are best on sapphire wafers, but transferring from sapphire to the target isn't compatible with 3D stacks.
* MoS2 grows linearly with the number of ALD cycles (at 450 °C), measured by spectroscopic ellipsometry. Margin note: thermal ALD for MoS2 gives conformality, about 5x PEALD \[?].
* TBDS is preferred over H2S for safety and transport (H2S is toxic).
* MoO2Cl2 is very volatile, so a good precursor for thermal ALD.

### Oliver Briel, Dockweiler Chemicals (precursors for semiconductor applications)

* Dockweiler makes high-quality organic and inorganic precursors and works as a service company on chemistry and joint process development.
* Questions for choosing a good precursor: vapour pressure, suitable melting point and physical state, stability, scalable synthesis, safe handling and storage.
* Ligand families: metal amides, N-C-N chelates (amidinates), N-N-N chelates (triazenides, emerging; they are trying to move here).
* Homoleptic design (one ligand type) is for plausibility testing. Heteroleptic (more than one) is for applications.
* ASGARD: next-gen Sc precursor. OLYMPUS: next-gen Y precursor. Made by modular terminal substitution; can be used for MOCVD of AlScN/GaN. Finding ways to bring them into ALD.

### Ritwik Bhatia, Veeco (practical aspects)

* Veeco makes ALD tools. ALD is self-limiting and sequential.
* Residual hydroxyl H stays on the substrate because of TMA's steric hindrance: 2–3% at high temperature, 20% at low temperature. That is very bad for PERC solar cells, where the Si backside is passivated.
* Anneal at 350–450 °C for passivation. Anneal at 700–800 °C for metallisation, to lower surface recombination.
* This outgasses hydrogen and causes blisters. Solved by a thin (about 5 nm \[?]) annealed Al2O3 layer so H escapes \[?].

### Lam (metallisation / molybdenum)

* People are now close to 1000-layer stacking.
* For NAND, MoO2Cl2 is preferred. For DRAM, MoCl5 is preferred.
* The basic problem with ALD Mo is the surface-energy mismatch between substrate and metal. An intermediate nitride layer is needed, because dielectric-nitride and nitride-metal attraction are comparable.
* ALD TiN + ALD W (Lam ALTUS LFW).
*   Overall reaction: MoO2Cl2 + 3 H2 → Mo + 2 H2O + 2 HCl. Steps:

    1. Dissociative adsorption of MoO2Cl2.
    2. Dissociative adsorption of H2 where Mo is available.
    3. Adsorbed H reacts with adsorbed MoOx.
    4. By-products (H2O, HCl) desorb.

    Step (iv) is rate-limiting. DFT is used for sticking coefficients.
* Flash word-line metallisation: word-line diffusion time increases with metal thickness.

### Day 3 — Michael Nolan, materials modelling for CMOS integration (Tyndall)

* Ireland is actually good for semis.
* Filters for choosing a material: F1, the property you want. F2, can it be deposited. F3, a second property, more important because it is application oriented.
* Loop: model → synthesise → check properties → electrical tests → back to model.
* They do quick work on 2-inch wafers, then send to imec for 12-inch checks.
* Aurivillius multiferroics are a current research challenge, for interconnects too.
* Biggest modelling issue: most papers model perfect surfaces with DFT. Example: adding O2 to ZrN in simulation gives spontaneous oxidation of Zr, and that's without structural defects.
* Precursor molecules, surface process chemistry, ML and device measurements should all be modelled together through TCAD (“multiscale modelling”). This heavily saves time.
* Thermal self-limiting ALE of HfO2: HfO2 + HF → HfF4 surface layer + H2O, then TiCl4 removes it. Whether a step is self-limiting or spontaneous is checked with Gibbs free energy vs temperature plots.
* Amorphous HfO2 and ZrO2 etch faster than crystalline films.

### Jiyeon Kim, Lam (Al precursors for selective dielectric-on-metal)

* MRS = market required spec.
* Inhibition = inhibitor deposition.

## What matters for HackerFab

The most useful outcome is a clear path to a student-built thermal ALD for Al2O3, plus a set of people to ask.

### If we build an ALD

* Start with TMA + H2O Al2O3. It is the textbook reaction (Banerjee), its window is wide (150–250 °C, Bhatia), and every in-situ tool is calibrated against it. TMA is pyrophoric, so it needs proper handling; Devi's talk shows the field moving to non-pyrophoric alternatives such as Zn(DMP)2.
* Bhatia's six steps are a ready project plan: precursor, co-reactant, delivery, start temperature, saturation curves, then map the window.
* Avoid solid precursors (they clog at cold spots and their sublimation rate drifts). Check stability at bubbler temperature for days and at deposition temperature for seconds.
* Purge times matter more than they look. The NCPRE IIT Bombay poster measured TMA lingering 4–7x longer than the gas-exchange time in a custom chamber. Their modelling (CFD plus a sticking-probability model) is close to our digital-twin work. Finding that group is the top action from the posters.
* Low-temperature ALD leaves more hydrogen in films (about 20% vs 2–3%, notebook), which can blister on later anneals.

### Monitoring and digital twins

* Banerjee's message lines up with HackerFab's digital twin and pre-emptive simulation work: in-situ data plus ML shortens process development. Random forests on in-situ data, with feature importance to find root causes, are a cheap place to start.
* A full in-situ spectroscopic ellipsometer is out of reach. Cheaper in-situ options from his table: a quartz crystal microbalance for mass per half-cycle, or a residual gas analyser for by-products.
* IIT Bombay's GROW2D poster (Rajaraman group) already does Bayesian recipe optimisation. Worth talking to them before writing our own.

### Plasma, RF and the OES

* Vallée's talk gives the physics for HackerFab's RF work: ion energy is about e(Vp - Vdc), and bias power sets Vdc. Low-energy ions (1–30 eV) help PEALD, while too much sputters the film. The matching network and the RF source PCB decide what plasma we can run.
* An OES on our own plasma would see the species he talks about (radicals versus ions) and could tell us what a recipe change actually did.

### People to follow up

{% stepper %}
{% step %}
### Jinesh K B, IIST

He built an ALD system (DST project, 2020–2023).
{% endstep %}

{% step %}
### NTU Taiwan master's student

Built his own ALD.
{% endstep %}

{% step %}
### The NCPRE IIT Bombay custom-reactor team

Abraham ... They are on campus.
{% endstep %}

{% step %}
### Gopalan Rajaraman's group, IIT Bombay Chemistry

GROW2D, DFT of ALD precursors. On campus.
{% endstep %}

{% step %}
### Saurabh Lodha's SLODHA lab, IIT Bombay EE

PEALD with in-situ SE, MoS2, W:SnO2. On campus and on the organising committee.
{% endstep %}

{% step %}
### Triratna Muneshwar, IIT Bombay Metallurgical Engineering and Materials Science

On the organising committee. His non-ideality model is the one Veeco uses.
{% endstep %}
{% endstepper %}

## Fact checks and unclear items

### Fact checks

| Claim                                       | Source                | Check                                                                                                                                                                                                                                                                                                                                                                        | Verdict                                                                 |
| ------------------------------------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| A good ellipsometer costs about USD 150k    | Banerjee, typed notes | No vendor publishes a price. University of Southampton tendered a 200 mm spectroscopic ellipsometer at £250,000 excluding VAT in 2023 ([tender](https://www.find-tender.service.gov.uk/Notice/020225-2023)). Market reports put standard SE systems at about USD 45k-150k and automated research systems above USD 200k. A used benchtop SE was listed on eBay at USD 12,000 | Plausible for a research in-situ SE; full wafer-mapping tools cost more |
| TBDS replaces H2S in MoS2 PEALD             | Bol                   | Published as Campbell, ..., Bol, _Chem. Mater._ 37(4), 1478-1490 (2025). Abstract: TBDS is far less hazardous and cheaper than H2S, and gives layered, stoichiometric MoS2 ([UCC record](https://research.ucc.ie/en/publications/di-tert-butyl-disulfide-as-a-replacement-for-hydrogen-sulfide-in/))                                                                         | Confirmed                                                               |
| The tool was a Veeco Fiji G2                | Bol                   | Veeco press coverage confirms UM used a Fiji G2 PEALD for this work ([Semiconductor Today](https://semiconductor-today.com/news_items/2025/jun/veeco-michigan-190625.shtml))                                                                                                                                                                                                 | Confirmed                                                               |
| Jinesh K B (IIST) built an ALD system       | Conference programme  | DST Device Development Programme project, PI Dr K. B. Jinesh, IIST, INR 1.13 crore, 2020-2023 ([India Science and Technology](https://indiascienceandtechnology.gov.in/node/162955)). The project title on that page reads “Department of an Atomic Layer Deposition System”, most likely a typo for “Development”                                                           | Confirmed (as a funded build)                                           |
| Mo melts at about 2623 °C                   | Lam                   | Standard value                                                                                                                                                                                                                                                                                                                                                               | Confirmed                                                               |
| First low-temperature ALD chemistry in 1997 | Surthi                | Klaus, Sneh, George, _Science_ 278, 1934 (1997), catalysed SiO2 ALD                                                                                                                                                                                                                                                                                                          | Confirmed                                                               |

### Unclear or not covered

* Not covered: the morning of Day 1. Oliver Briel's talk is from handwritten notes only.
* The speaker of the Day 2 Lam talk on ALD Mo is not confirmed; likely Sanjay Gopinath.
* Numbers marked “approx.” are best readings and may be slightly off. Jin-Seong Park's talk is covered at headline level only.
* Full titles were not recorded for the custom-reactor (NCPRE), ZnON and WS2/HfO2 posters.
