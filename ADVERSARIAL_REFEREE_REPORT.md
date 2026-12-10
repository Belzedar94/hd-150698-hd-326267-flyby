# Independent Adversarial Refereeing Report — HD 150698 & HD 326267 (`-198 kyr` Stellar Flyby)

**Author:** David Jiménez Alba (`@noemascope` / `@Belzedar94`)  
**Date:** 2026-12-10  
**Offline verifier:** `python3 scripts/reproduce_all_numbers.py`

| Check | Hypothesis Tested | Result | Quantitative Proof |
|---|---|---|---|
| **F1** | Does Gaia DR4 6D astrometry independently confirm the flyby? | **PASS** | Direct 6D back-integration from `gaiadr4.gaia_source` yields `d_now = 14.590 pc`, `v_rel = 71.89 km/s`, nominal closest approach **`t = -198.43 kyr`** at **`d_min = 0.0357 pc` (`7,369 AU`)**. Both A and C have clean astrometry (`RUWE = 0.986, 1.023`). |
| **F2** | How sensitive is `d_min` to RV zero-points & inner binary motion? | **QUANTIFIED** | Across 7 Monte Carlo scenarios (12,000 draws each, varying ground/Gaia RVs, gravitational+convective shifts, `0.2–0.5 km/s` jitter, and bound A–B motion), the epoch stays rock-solid (**`197.7–198.1 kyr`**) while median `d_min` spans **`0.049–0.175 pc`** (`10,100–36,100 AU`). |
| **F3** | Does mutual gravity / galactic tide invalidate the fast propagator? | **PASS** | Full 3-body `DOP853` integration across 45 configurations agrees with the fast propagator to **`<= 2.86 AU`** (`<= 0.49 AU` for A–C!). |
| **F4** | What about HD 150698's wide M6 companion B? | **OPEN & FLAG** | Separated by `1,251.5 AU` projected, moving outward at `1.510 km/s` (needing `>1.61 M_sun` to be bound). Its unseen RV is the dominant uncertainty in A's exact center-of-mass velocity; a `<0.1 km/s` RV measurement of B resolves it. |
