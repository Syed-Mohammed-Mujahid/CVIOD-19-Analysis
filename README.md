# India COVID-19 Analysis and Power BI Dashboard

Cleaning and exploratory analysis of India's COVID-19 data in Python, followed by an interactive Power BI dashboard covering cases, vaccination and testing.

## Dashboard pages

| Page | What it shows |
|---|---|
| Overview | Confirmed, active, recovered, deaths, recovery and death rates, trends and monthly new cases |
| States | State-wise cases, recovery rate and a summary table |
| Vaccination | Dose trends, vaccine and gender split, doses by state |
| Testing | Samples tested, positivity rate and last report dates |

## Preview

![Overview](images/Overview.png)
![States](images/states.png)
![Vaccination](images/Vaccination.png)
![Testing](images/Testing.png)

## Key figures

| Metric | Value | Data up to |
|---|---|---|
| Confirmed cases | 32,036,511 | 11 Aug 2021 |
| Recovered | 31,220,981 | 11 Aug 2021 |
| Deaths | 429,179 | 11 Aug 2021 |
| Vaccine doses (sum of states) | 509,780,506 | 9 Aug 2021 |

## Tools

- Python: pandas, NumPy, Matplotlib, Seaborn
- Google Colab / Jupyter Notebook
- Power BI: Power Query, DAX, star schema model, custom theme

## Repository files

| File | Description |
|---|---|
| `COVID_19_analysis.ipynb` | Data cleaning, transformation and EDA |
| `covid_19_india.csv` | State-wise daily cases |
| `covid_vaccine_statewise.csv` | State-wise vaccination data |
| `StatewiseTestingDetails.csv` | State-wise testing data |
| `COVID19_Dashboard.pbit` | Power BI template with the data embedded |

## Data model

- **Dimension tables:** `DimDate`, `DimState`
- **Fact tables:** `FactCases`, `FactVaccination`, `FactTesting`
- **Relationships:** each fact table links to both dimensions (one-to-many, single direction)

## How to run

### Notebook

1. Open `COVID_19_analysis.ipynb` in Google Colab or Jupyter.
2. Place the three CSV files in the working directory.
3. Run all cells. The download cells use `google.colab`, so skip them outside Colab.

### Dashboard

1. Open `COVID19_Dashboard.pbit` in Power BI Desktop.
2. Wait for the data to load, or click **Refresh**.
3. Save as `.pbix`.

## Data notes

- The data is a fixed historical snapshot, not a live feed.
- Vaccination totals add up the states. The source's "India" row is higher (513,228,400 doses).
- Many states stopped reporting positive tests in 2020, so positivity rates are not directly comparable between states.
- The dashboard merges state name variants before calculating daily new cases. The notebook calculates them first, so its daily totals are slightly higher (529 cases, 22 deaths).

## Author

*Syed Mohammed Mujahid/syed.mohammed.mujahid1@gmail*
