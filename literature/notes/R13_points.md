# R13: Tonezzer et al. (2024), Nanomaterials 14:2052

DOI: 10.3390/nano14242052
Status: read (pp. 1 to 12). Uploaded PDF contains duplicated 2025 draft pages; cite the 2024 version only.

## Points for BreathSense
- Thermal electronic nose: one metal-oxide sensor run at 300 to 500 °C (50 °C steps) gives a response "fingerprint" per gas, then classified by LDA or SVM (pp. 3 to 8).
- Best intrinsic selectivity (pr3, 3 wt% Au, 1.63 acetone over ethanol) did not give the best e-nose; pr4 (4 wt% Au) gave 100% SVM classification and about 16% concentration error (pp. 5, 9 to 10).
- Gas range tested: 2.5 to 100 ppm of acetone, ethanol and toluene (p. 3). Breath-relevant levels are hundreds of ppb (p. 2), so this range does not cover breath.
- Only single gases were tested; humidity and mixtures were not reported.
- The sensor needs heating to 300 to 500 °C, which the ESP32 cannot do alone. The BME688 has a programmable heater, so a similar temperature-cycling test is possible with it, but check its datasheet first.

## Open questions
- Does the fingerprint hold at breath-level concentrations and under humidity?
- How many samples per gas were used, and is 100% accuracy reliable on that test set?
