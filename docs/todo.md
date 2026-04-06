# Altimeter Paper — TODO

## Phase 2: PUV Correlation (NEXT)

- [ ] Build L4 merge function: match burst-averaged bed level timestamps to PUV L2 segments
- [ ] Start with SIO (continuous PUV + altimeter, same site)
- [ ] Merge for TP (multiple depths, may need to match PUV by depth)
- [ ] Compute derived quantities: dz/dt vs tau_b, dz/dt vs Ef, dz/dt vs Ub
- [ ] Scatter plots and correlations for each site/depth
- [ ] Identify threshold: at what tau_b does |dz/dt| consistently become non-zero?

## Phase 3: Transport Thresholds

- [ ] Obtain grain size data from lab sediment analysis (laser diffraction)
- [ ] Compute Shields parameter from PUV tau_b and grain size
- [ ] Compare observed thresholds with Soulsby (1997) curves
- [ ] Cross-shore variability analysis (TP 5/7/10/15m)

## Phase 4: Storm Events

- [ ] Dec 28, 2023 case study (TP 5m: 700mm accretion, TP 7m: response visible)
- [ ] Dec 22, 2024 case study (SIO erosion, Solana pipe bent)
- [ ] Recovery timescale quantification: fit exponential decay to post-storm relaxation
- [ ] Correlate with PUV wave statistics during and after event

## Phase 5: Seasonal Cycle

- [ ] Decompose SIO 2-year record: seasonal harmonic fit
- [ ] Compare amplitude and phase with subaerial beach width from surveys
- [ ] TP cross-shore depth-dependent amplitude (if enough data)

## Phase 6: Seabed Reconstruction (Paper 3)

- [ ] Define interpolant framework: quality-weighted fusion of instruments + surveys
- [ ] Prototype with SIO (simplest: 1 instrument, sequential anchoring)
- [ ] Extend to TP (multi-depth, survey-anchored)
- [ ] Gap-filling model development

## Figures (planned)

1. **Site map** — three sites with instrument positions and MOP transects
2. **Instrument overview** — photos/schematics of AA400 and EA400, deployment setup
3. **QC diagnostic** — raw vs despiked vs burst-averaged for a representative deployment
4. **SIO 2-year bed level** — chained time series with seasonal cycle fit
5. **TP cross-shore transect** — 4-panel bed level at 5/7/10/15m with survey markers
6. **Storm event** — Dec 28, 2023 bed level response at TP with PUV Hs and Ef
7. **dz/dt vs tau_b** — threshold identification scatter plot
8. **Transport rate** — dz/dt vs excess shear stress or energy flux
9. **Seasonal morphology** — SIO bed level vs subaerial beach width
10. **Survey validation** — scatter plot of Δz instrument vs Δz survey

## Writing

- [ ] Introduction: motivation, gap in literature, study objectives
- [ ] Methods: adapt from Altimeter_Pipeline/docs/methods_bed_level.tex
- [ ] Results: organized by phase (threshold → events → seasonal)
- [ ] Discussion: implications for morphological modeling, comparison with Duck/SandyDuck
- [ ] Conclusions
