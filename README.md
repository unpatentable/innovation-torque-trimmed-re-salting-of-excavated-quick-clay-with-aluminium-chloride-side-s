# Torque-Trimmed Re-Salting of Excavated Quick Clay with Aluminium Chloride Side-Stream Liquor

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Green Chemistry](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=green-chemistry)

---

### Why We Invented This Technology
Docket: open problem #12273 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
Quick clay is marine clay that has lost its sea salt, so it turns liquid when dug. This open disclosure uses raw aqueous aluminium chloride side-stream liquor to put the salt back. A mobile open-trough mixer first liquefies the excavated clay, then doses liquor and stiffens it into stackable fill. Two matched rotors, one before and one after dosing, give a differential torque. A PID loop uses that signal to trim liquor dose to a target remoulded strength, within chloride and pH limits. Both halves of the by-product do work: aluminium bonds the clay, and chloride restores lost salinity. The result is a bulk outlet, valued against lime or potash, needing only standard equipment.

## Background & Prior Work
The chemistry is established. [US4372786A](https://patents.google.com/patent/US4372786A/en) describes mixing dry hydroxy-aluminium, Al(OH)2.5Cl0.5, with potassium chloride into Norwegian quick clay to form in-situ columns. The [Ulvensplitten study](https://cdnsciencepub.com/doi/10.1139/cgj-2015-0077) reports that potassium chloride wells raised remoulded strength from below 0.5 kPa to above 6 kPa. It also reports that aluminium chloride improved remoulded strength most in a diffusion test, but acidified the clay enough to alter its minerals.

Existing soil machines control additives differently. [US 6,171,030](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6171030) ties dosing to mixer speed, and [US 6,183,159](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6183159) ties it to soil throughput. This design uses unrefined acidic liquor, neutralises it inside excavated clay, and sets the dose from torque measured before and after addition.

## Competitive Landscape & Strategic Edge
The side stream's usual destination is coagulant manufacture, where water chemists buy aluminium and treat chloride and acidity as burdens. Contractors facing liquefied clay usually choose lime, cement or landfill. Potassium chloride is the closest salt competitor, and sodium chloride is cheaper, but both rely mainly on soluble or exchangeable ions that later leaching can remove. The missed opportunity lies between these industries. Quick clay occurs in Norway and Quebec, regions that also host silicon and metal smelting. The liquor can therefore replace a purchased stabiliser within regional trucking distance. The producer sells it as delivered, without evaporation, calcination or base purchase, and gains a customer group unrelated to its present buyer.

## Core Concept
**Inverted assumptions.** Normally the liquor is purified before use, chloride is a disposal problem, and quick clay must never be disturbed. Here the liquor stays raw, the clay acts as the neutralising reactor, chloride is a working ingredient, and the clay is deliberately liquefied. Liquefaction happens only after excavation, inside a contained trough, where it makes mixing cheap. The nanomanufacturing parallel is direct coagulation casting, in which a fluid colloidal suspension is stiffened at almost constant water content by changing its surface chemistry. Quick clay is already such a suspension, made of naturally deflocculated mineral plates.

**Chemistry and dose.** Added Al³⁺ hydrolyses on contact with calcite, exchange sites and clay edges:

AlCl₃ + 1.5 CaCO₃ + 1.5 H₂O → Al(OH)₃ + 1.5 CaCl₂ + 1.5 CO₂

Intermediate hydroxy-aluminium polymers adsorb on the plates and bridge them. The calcium chloride formed compresses the electrical double layer straight away. The starting dose is D₀ = 5 kg AlCl₃ per m³ of clay, with a trial range of 2–11 kg/m³. With 25 wt% liquor, 5 kg/m³ means 20 kg of liquor. This adds 15 kg of water, raising water content by about one percentage point in clay with a dry density of 1.4 t/m³. Liquor below 15 wt% adds too much water and is unsuitable without blending.

**Two hard limits.** The *marine ceiling* keeps pore-water chloride at or below that of the seawater in which the clay was deposited, about 19 kg/m³:

D_max = 1.25 × (19n − C₀)

Here n is porosity, C₀ is native chloride in kg per m³ of clay, and 1.25 is the AlCl₃/Cl mass ratio. For n = 0.5 and C₀ = 0.5, D_max is about 11 kg/m³. The *pH floor* is 6.5, near minimum aluminium solubility and intended to prevent the mineral damage reported for unbuffered aluminium chloride. Each kilogram of AlCl₃ releases 22.5 mol of acidity. A 5 kg dose therefore needs 112 mol of alkalinity, while clay containing 1% calcite holds about 280 mol/m³. Low-carbonate clay receives fine limestone at up to 1.13 kg per kg of AlCl₃, added ahead of the liquor.

**Apparatus.** The reference line handles 150 m³/h:
1. A screened hopper and belt scale measure clay feed.
2. Open trough A (about 1.5 m wide, 3 m long, 60 s residence, 20 rpm) remoulds the clay to liquid. Its drive reports torque T_A.
3. A weir spreads the clay into a thin sheet. Polypropylene or PVDF nozzles spray liquor across it at about 3 t/h.
4. Open trough B has identical paddles, speed and weir-controlled fill. It mixes the clay and reports torque T_B.
5. A conveyor discharges to lined trucks or directly to the fill area.

Both troughs are rubber-lined and stay open because full reaction with calcite could release about 1.3 m³ of CO₂ per m³ of clay. In a closed pipe this gas would corrupt pressure readings and create slugs. The mixing area needs forced ventilation if enclosed.

**Differential torque signal.** Each rotor's torque includes paddle resistance proportional to clay strength, plus bearing friction and the weight of lifted clay. Because the rotors are matched, subtraction cancels most of the shared terms:

s_B = s_A + (T_B − T_A)/k

Here s_A is the untreated remoulded strength from a fall-cone test, typically below 0.5 kPa. The constant k comes from fall-cone tests on trough B grab samples. For 12 immersed paddles of 0.03 m² at 0.5 m mean radius and a resistance factor near 10, k is about 1.8 N·m per Pa. A 4 kPa clay then gives roughly 7 kN·m and 15 kW, easily read by an ordinary variable-speed drive or shaft torque sensor. T_A also confirms full remoulding: if it is still falling with extra residence time, feed is slowed.

**PID law.** Feedforward handles throughput and PID handles changing clay:

D = D₀ + K_c [e + (1/T_i)∫e dt + T_d de/dt], with e = s_set − s_B

q_liquor = D × Q_clay / x

Here x is the AlCl₃ mass fraction and s_set starts at 4 kPa. A 10% dose step at commissioning gives process gain K, delay θ and lag τ. Expected values are θ ≈ 30 s and τ ≈ 60 s. Internal-model tuning then gives K_c ≈ 1/K, T_i ≈ 60 s and T_d ≈ 10 s, with a 3 s derivative filter. D is clamped between 2 kg/m³ and D_max, and the integral freezes at either clamp.

Overdosing can reverse surface charge and restabilise the clay, which would flip the loop's sign. Every 10 minutes the controller raises dose by 5% for three minutes. If s_B does not rise, PID is suspended, dose returns to its last effective value and the operator is alerted. A grab-sample pH below 6.5 increases limestone. Clay that still misses the target is recirculated or sent to normal disposal.

**Placement and release.** Batches are released only after a 24-hour fall-cone check on fully remoulded samples. At 4 kPa, a slope-stability estimate allows lifts of about 0.8 m with a safety factor near 1.4. Sand or wood-chip drainage layers separate the lifts, and each lift consolidates before the next. The product is non-quick landscaping, berm or restoration fill, not structural or road-bearing fill.

**Optional embodiment.** Clay liquefied in trough A is pumped by hose and dosed at an open placement nozzle, reducing truck use. At 0.3 kPa yield stress, a 150 mm hose loses about 8 bar per 100 m. A burst would release liquid clay, so this version needs bunding, automatic shutoff and separate geotechnical approval.

## Physics & Logical Feasibility
Mass balance closes: all aluminium, chloride and water in the liquor leaves in the fill, with CO₂ the main gaseous product. No heat is required. At 5 kg/m³, calcite neutralisation releases at most about 2.5 kg CO₂ per m³ of clay. Mixing draws only tens of kilowatts, and loop delays are far shorter than typical changes in excavated material.

PID can regulate dose, but it cannot create construction demand. That is met through several sites and storage. The critical assumption is that short mixing achieves strengths comparable with published salt treatments. Prior studies support the direction and magnitude, but the 5 kg/m³ dose and the one-minute response are estimates requiring trials. Clay whose excess water prevents 4 kPa at D_max falls outside the operating window.

## Implementation Readiness & Key Constraints
Every component is commercially available.

- **Months 0–3:** analyse liquor for free acid and trace metals; run bench dose, pH, leaching and fall-cone tests on three clays.
- **Months 3–8:** convert a rented twin-trough pugmill and treat about 1,000 m³, comparing with potassium chloride and lime.
- **Months 8–14:** monitor a drained trial berm and obtain product approval.
- **Months 14–24:** operate one commercial line.

An early stop rule applies: abandon a clay source if 11 kg/m³ cannot reach 2 kPa after 24 hours. Main dependencies are access to excavation projects, consistent liquor above 15 wt%, and regulatory acceptance. Frozen ground interrupts work, so lined storage is needed. A 500 m³ tank holds roughly 600 t, equal to 200 operating hours.

## Utility & Purpose
The producer gains a second outlet that needs no chemical conversion. Each 10,000 t of 25% liquor treats about 500,000 m³ of clay at the starting dose. One line working 2,000 hours a year processes 300,000 m³ and uses about 6,000 t of liquor. Two such lines would therefore absorb more than 10,000 t/year if enough clay is available. Contractors gain an alternative to lime and to hauling liquefied clay to landfill. Communities near sensitive slopes benefit because excavated clay becomes less likely to flow again when disturbed. Immediate users are road, rail and landslide-remediation projects within about 100 km of the source.

## Potential Applications & Impact
First applications are noise berms, landscape restoration, landfill shaping and carefully engineered counterweight fills. Dredged low-salinity clays and other deflocculated muds are plausible later targets, each requiring its own dose curve. Iron-bearing aluminium chloride liquors may also work, since Fe³⁺ hydrolyses similarly.

The differential-torque method is an enabling tool in its own right. It could meter lime, polymers or fly-ash-derived salts by achieved strength instead of a fixed recipe, reducing overdosing and producing a continuous quality record. More broadly, the concept suggests matching industrial brines to soils that have lost specific ions, instead of paying to separate brines into pure products.

## Market/Adoption Feasibility (If Applicable)
One line should cost roughly €0.6–1.2 million, or far less if rented; these are planning estimates. At equal charge, 5 kg AlCl₃ replaces about 8.4 kg KCl, worth €2.9 at an assumed €350/t. Replacing 40 kg of quicklime at €150/t saves about €6. This implies a delivered liquor value ceiling of €145–300/t. Haulage of perhaps €15–20/t, contractor margin and testing must come out of that. Cheap sodium chloride could undercut it where leaching durability is unimportant. The producer should sign multi-project call-off agreements and keep the present buyer, using this route for growth and contingency.

## Risk & Counterarguments
Demand is project-based, so the outlet may be irregular. Chloride can corrode steel and concrete reinforcement and can harm freshwater, wells or roadside vegetation. The marine ceiling limits inventory but does not make leachate harmless, so sites need setbacks, drainage monitoring and dilution calculations. Trace nickel, chromium or other metals may disqualify a liquor. By-product or end-of-waste status must be settled locally. Acid handling requires bunding, eye protection and compatible pumps. Torque can drift through paddle wear, clay sticking or unequal fill, making daily empty-running and fall-cone calibration essential. Excavating quick clay can itself trigger landslides, so this process never replaces slope-stability design.

## Open Questions & Future Research Directions
Priority work is a dose–strength map covering water content, calcite, salinity and liquor composition. Trials should determine how much strength appears within one minute, 24 hours and 90 days, and whether it survives freeze–thaw and freshwater leaching. Side-by-side tests should isolate aluminium's benefit over equal-charge sodium, potassium and calcium chlorides. Researchers should also measure CO₂ retention, chloride release and trace-metal mobility. Control studies could compare differential torque with single-rotor torque to quantify its value. Later work may examine blends with bark or crushed rock, winter operation, pumped placement, and regional matching of liquor production with excavation schedules.

## Novelty Threshold Justification
**Medium Novelty.** Aluminium-based quick clay stabilisation, torque sensing and PID control are all known, and none is claimed alone. The closest chemistry is [US4372786A](https://patents.google.com/patent/US4372786A/en); the closest dosing machines are US 6,171,030 and US 6,183,159. [US 4,707,139](https://patents.google.com/patent/US4707139) uses mixer motor current for feedback, but controls a discharge pump. The new combination is deliberate liquefaction of excavated quick clay, addition of raw acidic side-stream liquor, differential torque from matched rotors around the dosing point, and PID trimming bounded by original marine salinity, pH and a gain-sign test. The three searches did not find this combination. Japanese, Chinese and Nordic patents were not well covered.

## References & Prior Art Checks
- [US4372786A](https://patents.google.com/patent/US4372786A/en), clay stabilisation with chemical solutions
- [US4377419](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4377419), hydroxy-aluminium solution
- [Ulvensplitten potassium chloride study](https://cdnsciencepub.com/doi/10.1139/cgj-2015-0077)
- [US 6,171,030](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6171030), soil improving machine
- [US 6,183,159](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6183159), soil treating machine
- [US 4,707,139](https://patents.google.com/patent/US4707139), continuous mixer control
- [US20170072375A1](https://patents.google.com/patent/US20170072375A1/en), batch soil improvement

Sources were reviewed as search excerpts, not full texts. Direct coagulation casting is cited from recall.

**Prior art searched:**
1. "quick clay stabilization aluminium chloride OR hydroxy-aluminium OR "polyaluminium chloride" remoulded shear strength excavated clay salt treatment Norway". Used: US4372786A, US4377419, Ulvensplitten study.
2. "patent excavated soft clay sludge continuous mixer torque feedback control coagulant additive dosing yield stress remoulded soil improvement aluminium chloride". Used: US4372786A, US20170072375A1.
3. "patent continuous mixer excavated mud or sensitive clay, stabilizer feed rate controlled by measured mixing torque or motor current before and after additive, two mixing shafts in series, PID". Used: US 6,171,030, US 6,183,159, US 4,707,139.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/torque-trimmed-re-salting-of-excavated-quick-clay-with-aluminium-chloride-side-stream-liquor)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-torque-trimmed-re-salting-of-excavated-quick-clay-with-aluminium-chloride-side-stream-liquor)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-torque-trimmed-re-salting-of-excavated-quick-clay-with-aluminium-chloride-side-stream-liquor)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Torque-Trimmed-Re-Salting-of-Excavated-Quick-Clay-with-Aluminium-Chloride-Side-Stream-Liquor.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Torque-Trimmed-Re-Salting-of-Excavated-Quick-Clay-with-Aluminium-Chlor.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Torque-Trimmed-Re-Salting-of-Excavated-Quick-Clay-with-Aluminium-Chl.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/gRUB058EPgVchlgoQQvX_a18GfPFsDwEWUIzONT-Dt0)
- [View Implementation Guide on Arweave](https://arweave.net/vo9Wz9QTYtsatpwaDT1RlAk6aHOdl4-VYILhsJz4CzU)

**Suggested Citation:**
> Unpatentable.org (2026). *Torque-Trimmed Re-Salting of Excavated Quick Clay with Aluminium Chloride Side-Stream Liquor.* Defensive Publication Series.
> https://unpatentable.org/innovation/torque-trimmed-re-salting-of-excavated-quick-clay-with-aluminium-chloride-side-stream-liquor

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Green Chemistry",
  "published": "2026-12-26",
  "arweave_main_tx": "gRUB058EPgVchlgoQQvX_a18GfPFsDwEWUIzONT-Dt0",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "vo9Wz9QTYtsatpwaDT1RlAk6aHOdl4-VYILhsJz4CzU",
  "value_unlocked": "$0.3B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
