# Crop Yield Forecasting

Forecasting annual maize yield in Kenya using historical agricultural data
and, in later stages, weather data.

## Project Status

Completed:
- Created the Python virtual environment and installed packages
- Selected the crop and region (maize, Kenya)
- Downloaded and explored the FAOSTAT yield dataset

Next steps:
- Add weather data (rainfall and temperature)
- Build baseline models (average yield, previous-year yield)
- Train and evaluate a forecasting model using a time-based train/test split

## Dataset

- **Source:** FAOSTAT, Crops and livestock products (QCL)
- **Crop and area:** Maize (corn), Kenya
- **Variable:** Yield, in kg/ha
- **Years:** 1961-2024 (one value per year)

## Exploratory Findings

- Yield has fluctuated between about 1,000 and 2,100 kg/ha, with large swings from year to year.
- There is no clear long-term upward trend after the early 1980s.

![Maize yield in Kenya](reports/figures/kenya_maize_yield.png)

## Project Structure

- `data/`: raw and processed datasets
- `notebooks/`: exploration and modeling notebooks
- `src/`: reusable code
- `reports/figures/`: saved charts

## How to Run

1. Create and activate a virtual environment.
2. Install dependencies: `pip install -r requirements.txt`
3. Open the notebooks in `notebooks/`.

## Tools

Python, VS Code, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## Results

No model has been trained or evaluated yet.