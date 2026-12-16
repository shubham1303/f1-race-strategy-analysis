# Formula 1 Race Performance and Strategy, 2022–2025

Tyre wear, rain, Safety Cars and pit stops, analysed in Python with lap-level timing data from four F1 seasons.

**Author:** Shubham More
**Course:** IST 652 Scripting for Data Analysis, Syracuse University (Fall 2026), solo final project

![Fuel-corrected tyre wear](figures/q1_fuel_correction.png)

## What this project asks

1. **Tyre wear and strategy.** How fast does each slick compound wear once fuel burn is taken out, and when does a two-stop beat a one-stop?
2. **Rain.** Within the same race, how much slower are rain laps than dry laps?
3. **Safety Cars.** Do neutralised races (SC, VSC, red flag) reshuffle the finishing order?
4. **Pit stops.** Are extra stops linked to places gained or lost, after controlling for start position, team and race?
5. **Team pace.** Which teams had the best race pace each season, and did the field get closer?

## Key findings

| Q | Finding |
|---|---|
| 1 | Fuel burn hides tyre wear. After correcting for it, Softs lose about 0.065% of lap time per lap of tyre age, Mediums 0.045% and Hards 0.044%. |
| 1b | At average wear, a Soft-then-Hard one-stop beats the best two-stop by about 10 s. A two-stop only wins when tyres wear roughly 1.7–2.2× faster than average. Real races agree (Spearman ρ = 0.52). |
| 1c | The tyre model holds up on seasons it was not fitted on (leave-one-season-out): it explains about 50% of within-race lap-time variation and the wear rates barely move. |
| 2 | Rain laps were slower in all 10 races with enough rain and dry laps (Wilcoxon p = 0.002): about 2% for light rain on slicks, about 10% on intermediates or wets, and 18–29% at Monaco. |
| 3 | Neutralised races reshuffle the order slightly more (Kendall's τ 0.56 vs 0.64, p = 0.04), but the effect is not significant once retirements are controlled for. |
| 4 | Compared with similar cars in the same race, a two-stopper finishes about 1.6 places worse than a one-stopper and a three-stopper about 3.9 places worse. |
| 5 | Red Bull led race pace in 2022–2023, McLaren in 2024–2025. The fastest-to-slowest team gap shrank from 2.35% to 1.67%. |

The limitations of each result are covered in the notebook.

## Repository layout

```
├── Final_Analysis_More.ipynb              # main report: questions, methods, analysis, results (start here)
├── Data_Cleaning_Transformation_More.ipynb # every cleaning and transformation step
├── datasets/
│   └── f1_research_dataset_with_risk_safetycar.parquet   # combined raw lap file from Mendeley
├── cleaned_outputs/                        # cleaned laps, lookups and Jolpica API extracts
├── figures/                                # charts saved by the analysis notebook
└── progress_report/
    └── ProjectProgress_More.ipynb          # earlier progress-report deliverable
```

## Data sources

- **Primary:** Siam (2026), *Multi-Season Formula 1 Lap Dataset with Race-Control-Based Safety Car Labels (2022–2025)*, Mendeley Data. DOI: [10.17632/djr8rnjtjp.1](https://doi.org/10.17632/djr8rnjtjp.1). License CC BY 4.0. Only the combined parquet file is used and included here. The full download (about 700 MB, with per-race files and the FastF1 cache) is not.
- **Supplementary:** [Jolpica-F1 API](https://api.jolpi.ca/ergast/f1/) (the Ergast replacement), used for grid positions, race results and pit stops.

After cleaning, the lap data covers 85,454 laps in 90 races. The 2023 Miami and 2025 Spanish Grands Prix are missing from the source.

## How to run

The notebooks were written in Google Colab with the project folder in Google Drive (`/MyDrive/IST652_Project`), but they also run locally from this folder.

```bash
pip install -r requirements.txt
```

1. **Analysis only:** open `Final_Analysis_More.ipynb` and run it. The cleaned files are already in `cleaned_outputs/`, and the Jolpica CSVs are cached, so the API isn't called again.
2. **Full pipeline:** run `Data_Cleaning_Transformation_More.ipynb` first, then the analysis notebook. When running locally, point the cleaning notebook at the included raw file:
   ```bash
   export F1_DATA_DIR=datasets
   ```
   The cleaning notebook calls the Jolpica API to build the race and driver ID maps, so it needs internet access.

## Tools

Python, pandas, NumPy, SciPy, Matplotlib, requests, parquet (pyarrow). The regressions use a small hand-written OLS function with race-clustered standard errors.
