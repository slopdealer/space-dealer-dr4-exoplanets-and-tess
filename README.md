# Space Dealer Study AS-034: All-Sky Audit of Gaia DR4 Exoplanet Candidates, Live NASA TESS Transit Stress-Testing, and Twelve Verified Uncatalogued Giant Planets

**Author:** Sean Russell (Space Dealer, Slop Dealer Research Institute, Perth, WA, Australia)
**Release Date:** 2026-12-07
**Paper URL:** https://slopdealer.com/research/papers/as-034/
**License:** MIT

> **Literature update (9 December 2026).** Prior designations are credited for 6 catalogued objects. See the [notice at the end of this file](#literature-update-9-december-2026) and `tables/prior_identifications_20261209.csv`. The text, tables and figures of this release are otherwise unchanged, and the archived Zenodo record predates this notice.

## Overview

This open-data archive accompanies Space Dealer Astronomy Study **AS-034**. We conduct a complete all-sky statistical reality check of all `9,595` rows (`9,581` unique stars) in `gaiadr4.gaia_exoplanet_candidates`, stress-test bright uncatalogued dwarf `Gaia-TROI` transit candidates and double-orbit candidate `Gaia-ASOI-07986` directly against live multi-sector NASA TESS light curves (`SPOC`, `TESS-SPOC`, and `QLP`), and curate `142` clean bright uncatalogued cold Jupiters topped by **12 visually and live-TESS-verified uncatalogued giant planets**.

### Key Results

1. **78.9% Stellar-Mass Upper-Bound Trap and Catalog Systematics (`9,595` Rows):** Across `7,378` candidates carrying primary `nss_masses` upper limits, `5,821 / 7,378` (`78.90%`) allow luminous stellar companions (`m2_upper > 80 M_Jup`; `5,819` lack finite `m_2`). Pure `origin = 'PDark'` entries (`161` rows, all `OrbitalAlternative`) show median significance `2.21`, `55.90%` (`90/161`) high eccentricities (`e > 0.7`), and stellar masses (`1` explicit `m_2 = 154.83 M_Jup`, `28` `m2_upper` median `584.9 M_Jup`). Astrometric orbits pile up at `P = 1,000-2,000 d` (`63.02%`, `4,676/7,420`), `1,316` rows have `ipd_gof_harmonic_amplitude > 0.1`, and `1,783` rows have `gaia_source.parallax IS NULL`.
2. **Live NASA TESS Stress Test of Bright `Gaia-TROI` Transits and `Gaia-ASOI-07986`:** Live multi-sector NASA TESS photometry proves that **`5 / 6` (`83.3%`)** of the initial brightest uncatalogued dwarf `Gaia-TROI` candidates (`6 / 10 = 60.0%` in our expanded ten-star stress test) are dead-flat false alarms (`396-804 ppm` 30-min MAD vs `7,493-13,403 ppm` claimed), driven predominantly by sub-2" visual companions (`optical_pair` / `gaia_source_environment`) and elevated `ipd_gof_harmonic_amplitude`. Among the `4` genuine TESS transits detected across the 10-target sample, **`3 / 4` (`75%`)** suffered severe Gaia DR4 period aliasing, led by the rescued `175.3 sigma` (`8,590 +/- 60 ppm`, `1.31 R_Jup`, `0.098"` S87 centroid) Hot Jupiter **`Gaia-TROI-01012`** (`TIC 34371411`, true 6.08-year period `3.8826530 +/- 0.0000035 d` across `18` transits in Sectors 6, 33, and 87 vs Gaia DR4's aliased `3.417051 d`). Simultaneously, TESS Sector 46 (`P_rot = 6.28 d`, `3.47%` spots, `20.9 sigma` flare) and `eROSITA eRASS1` (`L_X = 2.52e29 erg s^-1`) debunk double-orbit candidate **`Gaia-ASOI-07986`** as a tidally locked RS CVn active binary.
3. **142 Clean Uncatalogued Cold Jupiters and the Gold 12 Portfolio:** Led by the young (`~400-650 Myr`), `50.1 pc`, `eROSITA` X-ray (`L_X = 5.04e28 erg s^-1`), repeat-superflaring K4V host **`Gaia-ASOI-00314`** (`DR4 5184695339307290112`, `TIC 439874011`: edge-on `i = 87.77 +/- 2.70 deg`, `P = 924.65 d`, `e = 0.058`, `m_2 = 5.49 M_Jup`, `25.4 sigma`, `P_rot = 10.51 d`, twin superflares at `32.1 sigma` in S4 and `22.8 sigma` in S31), paired with ultra-quiet `G = 9.10` multi-body host `Gaia-ASOI-08072`, edge-on X-ray rotator `Gaia-ASOI-00173`, `39.9 sigma` flagship `Gaia-ASOI-00596`, 43-sector TESS CVZ host `Gaia-ASOI-00175`, six more verified isolated cold Jupiters, and rescued Hot Jupiter `Gaia-TROI-01012`.

## Package Contents

- `tables/gold12_dr4_uncatalogued_exoplanets.csv`: Complete 12-planet Gold catalog (astrometry, orbits, `nss_masses`, `nss_multiple_orbits`, Gaia RVS, `eRASS1`, isolation, cutouts, live TESS, literature novelty, and plain-English summaries).
- `tables/as034_clean_cold_jupiters_142.csv`: All `142` clean bright (`G <= 12.5`, `sig >= 10`) uncatalogued Gaia DR4 `ExoProba` cold Jupiters (`m_2 < 13 M_Jup`, `m2_upper < 20 M_Jup`).
- `tables/as034_catalog_audit_9595.csv`: Cohort-by-cohort statistical reality check of all `9,595` rows in `gaiadr4.gaia_exoplanet_candidates`.
- `tables/as034_tess_troi_stress_test.csv`: Live NASA TESS vetting ledger for `10` bright uncatalogued dwarf `Gaia-TROI` transits plus debunked RS CVn binary `Gaia-ASOI-07986`.
- `figures/fig1_dr4_exoplanet_catalog_audit_and_mass_period.png`: 300-DPI all-sky mass-vs-period map and contamination funnel.
- `figures/fig2_live_tess_superflare_and_troi_stress_test.png`: 300-DPI six-panel live NASA TESS verification gallery.
- `figures/gold12_exoplanet_cutout_sheet.png`: 300-DPI 12-panel `30" x 30"` optical sky cutout contact sheet (`LS-DR10` and `PS1-gri`, `min pixel_std = 36.7`).
- `verify_as034.py`: Standalone Python 3 standard-library verification suite (`16/16 PASS`).
- `manifest.json`: Byte-exact SHA-256 checksums for every file in the release.

## Local Verification

Requires only Python 3 standard library (zero third-party packages):

```bash
python verify_as034.py
```

## Literature update (9 December 2026)

An error was found in the automated SIMBAD lookup used across this programme: it could miss existing identifications. Every catalogue object from this study has now been re-checked against SIMBAD within 3 arcseconds. Of the 6 objects with a specific SIMBAD type or at least five references: **6** are catalogued objects for which this study reports a property not listed in SIMBAD; their status is unchanged and the prior designation is credited below. The text, tables and figures of this release are otherwise unchanged from the original publication. Machine-readable copy: `tables/prior_identifications_20261209.csv`. The corrected object catalogue is at https://slopdealer.com/research/catalog/.

| Gaia DR4 source ID | Name in this study | SIMBAD identifier | SIMBAD type | References | Status and note |
| --- | --- | --- | --- | --- | --- |
| `5053432480088544640` | Gaia-ASOI-08072 | HD 20776 | high proper-motion star | 32 | Status unchanged. |
| `5184695339307290112` | Gaia-ASOI-00314 | StKM 1-320 | high proper-motion star | 13 | Status unchanged. |
| `6452166164320196096` | Gaia-ASOI-00671 | HD 204786 | high proper-motion star | 12 | Status unchanged. |
| `5495210922073550080` | Gaia-ASOI-00175 | CD-57 1464 | high proper-motion star | 10 | Status unchanged. |
| `294955405879653120` | Gaia-ASOI-00451 | HD 7834 | star | 8 | Status unchanged. |
| `4846739618509783808` | Gaia-ASOI-00173 | UCAC2 12359997 | high proper-motion star | 6 | Status unchanged. |
