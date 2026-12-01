Crop Yield Forecasting

Forecasting annual maize yield in Kenya using historical agricultural data and weather data (rainfall and temperature).

Project Status

Completed:

Created the Python virtual environment and installed packages
Selected the crop and region (maize, Kenya)
Downloaded and explored the FAOSTAT yield dataset
Downloaded yearly temperature and rainfall from NASA POWER and merged it with the yield data (1981-2023)
Created the baseline notebook (02_baselines)

Next steps:

Record the baseline results (previous-year yield, moving average, linear trend) in the table below
Train and evaluate forecasting models with growing-season climate features, using a time-based train/test split
Compare the models against the baselines
Dataset

Yield

Source: FAOSTAT, Crops and livestock products (QCL)
Crop and area: Maize (corn), Kenya
Variable: Yield, in kg/ha
Years: 1961-2024 (one value per year)

Weather

Source: NASA POWER (monthly, via the public API)
Variables: Temperature at 2 m (T2M, °C) and corrected precipitation (PRECTOTCORR, mm/day, converted to mm/year)
Location: a single grid point (latitude 0.5, longitude 35.3)
Years: 1981-2023

The two tables are merged on Year, which gives 43 yearly observations (1981-2023). The merged table has no missing values.

Exploratory Findings
Over the full 1961-2024 series, yield has fluctuated between about 1,000 and 2,100 kg/ha, with large swings from year to year.
There is no clear long-term upward trend after the early 1980s.
In the merged 1981-2023 data, yield shows only weak relationships with annual temperature and annual rainfall (slight positive tilt for rainfall).
Annual rainfall is right-skewed, with one very wet year well above the rest.

Maize yield in Kenya

Baseline Results

Time-based split: train on 1981-2015, test on 2016-2023.

Model	MAE (kg/ha)	RMSE (kg/ha)
Naive (last year's yield)	fill in	fill in
3-year moving average	fill in	fill in
Linear trend	fill in	fill in
Limitations
Yields are national, but the weather comes from a single grid point, so it only roughly represents the whole country.
Only 43 yearly observations and 8 test years, so scores are noisy and models must stay small.
Annual averages hide seasonal effects. Kenya has two rainy seasons, so the models use growing-season features.
Other drivers of yield (seeds, fertilizer, pests, policy) are not included.
Project Structure
notebooks/: exploration and modeling notebooks
01_explore.ipynb: load, download weather, merge, explore
02_baselines.ipynb: yield-only baseline forecasts
data/: raw and processed datasets
src/: reusable code
reports/figures/: saved charts
How to Run
Create and activate a virtual environment.
Install dependencies: pip install -r requirements.txt
Open the notebooks in notebooks/ in order. The NASA POWER data is downloaded through its public API in 01_explore, and no account is needed.
Tools

Python, VS Code, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Requests

Results

Baseline results are in the table above. Model results will be added after the climate-feature models are trained and evaluated.
