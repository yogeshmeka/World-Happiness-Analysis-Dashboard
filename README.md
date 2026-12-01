# World Happiness Analysis

Exploratory analysis of World Happiness Report data covering **170 countries across 2015 to 2019**, examining which national factors actually track reported wellbeing.

## Dataset

782 country-year records, 170 countries, five years (2015 to 2019), no missing values.

Columns: Happiness Score, GDP per Capita, Social Support, Healthy Life Expectancy, Freedom, Generosity, Perceptions of Corruption.

## Findings

### What actually tracks happiness

| Factor | Correlation with happiness | Variance explained alone |
| --- | --- | --- |
| GDP per capita | +0.706 | 49.8% |
| Healthy life expectancy | +0.661 | 43.7% |
| Social support | +0.649 | 42.1% |
| Freedom | +0.551 | 30.4% |
| Perceptions of corruption | +0.347 | 12.1% |
| Generosity | +0.138 | 1.9% |

Taken together, the six factors explain **69.4%** of the variation in happiness score across all 782 records.

**Generosity is the outlier.** It explains under 2% of the variation on its own. How much a country gives says close to nothing about how happy it reports being, which is the least intuitive result in the dataset.

### Highest and lowest, mean across 2015 to 2019

| Rank | Highest | Score | | Lowest | Score |
| --- | --- | --- | --- | --- | --- |
| 1 | Denmark | 7.55 | | Burundi | 3.08 |
| 2 | Norway | 7.54 | | Central African Republic | 3.13 |
| 3 | Finland | 7.54 | | Syria | 3.29 |
| 4 | Switzerland | 7.51 | | South Sudan | 3.38 |
| 5 | Iceland | 7.51 | | Rwanda | 3.44 |

The spread between the highest and lowest country is **4.47 points** on a 10-point scale.

### The global average barely moves

| Year | Global mean happiness |
| --- | --- |
| 2015 | 5.376 |
| 2016 | 5.382 |
| 2017 | 5.354 |
| 2018 | 5.376 |
| 2019 | 5.407 |

Across five years the global mean moved 0.03 points. Individual countries rise and fall, but in aggregate the measure is remarkably stable.

## Method

1. Combined the yearly World Happiness Report releases into a single panel dataset (`new_combined_df.csv`).
2. Checked completeness across all 782 country-year records.
3. Computed Pearson correlations between each factor and the happiness score.
4. Fitted single-factor and six-factor ordinary least squares models to compare explanatory power.
5. Ranked countries by mean score and tracked the global mean by year.

## Files

| File | Contents |
| --- | --- |
| `World_Happiness_Report_.ipynb` | Analysis notebook |
| `new_combined_df.csv` | Combined 2015 to 2019 panel dataset |
| `DataViz Project Report.pdf` | Written report |
| `DataViz Project PPT.pdf` | Presentation |

## Reproduce

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook World_Happiness_Report_.ipynb
```

## Tech

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter.
