# Learning the solution operator of the viscous Burgers equation

Course project (IWMS 2), Scientific Machine Learning — Ahmad Shah

I learn the map from an initial condition u0(x) to the solution u(x, T=1) of the viscous Burgers equation

    u_t + u u_x = nu u_xx,   nu = 0.01,   x in [0, 1) periodic,   T = 1

and compare two neural operators (FNO, DeepONet) with two simple baselines (linear ridge regression and a plain MLP).

## Data
- 1200 random smooth periodic initial conditions (seed 2026), solved with a pseudo-spectral solver (2/3 dealiasing, RK4 with integrating factor, dt = 1e-3) on 256 points
- split: 800 train / 200 validation / 200 test
- training grid: 64 points (every 4th point); the 256-point data are used for the resolution test

## Results (test relative L2 error, mean of 3 seeds)

| model | parameters | test rel. L2 | on 256 points |
|---|---|---|---|
| Linear (ridge) | 4,160 | 0.506 | not possible |
| MLP | 98,880 | 0.0616 | not possible |
| DeepONet | 58,241 | 0.1611 | 0.1611 |
| **FNO** | 74,209 | **0.0072** | **0.0072** |

Also in the notebook: data efficiency (100–800 training samples) and two out-of-distribution test sets (rougher initial conditions, amplitude 1.5).

![model comparison](figures/proj_fig1_model_comparison.png)

## How to run

    pip install -r requirements.txt
    jupyter nbconvert --to notebook --execute burgers_operator_project.ipynb

or open the notebook and press **Run All** (about 10–15 min on a laptop CPU).
For a quick check (about 1 min, tiny settings) set the environment variable `QUICK=1` before running.

All seeds are fixed (data 2026, models 0, 1, 2), so the numbers above are reproduced exactly. The notebook saves all numbers to `project_results.json`.

## Files
- `burgers_operator_project.ipynb` — the whole project, from data generation to every number and figure (already executed)
- `project_results.json` — all numbers of the report
- `figures/` — the three figures used in the report and the slides
