# Evaporative Age-Coded Water Slates for Single-Frame Triage of Peer Groups in Large Classes

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Collaborative Learning](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=collaborative-learning)

---

### Why We Invented This Technology
Primary pupils in overcrowded sub-Saharan African classrooms suffer most: the regional pupil-teacher ratio is reported at about 40:1 or more (roughly 58:1 counting only trained teachers, a figure that still needs checking against UNESCO UIS data), and some Malawian classes reach 300 pupils. Over 80% of grade 3 learners in low-income African countries reportedly cannot read with comprehension in any language, and the region needs 15 million more teachers by 2030, so peer learning is the only teaching resource that grows with class size. Teachers say they favour group work, yet filmed lessons in Malawi show call-and-response dominating because one adult cannot hear or steer many groups at once. Speech recognition for African low-resource languages is now good enough for automated oral reading assessment in Ghana, so sensing what happens inside peer groups is plausible for the first time; my one search found no work applying it to group-work orchestration. If nothing changes, tens of millions of children (my rough estimate) will keep spending years in school without learning to read.

### The Innovation
## Abstract
Each peer group works on a reusable hydrochromic slate written on with plain water. Every answer the group commits is wetted across three sub-cells whose water capacities stand in a 1:3:9 ratio. The sub-cells dry out in sequence, so each mark carries a self-generated "thermometer code" of its own age. One offline phone photograph of the raised slates therefore recovers every group's checkpoint timeline, current activity and correctness, and classifies groups as advancing, grinding, dormant, divergent or complete. No per-group electronics, batteries, consumables or speech recognition are needed, so pupils can reason in any home language. Water is the only reagent, and evaporation kinetics is the clock.

## Background & Prior Work
Ambient orchestration tools make group status visible but need powered hardware and manual input. Lantern (Alavi & Dillenbourg) puts a lamp on each table that shows the current exercise, time spent and help calls. Camera-polled paper cards (Cross, Cutrell & Thies' qCards; University of Cape Town poll sheets) capture only an instantaneous answer per pupil, with no history. Audio analytics fail on low-resource and unwritten languages and cost a device per group.

Hydrochromic "water-reveal" coatings are established (consumer water-drawing mats; Okawa US 4,810,562). Their drying has been used as a single self-expiring status signal (US 11,615,694), and retention time has been treated as tunable (US 10,156,043). Evaporative elapsed-time indicators with microporous opacifying layers also exist (Nichols US 4,629,330, seen only as a citation in the search results). None of these time-stamps user-written marks individually. None normalises for microclimate with a co-located reference, and none reconstructs multi-group learning timelines from one image.

## Competitive Landscape & Strategic Edge
Classroom-response vendors (Plickers-type cards, clickers) and learning-analytics research (sociometric badges, multimodal dashboards) assume either one device per group or a single-instant poll. Low-income systems rely on mini-chalkboards and "show-me" routines, which carry no time information. The blind spot is the assumption that temporal data requires electronics. A work surface whose marks decay at a known, ratio-coded rate is a passive data logger, so sparse sampling by one camera, or by eye, suffices. The edge is cost (cents of coating per cell), no power, no e-waste, and language independence. The slate reads the task trace, not speech, so home-language talk no longer has to be policed.

## Core Concept
**Slate construction (existing materials only).** The substrate is A2 (420 × 594 mm) recycled greyboard or corrugated polypropylene carrying a dark waterborne-acrylic colour layer. Over it is screen-printed a commercial hydrochromic white ink: a microporous low-refractive-index silica pigment in an acrylic binder, opaque when the pores hold air and transparent when they hold water. Three capacity tiers are produced by coat weight, optionally with a dyed blotting-tissue reservoir beneath the coat. Nominal water capacities are W1 ≈ 8, W2 ≈ 24 and W3 ≈ 72 g/m² (design range ±30%). The governing parameter is the 1:3:9 ratio, not the absolute values. Cells are isolated by 3 mm hydrophobic barrier lines (wax or acrylic varnish, as in wax-patterned paper microfluidics) to block lateral wicking. Each slate also carries a printed ArUco-type fiducial for group identity and two permanent lacquered reference patches matched to the "fully dry" and "fully wet" appearance.

**Evaporative age code.** During constant-rate drying, a saturated cell of capacity W_i clears after τ_i = W_i / E. Here E is the local evaporation flux, E = h_m·(ρ_sat(T_surface) − ρ_ambient). All cells on one slate share E, so τ1:τ2:τ3 = 1:3:9 regardless of weather. A commit mark is one dauber stroke across a triplet of adjacent sub-cells (each 30 × 40 mm; tiers 1, 2, 3). Read as wet (1) or dry (0), the triplet evolves through four states:
- 111: age below τ1.
- 011: age between τ1 and 3τ1.
- 001: age between 3τ1 and 9τ1.
- 000: age above 9τ1.

Any other pattern (for example 101) is physically impossible under monotone drying. It is flagged as re-wetting, under-filling or tampering, which gives a built-in validity check. The residual contrast of the sub-cell currently in transition refines the estimate within a bin.

**Pace strip (microclimate normalisation).** Each slate has a five-step strip with capacities W1 × {1, 2, 3, 6, 9}. All groups swipe it at the teacher's start signal, and the phone records T0. At frame time T, if step j is the last to have cleared, then W_j/(T − T0) ≤ E_g < W_{j+1}/(T − T0). This yields τ1,g in minutes for that desk's own sun, breeze and humidity. Ages in τ1 units are converted to minutes per group. No temperature or humidity sensor is required.

**Layout and protocol.** The slate has three zones.
1. *Work zone* (about 300 × 400 mm, tier 1). Pupils do sums and diagrams with a wet fingertip or sponge dauber. Its wet-area fraction λ is an unforced measure of activity over the last τ1 or so (estimated at about 4 min for nominal E).
2. *Checkpoint ladder.* This has K = 4–6 rows. Each row has four shape-labelled option cells (tier 3) and one commit triplet. The teacher writes the checkpoint questions on the chalkboard, and the group wets one option and strokes the triplet.
3. *Pace strip and help cell.*

Every 3–5 minutes, a clap signal prompts scribes to raise their slates for about 3 seconds while the teacher photographs the room. Marks cannot be erased faster than they evaporate, so the slate is a tamper-evident log.

**Readout.** An offline Android app uses classical vision only. It detects fiducials, rectifies each slate by homography, and computes cell contrast c = (L_dry − L_cell)/(L_dry − L_wet) from the on-slate reference patches. This makes the reading illumination-invariant. A cell counts as wet if c > 0.5. Cells need at least 8 pixels across. A 12 MP camera with about 65° field of view resolves about 3.2 mm per pixel at 10 m, so one frame covers groups within 10 m. Larger halls need 2–4 frames from the aisle.

**Kinetic inference and triage.** For group g, k_g is the number of committed rows and a_g is the age of the newest commit. The class median dwell on checkpoint k, d̃_k, is obtained from differences between reconstructed commit times. The stall ratio is σ_g = a_g / d̃_(k_g+1), using the teacher's planned dwell if no group has yet passed that checkpoint. Groups are then classified:
- *Advancing*: σ < 1.5.
- *Grinding*: σ ≥ 1.5 and λ ≥ 0.1, meaning stuck but working.
- *Dormant*: σ ≥ 1.5 and λ < 0.1, meaning off-task or given up.
- *Divergent*: two or more consecutive commits off-key, or several options wet in one row.
- *Complete*: k = K.

Priority is P_g = n_g·σ_g·(1 − k_g/K)·w_state, where n_g is group size. The model borrows from reaction-progress kinetic analysis. The checkpoint with the largest d̃_k is the class's rate-determining step. If at least 40% of groups stall there, the app recommends one whole-class hint: the teacher acts as a catalyst lowering one barrier rather than a reagent consumed group by group. Complete groups are dispatched as "seed" tutors to the highest-P groups. Thresholds are starting values for field tuning. Output is a room map plus a spoken queue assembled from clips the teacher records once in the local language. With no phone, the triplets and work-zone wetness are readable by eye from several metres.

## Physics & Logical Feasibility
Indoor natural-convection mass-transfer coefficients of about 0.003–0.01 m/s and vapour-density differences of about 3–10 g/m³ give E ≈ 0.01–0.1 g/m²·s (estimate). At a nominal 0.03 g/m²·s, τ1, τ2 and τ3 come to roughly 4, 13 and 40 minutes. This is consistent with the 5–10 minute fade reported for consumer water-painting mats in ventilated rooms. The spread with humidity and airflow is several-fold, which is why absolute timing is delegated to the pace strip and age is encoded as a ratio. In the reservoir embodiment, the fine-pored coat stays saturated until the coarser reservoir empties, the standard capillary ordering in drying bilayers. That keeps wet/dry transitions sharp.

Assumptions:
- Daubers saturate all three sub-cells; excess drains when the slate is raised.
- A 16 µm tier-1 coat gives adequate hiding. If it does not, contrast thresholds replace full opacity.
- Loading errors of ±30% are tolerable because the age bins are logarithmic.

## Implementation Readiness & Key Constraints
- **Months 0–9:** screen-print coupons with commercial hydrochromic ink at three coat weights. Measure τ against gravimetric water loss across 20–40 °C and 20–90% relative humidity. Fix barrier widths and capacity ratios.
- **Months 9–18:** build the offline app with open-source fiducial libraries. Bench-test read accuracy against distance, glare and tilt.
- **Months 18–36:** co-design the routines with teachers in large classes, validate the classifier against human observers, and transfer manufacturing to regional screen printers.

Key constraints:
- **Coating abrasion.** Scratched spots stop revealing colour.
- **Mineral scale.** Water with 300 mg/L dissolved solids deposits about 0.9 g/m² per 100 full wettings (estimate). Slates need a periodic wipe with dilute vinegar or citric acid, or rainwater use.
- **Glare** on wet cells.
- **Routine discipline** for synchronised pace-strip wetting.

Programme cost is estimated in the low tens of millions of dollars, far below the ceiling.

## Utility & Purpose
One teacher facing 60–300 pupils gains a per-group picture every few minutes: who is progressing, who is working but blocked, who has disengaged, who is confidently wrong, and who can help others. It needs no electricity at the desks, no connectivity and no language technology. Group work becomes steerable and need not collapse into chanting. Pupils may reason in their home language, because only the task trace is read. Beneficiaries are overcrowded primary and secondary classrooms, refugee and multi-grade schools, adult-literacy circles and teacher-training colleges. Slates also replace chalk, paper and marker consumables with water.

## Potential Applications & Impact
Beyond schools, age-coded slates suit community health-worker training, agricultural extension groups, vocational workshops and large university tutorials. The reconstructed timelines, aggregated on the phone, give teachers and curriculum designers per-checkpoint dwell distributions. That is an empirical map of where a lesson's rate-determining step lies, obtainable today only with instrumented classrooms.

As an enabling technology, the triplet age code is a general, power-free way to time-stamp human-made marks. It could log step timing in checklists, kanban boards or field data collection where electronics are impractical. For learning analytics, it opens a "materials-first" branch in which temporal sensing is moved into the chemistry of the work surface. That lowers privacy exposure, since no audio or faces need be stored, and cuts electronic waste.

## Market/Adoption Feasibility (If Applicable)
Hydrochromic inks, greyboard and screen printing are commodity items. A slate is estimated at $2–5 at volume, and a 30-group classroom kit at under $150. Reader phones can be shared across classes. Slates survive many wet–dry cycles if kept from abrasion. Adoption builds on the familiar "show-me board" routine and adds one clap signal. Barriers are ministry procurement cycles, teacher-training time, water availability (a cup per group) and coating durability under rough handling. Regional printers can manufacture locally from open design files, avoiding single-vendor dependence.

## Risk & Counterarguments
- **Gaming.** Pupils may wet cells without thinking. Correctness checks and impossible-code flags limit this but do not eliminate it.
- **Coarse activity measure.** A dry work zone cannot separate off-task talk from quiet thinking. The classifier ranks where to look; it does not judge pupils.
- **Timing drift.** Extreme humidity may stretch τ1 beyond usefulness, and strong wind may shorten it. Climate-specific capacity sets may be required.
- **Readout errors.** Glare, occlusion and uneven dauber loading reduce accuracy.
- **Pedagogy.** Checkpoint structure favours tasks that decompose into discrete answers.
- **Ethics.** Images of children should be processed on-device and discarded, and group labels must not become public shaming.

## Open Questions & Future Research Directions
- How sharp is the wet/dry transition for each tier across climates, and what capacity ratio (1:3:9 or 1:2:4:8) optimises age resolution?
- How well do the stall ratio and wet-area fraction agree with trained observers' judgements of productive, stuck and off-task groups?
- Can per-member cells capture participation equity without burdensome routines?
- Do humectant-modified cells, as in water-writing-paper prior art, give climate-robust slow tiers?
- What is the coating lifetime under school water qualities and descaling?
- Could a bio-based binder and pigment make the slate fully compostable?
- Is naked-eye reading sufficient for phone-less use?

## Novelty Threshold Justification
**Medium Novelty.** The underlying physics is published: evaporative opacity change as a time indicator (Nichols US 4,629,330) and hydrochromic self-expiring status ([US 11,615,694](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11615694)). So is the pedagogical goal of showing teachers group status and time spent ([Lantern](https://www.researchgate.net/publication/260326168_An_Ambient_Awareness_Tool_for_Supporting_Supervised_Collaborative_Problem_Solving)). The searches found none of the following, which are the new elements:
1. A ratio-graded triplet that automatically time-stamps each user-written mark as a self-validating thermometer code.
2. A co-located multi-step pace strip that converts ratio ages to minutes per desk.
3. Single-frame reconstruction of many groups' checkpoint timelines.
4. A kinetic stall-ratio and liveness classifier with rate-determining-step triage.

Three searches cannot establish absence, so this is a provisional judgement.

## References & Prior Art Checks
Found by search:
- Alavi & Dillenbourg, "An Ambient Awareness Tool for Supporting Supervised Collaborative Problem Solving" (2012): [ResearchGate](https://www.researchgate.net/publication/260326168_An_Ambient_Awareness_Tool_for_Supporting_Supervised_Collaborative_Problem_Solving)
- Cross, Cutrell & Thies, "Low-cost Audience Polling Using Computer Vision", UIST 2012: [ACM](https://dl.acm.org/doi/10.1145/2380116.2380124)
- University of Cape Town poll sheets: [UCT archive](https://pubs.cs.uct.ac.za/id/eprint/925/)
- [US 11,615,694](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11615694), clean surface sensor indicator
- [US 10,156,043](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10156043), reusable water writing paper
- [US 6,452,873](https://patents.google.com/patent/US6452873), paper time indicator
- [US 8,997,682](https://patents.google.com/patent/US8997682B1/en), soil moisture indicator
- [US 9,235,194](https://patents.google.com/patent/US9235194B2/en), elapsed time indicator
- [Water-painting set buying guide](https://stationery.lazada.com.ph/selecting-magic-water-painting-sets-for-elementary-art-classes-ph/) (fade times)

From recall:
- Anastas & Warner, *Green Chemistry: Theory and Practice* (1998)
- Blackmond, "Reaction Progress Kinetic Analysis", Angew. Chem. Int. Ed. (2005)

**Prior art searched:**
1. "hydrochromic water-writing board classroom group work progress indicator marks fade evaporation elapsed time teacher monitoring". Used: US 11,615,694, US 10,156,043 and the water-painting buying guide. No classroom-monitoring use was found.
2. "patent elapsed time indicator evaporation hydrochromic layer graded thickness water becomes opaque when dry time since marking". Used: US 6,452,873 (which cites Nichols US 4,629,330 and Okawa US 4,810,562), US 8,997,682 and US 9,235,194. No graded-capacity mark-age code was found.
3. "Alavi Dillenbourg Lantern ambient awareness tool collaborative problem solving group status time spent; low-cost audience polling computer vision paper cards classroom". Used: the Lantern paper, the qCards paper and the UCT poll sheets.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/evaporative-age-coded-water-slates-for-single-frame-triage-of-peer-groups-in-large-classes)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-evaporative-age-coded-water-slates-for-single-frame-triage-of-peer-groups-in-large-classes)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-evaporative-age-coded-water-slates-for-single-frame-triage-of-peer-groups-in-large-classes)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Evaporative-Age-Coded-Water-Slates-for-Single-Frame-Triage-of-Peer-Groups-in-Large-Classes.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Evaporative-Age-Coded-Water-Slates-for-Single-Frame-Triage-of-Peer-Gro.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Evaporative-Age-Coded-Water-Slates-for-Single-Frame-Triage-of-Peer-G.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/E7G-dKLaSbIRq1qJNFSCHdz8AugGeKKqttwBdjAYLmM)
- [View Implementation Guide on Arweave](https://arweave.net/k1O0r6_F-KZdl1BPg7yPT80aT2LuLT8AT4l18f2mNHw)

**Suggested Citation:**
> Unpatentable.org (2026). *Evaporative Age-Coded Water Slates for Single-Frame Triage of Peer Groups in Large Classes.* Defensive Publication Series.
> https://unpatentable.org/innovation/evaporative-age-coded-water-slates-for-single-frame-triage-of-peer-groups-in-large-classes

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Collaborative Learning",
  "published": "2026-11-28",
  "arweave_main_tx": "E7G-dKLaSbIRq1qJNFSCHdz8AugGeKKqttwBdjAYLmM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "k1O0r6_F-KZdl1BPg7yPT80aT2LuLT8AT4l18f2mNHw",
  "value_unlocked": "$30B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
