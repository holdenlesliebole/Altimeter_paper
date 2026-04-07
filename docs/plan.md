# Altimeter Paper — Project Plan

## Working Title

"Wave-driven bed level change across the inner shelf: Observations from co-located acoustic altimeters, echosounders, and velocity profilers"

Alternative framing (if this becomes the equilibrium model paper):
"Why beach equilibrium models fail: Direct observations of depth-resolved bed level response to wave forcing"

## Motivation

We have a unique dataset: 2+ years of continuous bed level measurements at multiple cross-shore locations (5-15m depth) paired with co-located PUV wave measurements. This enables direct observation of:
- How individual storms drive bed level change (accretion at depth from offshore sand transport)
- Seasonal morphological cycles and their wave forcing
- Depth-dependent thresholds for sediment mobilization
- The relationship between wave energy flux and bed level change rate

No previous study has had this combination of temporal resolution (burst-averaged, ~17 min), spatial coverage (4 cross-shore depths at Torrey Pines), deployment duration (2 years at SIO), and independent survey validation.

### Connection to equilibrium beach models

Classic beach change models (Dean 1991, Yates et al. 2009, Ludka et al. 2015) predict shoreline or beach width change using an equilibrium concept: the beach evolves toward a wave-determined equilibrium state, with the rate of change proportional to the disequilibrium (deviation from equilibrium). These models:

- **Assume a single "beach state" variable** (shoreline position or beach width) that responds to bulk wave parameters (Hs, Tp, or the Dean Omega parameter Hs/wsT)
- **Do not resolve the cross-shore profile** — they treat the beach as a 1D system
- **Parameterize sediment transport** rather than measuring it directly
- **Use subaerial beach width** as the response variable, not the subaqueous profile where the sand actually moves

Our data can directly test these assumptions:

1. **Is the response really equilibrium-like?** If dz/dt = f(z - z_eq), the bed level should relax exponentially toward an equilibrium after perturbation. We can test this by examining post-storm recovery at each depth.

2. **Does a single wave parameter (Hs or Omega) predict dz/dt?** Or do you need the full velocity spectrum (skewness, asymmetry, orbital velocity) that only PUV provides? If the full spectrum matters, equilibrium models that use only Hs are fundamentally underspecified.

3. **Is the response depth-independent?** Equilibrium models implicitly assume the entire profile responds as a unit. Our multi-depth Torrey Pines data can test whether 5m, 10m, and 15m respond with the same timescale and sensitivity, or whether there's a depth-dependent lag/amplitude structure.

4. **What actually controls the cross-shore sand exchange?** Storms erode the upper beach and deposit sand at depth (we observed +700mm at 5m during Dec 28, 2023). Equilibrium models predict this as a single "erosive" event. In reality, it's a depth-dependent redistribution with accretion at depth and erosion above sea level — the cross-shore sediment budget sums to approximately zero.

This paper could provide the first direct, in-situ evidence for why equilibrium models fail (or where they succeed) by comparing the measured depth-resolved response against the predictions of Dean/Yates/Ludka models forced with the same wave data.

### Connection to PUV/MOP paper

The PUV paper (in progress) establishes the wave measurement methodology and validates PUV-derived wave parameters against the MOP spectral wave model. Key findings relevant here:
- PUV provides accurate Hs, Tp, direction, and bed orbital velocity at instrument depth
- MOP systematically broadens spectral peaks during propagation (~5-10% Hs bias)
- SIO Pier has canyon-focused wave amplification (29-36%) not captured by MOP
- Velocity moment statistics (skewness, asymmetry) from PUV are the physically relevant forcing for sediment transport — these are not available from MOP

The altimeter paper uses the validated PUV wave products as the forcing variable, and the altimeter/echosounder bed level as the response. Together, the two papers tell a complete story: paper 1 establishes the wave observations, paper 2 uses them to understand morphological response.

## Key Scientific Questions

1. **What are the initiation-of-motion thresholds at each depth?** Correlate burst-averaged dz/dt with PUV-derived bed shear stress (tau_b) to find the critical Shields parameter. Does it vary with depth? With grain size?

2. **What controls the rate of bed level change?** Is dz/dt proportional to excess shear stress (tau - tau_cr)? To energy flux? To the Dean Omega parameter? What's the functional relationship?

3. **How do storms drive cross-shore sediment redistribution?** The Dec 28, 2023 storm deposited ~700mm of sand at 5m depth (accretion) while eroding the subaerial beach. How does this deposit evolve over the subsequent months? At what rate does the storm bar migrate back onshore?

4. **What is the seasonal morphological cycle at depth?** SIO shows ~200mm seasonal amplitude. Is it in phase with the subaerial beach cycle? What's the lag? Is there a depth-dependent phase shift across the Torrey Pines transect?

5. **Can we build a predictive model of bed level change from wave forcing?** Using the PUV + altimeter paired observations as training data, can we develop empirical or physics-based models that predict dz/dt from wave parameters? This feeds into the seabed reconstruction interpolant (see below).

## Analysis Phases

### Phase 1: Pipeline Development — COMPLETE
- Altimeter/echosounder reading, QC, burst averaging
- Phase-space despiking (Goring & Nikora 2002)
- Two-level despike: per-ping + iterative burst-level
- Survey validation (RMSE = 22mm within deployment)
- Cross-deployment baseline anchoring
- All code in `Altimeter_Pipeline/` repo

### Phase 2: PUV Correlation — NEXT
- Merge burst-averaged bed level with PUV L2 wave statistics
- Both at ~17-min resolution, co-located
- Key variables to correlate: dz/dt vs Hs, Tp, Ub, tau_b, Ef, Omega
- Sites: SIO (MOP511, continuous), TP (MOP586, multi-depth)
- Deliverable: merged L4 product with bed level + wave stats per burst

### Phase 3: Transport Threshold Analysis
- Identify critical shear stress for bed mobilization at each depth
- Shields parameter estimation using PUV-derived tau_b and dz/dt onset
- Grain size from lab analysis (laser diffraction) of sediment samples
- Compare against Soulsby (1997) threshold curves
- Cross-shore variability of thresholds

### Phase 4: Storm Event Analysis
- Dec 28, 2023: major storm, all sites affected, TP 5m captured 700mm accretion
- Dec 22, 2024: bent Solana pipe, erosion at SIO
- Quantify event-scale morphological response across depths
- Recovery timescales: how long does the storm deposit persist?
- Role of wave groups vs mean conditions

### Phase 5: Seasonal Cycle & Long-Term Trends
- SIO 2-year record: decompose into seasonal + residual
- Cross-shore structure: depth-dependent amplitude and phase at TP
- Compare with subaerial beach width from survey data
- Sediment budget: does the cross-shore sum to zero?

### Phase 6: Seabed Reconstruction & Modeling (Paper 3 territory)
- Merge instrument time series with periodic survey profiles
- Interpolated time-varying seabed surface
- Gap filling with increasing sophistication:
  - Temporal interpolation with quality-weighted fusion
  - Equilibrium profile model forced by PUV wave data
  - ML approaches (profile prediction from forcing + boundaries)
- Keep instrument and survey data as independent layers with uncertainties
- Design note: corrupted periods (e.g., TP 5m Apr 2024) automatically downweighted by their high IQR

## Data Inventory

### Instruments
| Site | MOP | Depth | Type | Period | PUV co-located? |
|------|-----|-------|------|--------|-----------------|
| SIO Pier | 511 | 6m | AA400 altimeter | Apr 2024 - Mar 2026 | Yes |
| Torrey Pines | 586 | 5m | AA400 → EA400 | Nov 2023 - Jun 2025 | Yes |
| Torrey Pines | 586 | 7m | AA400 → EA400 | Nov 2023 - Feb 2025 | Yes |
| Torrey Pines | 586 | 10m | AA400 | Nov 2023 - Jun 2025 | Yes |
| Torrey Pines | 586 | 15m | AA400 | Nov 2023 - Jun 2025 | Yes |
| Solana Beach | 654 | 7m | EA400 echosounder | Nov 2024 - Feb 2026 | Yes |

### Survey validation
| Site | Surveys at depth | RMSE (within deployment) | Notes |
|------|-----------------|--------------------------|-------|
| Torrey Pines 10m | 9 | 61 mm | Best validation site |
| Solana Beach 7m | 27 | 22 mm (within), 92 mm (cross-dep) | Pipe relocation between deployments |
| Torrey Pines 5m | 11 | Poor in Apr 2024 (firmware) | Good elsewhere |
| SIO Pier | 0 | N/A | No subaqueous surveys (permit restrictions) |

## Key References

### Instrumentation & QC
- Goring & Nikora (2002) — phase-space threshold despiking
- Gallagher, Elgar, Guza (1998) — Duck94 altimeter observations of bar migration

### Sediment transport physics
- Soulsby (1997) — sediment transport thresholds, Shields parameter
- Hoefel & Elgar (2003) — wave velocity moments and bar migration
- van der Werf et al. (2009) — sand transport over ripples
- Hurther et al. (2011) — ACVP for combined velocity + concentration profiling

### Beach equilibrium models (targets for critique)
- Dean (1973, 1991) — equilibrium beach profiles and Omega parameter
- Yates et al. (2009) — equilibrium shoreline model calibrated at Torrey Pines
- Ludka et al. (2015, 2019) — long-term beach equilibrium at Torrey Pines with nourishment
- Davidson et al. (2013) — ShoreFor equilibrium model

### Cross-shore morphology
- Ruessink et al. (2007) — cross-shore sandbar modeling
- Plant et al. (1999) — sandbar variability, Duck94
- Thornton et al. (1996) — Duck94 morphology observations
