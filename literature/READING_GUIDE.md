# BreathSense Reading Guide (Gas Sensors and Breath Acetone)

Status key: read = pages covered in notes; not read = listed from the workbook, not yet opened. Titles and details marked "verify" must be checked against the paper before citing.

## Read first

| ID | Paper | Status | Why it matters for BreathSense | Read first |
|---|---|---|---|---|
| R1 | Shanmugasundaram, Munirathinam, Lee (2024), SnO2 nanostructure-based acetone sensors for breath analysis, Micro and Nano Systems Letters 12:3. DOI 10.1186/s40486-023-00196-5 | read (pp. 1 to 20) | Gives the 1.76 ppm (diabetic) vs under 0.8 ppm (healthy) acetone range, the SnO2 mechanism, and the humidity and selectivity limits. | Abstract, Table 1, humidity section (p. 5), limitations (pp. 15 to 16) |
| R7 | Righettoni, Tricoli, Pratsinis (2010), Si:WO3 sensors for highly selective detection of acetone for diabetes by breath analysis, Analytical Chemistry | not read | Shows a selective acetone sensor for diabetes breath work, which addresses the selectivity gap R1 names. | Abstract, method, selectivity results |
| R3 | Ochoa-Munoz et al. (2023), Metal oxide gas sensors to study acetone detection in diabetes: a review, Molecules 28:1150. DOI 10.3390/molecules28031150 | not read | A review of MOS acetone sensors for diabetes, useful for choosing a material for Phase 2. | Summary tables, sensor-material comparison |
| R6 | Barsan and Weimar (2001), Conduction model of metal oxide gas sensors, J. Electroceramics 7:143 to 167 | not read | The standard explanation of oxygen ionosorption and resistance change, which the Phase 2 analysis depends on. | Sections on oxygen adsorption and the conduction model |

## Read first (added)

| ID | Paper | Status | Why it matters for BreathSense | Read first |
|---|---|---|---|---|
| R13 | Tonezzer, Ueda, Torai, Fujita, Shimizu, Hyodo (2024), Effects of Au Addition on the Performance of Thermal Electronic Noses Based on Porous Cu2O–SnO2 Nanospheres, Nanomaterials 14:2052. DOI 10.3390/nano14242052 | read (pp. 1 to 12) | Shows a single sensor run at several temperatures can classify and estimate acetone, ethanol and toluene. Also shows the most selective material is not the best electronic nose. Gaps: tested at 2.5 to 100 ppm, not breath levels. | Abstract, Section 3 (Figures 4, 6 to 8), Conclusions |

## Read next

| ID | Paper | Status | Why it matters |
|---|---|---|---|
| R2 | Review of gas sensors for exhaled acetone detection (PMC6068483) | not read | Broad overview of sensor types for exhaled acetone. |
| R4 | Li, Zhang, Zhang (2020), Acetone sensors for non-invasive diagnosis of diabetes based on MOS materials, Chinese Physics B 29:090702 | not read | Concentrates on MOS sensors for diabetes diagnosis. |
| R5 | Yang, Gopal, Lkhagvaa, Choi (2021), Metal-oxide gas sensors for exhaled-breath analysis: a review, Meas. Sci. Technol. 32:102004 | not read | Covers breath-analysis sensing with metal oxides, including sampling issues. |
| R8 | Righettoni et al. (2012), Breath acetone monitoring by portable Si:WO3 gas sensors, Anal. Chim. Acta 738:69 to 75 | not read | A portable device, closer to what BreathSense aims to build. |
| R9 | Choi et al. (2013), Selective diagnosis of diabetes using Pt-functionalized WO3 hemitube networks, ACS Appl. Mater. Interfaces | not read | Selectivity through noble-metal functionalisation, which R1 suggests. |
| R10 | Liu et al. (2018), A highly sensitive and moisture-resistant gas sensor for diabetes diagnosis with Pt@In2O3 nanowires and a molecular sieve, NPG Asia Materials 10:293 to 308. DOI 10.1038/s41427-018-0029-2 | not read | Addresses humidity resistance directly, which matches the E4 humidity-correction plan. |
| R11 | Vergara et al. (2012), Chemical gas sensor drift compensation using classifier ensembles, Sensors and Actuators B 166-167:320 to 329 | not read | Drift compensation for the long-run sessions in Phase 2. |
| R12 | Fulfilling the promise of breathomics (PMC11544359) | not read | Breathomics context and reporting standards. |

## Cited in R1 (verify before adding)

- Ref 25: a Drmosh review of ZnO-based acetone sensors for breath analysis. The notes give the title and journal as Chem Asian J 2021, but check this against the reference list before citing.
- Ref 102: Righettoni et al. (2010), the Si:WO3 paper that matches R7.

## Next steps

1. Upload each paper you want highlighted. I'll mark the results, limitations, humidity and selectivity sections.
2. Log each paper in papers_read.csv with pages read and a notes file.
3. Start with R6 and R7, since they explain the mechanism and the selectivity gap that R1 raises.
