# Discovering the Lorenz equations from noisy data with SINDy

Course project (IWMS), Scientific Machine Learning — Ahmad Shah, variant 12 (σ = 14, ρ = 40, β = 3)

From 1000 measured samples of the Lorenz system

    dx/dt = σ(y − x),   dy/dt = x(ρ − z) − y,   dz/dt = xy − βz

SINDy (my own STLSQ) finds the equations as a sparse combination of 10 candidate terms [1, x, y, z, x², xy, xz, y², yz, z²]. I study what measurement noise does and use a bootstrap ensemble of 100 SINDy models to measure how sure the result is.

## Data
- initial state (−8, 8, 27), Δt = 0.01, t ∈ [0, 10) → 1000 samples, solve_ivp (rtol = atol = 1e-10)
- noise: x + η·std(x)·ξ with η = 0.01, 0.05, 0.10 (seed 0)
- split for the baseline comparison: first 700 samples train, next 150 validation, last 150 test

## Main results
- clean data: all 7 true terms found, no extra terms, coefficient error E = 1.28 %
- noise η = 0.10: Savitzky–Golay smoothing (window 15) brings E from 11.12 % (finite differences) to 5.79 % and keeps all true terms
- bootstrap ensemble (B = 100): the 7 true terms are kept in 100 % of the models (−y in dy/dt: 81 %); 6 of 7 true coefficients lie in their 95 % intervals

| test part (last 150 samples) | terms | E | false terms | missing terms | test derivative error |
|---|---|---|---|---|---|
| clean, SINDy | 7 | 1.24 % | 0 | 0 | 0.0061 |
| clean, baseline (plain least squares) | 30 | 12.29 % | 23 | 0 | 0.0075 |
| η = 0.10, SINDy | 9 | 8.01 % | 3 | 1 | 0.0781 |
| η = 0.10, baseline (plain least squares) | 30 | 29.99 % | 23 | 0 | 0.0770 |

![SINDy vs baseline](figures/fig_sindy_vs_baseline.png)

## How to run

    pip install -r requirements.txt
    jupyter nbconvert --to notebook --execute IWMS_SINDy_variant12.ipynb
    jupyter nbconvert --to notebook --execute PC14_split_and_baseline.ipynb

or open a notebook and press **Run All**. All seeds are fixed (noise 0, bootstrap 1), so the numbers above are reproduced exactly.

## Files
- `IWMS_SINDy_variant12.ipynb` — clean-data recovery, noise study, bootstrap ensemble (already executed)
- `PC14_split_and_baseline.ipynb` — train / validation / test split and the plain least-squares baseline (already executed)
- `sindy_iwms_results.json`, `split_baseline_results.json` — all numbers
- `figures/` — derivative estimates, inclusion-probability heat map, SINDy vs baseline
