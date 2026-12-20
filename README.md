# Religion and Quality of Life

A Jupyter notebook exploring how national levels of religiosity relate to quality-of-life outcomes across countries.

## Question

Do countries with a higher share of religious people differ in happiness, life expectancy and income per person?

## Data

All datasets are country-level CSVs from [Our World in Data](https://ourworldindata.org/) (World Bank data for GDP):

| File | Measure |
|---|---|
| `share-of-the-population-who-are-religious.csv` | Share of the population who say they are religious |
| `happiness-cantril-ladder.csv` | Self-reported life satisfaction (Cantril ladder) |
| `life-expectancy.csv` | Life expectancy at birth |
| `gdp-per-capita-worldbank.csv` | GDP per capita (World Bank) |

## What the notebook does

1. Loads and cleans the four datasets
2. Merges them by country
3. Explores the relationships between religiosity, happiness, life expectancy and GDP per capita
4. Visualises the results

## Run it

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook religion_quality_of_life.ipynb
```

Put the CSV files in the same folder as the notebook.

## Note

Correlation is not causation. Income and development level are strong confounders in comparisons like these.
