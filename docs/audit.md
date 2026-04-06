# Altimeter Paper — Audit & Open Issues

## Data Issues

1. **TP 5m April 2024 firmware corruption** — firmware Error-3 overwrote ~30% of bursts. Phase-space despike catches most, but survey validation shows ~700mm discrepancy in this period. Do not force-align to surveys; let uncertainty metadata propagate to downstream models.

2. **Solana Beach pipe relocation** — echosounder pipe was physically re-jetted multiple times (Feb 2025, Mar 2026). Cross-deployment survey anchoring has spatial aliasing because the sensor measures a different bed point after each re-jetting. Within-deployment validation is good (22mm RMSE).

3. **SIO echosounder .log files** — the text-format echosounder reader is too slow for multi-GB files (hours per file). SIO echosounder data is not processed. Altimeter data is the primary bed level measurement at SIO. Fix if cross-instrument validation is needed.

4. **No surveys at SIO** — permit restrictions prevent subaqueous surveys at SIO Pier. Absolute elevation relies on known sensor mount height (-4.96m NAVD88) from deployment notes.

## Methods Issues

5. **Backscatter SSC inversion ruled out** — EA400 450kHz backscatter shows no correlation with wave energy in the water column (energetic/calm ratio = 1.00). Not useful for quantitative sediment concentration. Documented in methods.

6. **PUV-altimeter time alignment** — both sample at 2 Hz in bursts, but burst timing is independent. Need to verify that the ~17-min averaging window is sufficient to smooth out any clock offset between instruments.

## Content Migration

7. **methods.tex** — adapt from `Altimeter_Pipeline/docs/methods_bed_level.tex` (processing-focused) to paper format (science-focused). Add study site descriptions, wave climate context, and sediment characteristics.

8. **Results from pipeline validation** — migrate validation summary table and survey comparison results from pipeline docs to paper results section.

## Figure Dependencies

9. **L4 merged product doesn't exist yet** — figures 6, 7, 8 require PUV correlation (Phase 2). Cannot generate until L4 merge function is built.

10. **Grain size data** — figure 7 (threshold analysis) requires lab-measured D50 from sediment samples. Status: samples collected but not yet analyzed?
