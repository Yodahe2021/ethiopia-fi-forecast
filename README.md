# Ethiopia Financial Inclusion Forecast

A scenario model of financial account access and digital payment use in Ethiopia through 2027. It combines a baseline trend with the estimated effect of events such as product launches and policy changes.

Built for the 10 Academy AI Mastery program.

## Base scenario

| Year | Access | Usage |
|---|---|---|
| 2024 (starting assumption) | 70% | 35% |
| 2025 | 72% | 37% |
| 2026 | 73% | 44% |
| 2027 | 74% | 51% |

![Forecast to 2027](reports/figures/inclusion_forecast_2027.png)

## How it works

1. **Link events to indicators.** Each event is given a direction, size and time lag.
2. **Calibrate the effects.** The model's expected 15-point rise in account ownership is compared with the 3 points observed, giving a calibration factor of 0.20.
3. **Build the scenario.** Calibrated event effects are added to the baseline trend.

## Limitations

- The projections depend heavily on the 2024 starting values and the assumed event effects.
- There are few historical survey points, so the calibration rests on a single comparison.
- These are scenario estimates, not official statistics.

## What is included

| Path | Contents |
|---|---|
| `data/raw/` | Unified indicators, events and reference codes |
| `notebooks/01` to `04` | Exploration, analysis, event modelling and forecasting |
| `src/data_utils.py` | Data loading and cleaning |
| `dashboard/app.py` | Streamlit dashboard |
| `reports/` | Interim report and charts |

## Run it

```bash
git clone https://github.com/Yodahe2021/ethiopia-fi-forecast.git
cd ethiopia-fi-forecast
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install openpyxl
```

Run the four notebooks in order to create the files in `data/processed/`, then start the dashboard:

```bash
streamlit run dashboard/app.py
```

## Tools

Python, pandas, Plotly, Streamlit
