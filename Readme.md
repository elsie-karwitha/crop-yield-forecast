# 🌽 Crop Yield Forecasting: Kenya Maize

![Python](https://img.shields.io/badge/Python-3.x-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![Status](https://img.shields.io/badge/status-in%20progress-yellow)

Forecasting annual maize yield in Kenya using historical agricultural data and weather data (rainfall and temperature), and testing whether climate features beat simple yield-only baselines.

## Project Status

**Completed**
- [x] Created the Python virtual environment and installed packages
- [x] Selected the crop and region (maize, Kenya)
- [x] Downloaded and explored the FAOSTAT yield dataset
- [x] Downloaded yearly temperature and rainfall from NASA POWER and merged it with the yield data (1981-2023)
- [x] Created the baseline notebook (`02_baselines`)

**Next steps**
- [ ] Record the baseline results in the table below
- [ ] Train and evaluate models with growing-season climate features, using a time-based train/test split
- [ ] Compare the models against the baselines

## Dataset

| | Yield | Weather |
|---|---|---|
| **Source** | FAOSTAT, Crops and livestock products (QCL) | NASA POWER (public API, monthly) |
| **Variables** | Maize yield, kg/ha | Temperature at 2 m (`T2M`, °C), precipitation (`PRECTOTCORR`, mm/day, converted to mm/year) |
| **Coverage** | Kenya, 1961-2024 | One grid point (lat 0.5, lon 35.3), 1981-2023 |

The two tables are merged on `Year`, giving **43 yearly observations (1981-2023)** with no missing values.

## Exploratory Findings

- Over the full 1961-2024 series, yield fluctuates between about 1,000 and 2,100 kg/ha, with large swings from year to year.
- There is no clear long-term upward trend after the early 1980s.
- In the merged 1981-2023 data, yield shows only weak relationships with annual temperature and annual rainfall (slight positive tilt for rainfall).
- Annual rainfall is right-skewed, with one very wet year well above the rest.

### Maize yield in Kenya
![Maize yield in Kenya](reports/figures/kenya_maize_yield.png)

### Yield vs temperature and rainfall
![Pairplot of yield, temperature and rainfall](reports/figures/pairplot_yield_climate.png)

## Baseline Results

Time-based split: train on 1981-2015, test on 2016-2023.

| Model | MAE (kg/ha) | RMSE (kg/ha) |
|---|---|---|
| Naive (last year's yield) | _fill in_ | _fill in_ |
| 3-year moving average | _fill in_ | _fill in_ |
| Linear trend | _fill in_ | _fill in_ |

![Baselines vs actual yield](reports/figures/baselines_vs_actual.png)

## Limitations

- Yields are national, but the weather comes from a single grid point, so it only roughly represents the whole country.
- Only 43 yearly observations and 8 test years, so scores are noisy and models must stay small.
- Annual averages hide seasonal effects. Kenya has two rainy seasons, so the models use growing-season features.
- Other drivers of yield (seeds, fertilizer, pests, policy) are not included.

## Project Structure

```text
crop-yield-forecast/
├── notebooks/
│   ├── 01_explore.ipynb      # load, download weather, merge, explore
│   ├── 02_baselines.ipynb    # yield-only baseline forecasts
│   └── data/                 # raw and processed datasets
├── src/                      # reusable code
├── reports/figures/          # saved charts
└── README.md
```

## How to Run

1. Create and activate a virtual environment.
2. Install dependencies: `pip install -r requirements.txt`
3. Open the notebooks in `notebooks/` in order. The NASA POWER data is downloaded through its public API in `01_explore`, and no account is needed.

## Tools

Python, VS Code, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Requests

## Results

Baseline results are in the table above. Model results will be added after the climate-feature models are trained and evaluated.
