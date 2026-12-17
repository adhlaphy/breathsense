# R15: Day and Wilmer (2021), Computational design of MOF-based electronic noses for dilute gas species detection

Citation: Day, B. A.; Wilmer, C. E. Computational Design of MOF-Based Electronic Noses for Dilute Gas Species Detection: Application to Kidney Disease Detection. ACS Sens. 2021, 6, 4425-4434. DOI 10.1021/acssensors.1c01808 (taken from the paper's header; verify before citing).

Read: all 10 pages of the uploaded PDF, text only. Figures 1 to 7 were not reviewed.

## Main claims
- The authors design a five-element array of metal-organic frameworks (MOFs) for detecting ammonia, a biomarker of chronic kidney disease (p. 4426 to 4430).
- The work is a simulation. No real breath was measured (p. 4428).
- The simulated breath had 50 healthy and 50 diseased samples, with CO2 at 2 to 5%, argon at 0.6 to 1.2% and the rest nitrogen and oxygen. Water vapour was left out (p. 4428).
- Healthy and diseased ammonia levels (0.49 and 3.32 ppm) come from Bevc et al., a clinical study (p. 4428).
- The array was accurate enough to separate healthy from diseased samples in simulation. Arrays of one or two sensors did poorly (p. 4430 to 4431).
- Sensor noise was set at 10 mg/g, the detection method checks convergence, and the authors note that algorithm settings change accuracy (p. 4429 to 4431).

## Points from the introduction (p. 4425)
- Breath levels move with ambient air, diet, exercise, smoking, the part of breath sampled and the sampling method.
- Some breath compounds may only reflect the surrounding air, so they may not be biomarkers at all.

## Relevance to BreathSense
- **Confounders.** Record room air, time since eating, and sampling method with every reading.
- **Humidity.** The authors removed water from their simulated samples. Their conclusions list humidity as an open problem, which supports keeping humidity correction in your Phase 1 plan.
- **Array approach.** Several different sensors read together, then a model sorts the signal. The BME688 can do the same with its several gas-response readings, which is worth looking at in Phase 2.

## Limits
- Simulated data only. The sensors are surface acoustic wave devices with MOF coatings, not metal oxide sensors like yours.
- Water and most other breath compounds were excluded.
- Force field accuracy is uncertain, as the authors say.

## Open questions
- What does a simulated array predict for acetone specifically? The paper doesn't test acetone.
- Does the BME688's heater-cycling mode give a usable array signal? Check the datasheet.
