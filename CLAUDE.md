# Altimeter Paper

Paper analyzing wave-driven bed level change at event-to-seasonal timescales using co-located PUV + altimeter/echosounder measurements at three San Diego County sites.

## Conventions

- `paper/methods.tex` is the source-of-truth for methodology
- Processing pipeline code lives in a separate repo: `Altimeter_Pipeline/` (GitHub: holdenlesliebole/Altimeter_Pipeline)
- PUV processing code in: `PUV_Pipeline/` (GitHub: holdenlesliebole/Nortek_Vector_PUV_Pipeline)
- Beach survey data accessed via CPG toolbox (`toolbox/`)
- Figures use timestamped naming: `{name}_{YYYYMMDD_HHMMSS}.{ext}` with `latest.pdf` symlinks
- Don't speculate when you can verify — read the data

## Key data products

- Altimeter/echosounder burst-averaged bed level (L3): `Altimeter_Pipeline/outputs/all/`
- PUV wave statistics (L2): `PUV_Pipeline/outputs/L2/`
- Beach survey profiles: `/Volumes/group/MOPS/M#####SM.mat`
- Chained cross-deployment time series: via `chain_deployments.m`

## Sites

- SIO Pier MOP511 6m: altimeter only, 2-year continuous record (Apr 2024 - Mar 2026)
- Torrey Pines MOP586 5/7/10/15m: altimeters + echosounders (Nov 2023 - Jun 2025)
- Solana Beach MOP654 7m: echosounder only (Nov 2024 - Feb 2026)
