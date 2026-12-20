Authors: Vedika Agrawal, Elizabeth Udovich, & Grace Markus

# The Rise and Fall of Tesla's Dominance

DATA 375 (Introduction to Statistical Computing) final project: a Bayesian changepoint model of Tesla's share of electric vehicles registered in Washington State.

## Question

When did Tesla's share of Washington's registered electric vehicles start to decline, how fast is it declining, and how confident can we be that the decline is real rather than year-to-year noise?

## Data

[Electric Vehicle Population Data](https://catalog.data.gov/dataset/electric-vehicle-population-data) from the Washington State Department of Licensing, via data.gov. Each row is one battery-electric or plug-in hybrid vehicle currently registered in Washington.

Cleaning steps: remove duplicate vehicle IDs, keep Washington registrations only, standardize make names, and keep model years 2012–2025.

## Methods

1. **Exploratory analysis:** Tesla's share by model year, and which manufacturers gained the share Tesla lost.
2. **Newton–Raphson:** maximum-likelihood estimate of the yearly decline rate under a binomial model with exponential decay (2020 onward).
3. **Parametric bootstrap:** how often a drop as large as 2020 → 2025 appears under a single smooth trend with no changepoint.
4. **Bayesian changepoint model (Stan):** a beta-binomial model whose slope on the log-odds scale changes at a changepoint year. The discrete changepoint is marginalized out so Hamiltonian Monte Carlo can sample the model, and its posterior is recovered afterward.
5. **Validation:** refit the model to simulated data with a known changepoint to check that it recovers the true values.

## Files

All project files are in [`upload/`](upload/):

| File | Description |
| --- | --- |
| `Final_Project_Tesla_Changepoint.qmd` | Quarto source with all code and write-up |
| `Final_Project_Tesla_Changepoint.pdf` | Rendered report |
| `data.csv` | Raw EV registration data (~82 MB) |
| `ev_make_year_counts.csv` | Vehicle counts by model year and make, produced from `data.csv` |
| `375 Final Presentation.pptx` | Presentation slides |
| `375_final_presentation_video.mp4` | Recorded presentation |

## How to run

1. Install R packages: `install.packages(c("tidyverse", "rstan"))` (rstan 2.26 or newer).
2. Open `upload/Final_Project_Tesla_Changepoint.qmd` and render it (from the `upload/` folder, so it can find `data.csv`). If `data.csv` is missing, it falls back to `ev_make_year_counts.csv`.
3. Compiling the Stan model takes 1–2 minutes the first time. The top of the `.qmd` has troubleshooting steps if rstan fails to load on Mac or Windows.
