# World Happiness Report (2015–2019) – Final Project

## Dataset and research question

**Which of the six reported factor contributions correlates most strongly with happiness score?** Across the five report editions, the GDP per capita contribution has the strongest Pearson correlation with score (*r* = 0.789).

The five CSV files contain 782 observations covering 164 countries and territories. Each row represents one country or territory in one report edition. `Score` is the national average of respondents’ life evaluations on a 0–10 scale. The six factor columns record the report’s estimated contributions in score points. For example, `GDP` measures the contribution associated with GDP per capita, and a higher `Corruption` contribution corresponds to less perceived corruption. Report editions can cover overlapping survey years. [Kaggle dataset](https://www.kaggle.com/datasets/unsdsn/world-happiness) · [World Happiness Report methodology](https://www.worldhappiness.report/ed/2019/changing-world-happiness/)

## Data cleaning summary

| Report year | Rows | Columns | Source file differences |
| --- | ---: | ---: | --- |
| 2015 | 158 | 12 | Includes region and standard error |
| 2016 | 157 | 13 | Includes region and lower and upper confidence limits |
| 2017 | 155 | 12 | Uses dotted column names and upper and lower whisker values. Region is absent. |
| 2018 | 156 | 9 | Uses shorter column names. One corruption value is missing. |
| 2019 | 156 | 9 | Uses the 2018 schema. All values are present. |

1. **Missing value.** The notebook fills the missing 2018 corruption contribution for the United Arab Emirates with the 2018 column median (0.082). This preserves the country’s observed score and other factor values.
2. **Common columns.** Each file receives a report year and a common set of column names. The intermediate table includes `Rank`. The analysis drops that within-edition ranking, combines the five files, and adds `Region`.
3. **Country names and duplicates.** Six name variants are standardised across editions, including “Trinidad & Tobago” and “Trinidad and Tobago”. The notebook checks for leading and trailing spaces, duplicate rows, and repeated country–year pairs. Each country–year pair is unique.
4. **Region lookup.** Both 2015 and 2016 supply region labels. The notebook uses the 2016 lookup for all five editions. This leaves 17 rows across seven countries without a region. Regional averages use 765 rows. The score and factor analyses use all 782.
5. **Final table.** `combined_years` has 782 rows and 10 columns in the following order. `Country`, `Year`, and `Score` are followed by `GDP`, `Social_Support`, `Health`, `Freedom`, `Corruption`, `Generosity`, and `Region`. Only `Region` contains missing values.

## Key findings

| Factor contribution | Pearson correlation with happiness score |
| --- | ---: |
| GDP per capita | 0.789 |
| Healthy life expectancy | 0.742 |
| Social support | 0.649 |
| Freedom to make life choices | 0.551 |
| Perceptions of corruption | 0.397 |
| Generosity | 0.138 |

- **Adjustment for GDP.** GDP and Health correlate at 0.784. After controlling for GDP alone, Freedom has the largest partial correlation with happiness among the five remaining factors (0.489), followed by Social Support (0.374) and Health (0.324).
- **Regional comparison.** Australia and New Zealand, North America, and Western Europe have the highest mean happiness scores under the 2016 region lookup. Latin America and the Caribbean averages 6.024, compared with 5.652 for Eastern Asia. It has a lower mean GDP contribution (0.942 vs 1.238), a slightly lower Social Support contribution (1.187 vs 1.199), and a higher Freedom contribution (0.464 vs 0.418). These averages describe the differences. Their causes remain open.
- **Variation across editions.** The lowest edition mean is 5.354 in 2017 and the highest is 5.407 in 2019, a spread of about 0.053 points.
- **Generosity.** Generosity has the weakest raw correlation with score. Its correlations with GDP (−0.015) and Social Support (−0.037) are close to zero. Its correlations with Freedom (0.291) and the corruption contribution (0.319) are positive.

## Visualisations

| Chart | What it shows |
| --- | --- |
| Bar chart | Top ten countries by mean happiness score across available editions. The same ten appear in the same order when the sample is restricted to the 146 countries in all five editions. |
| Histogram | Distribution of happiness scores across the 782 observations. |
| Scatter plot | GDP per capita contribution against happiness score, with a fitted line and correlation annotation. |
| Heatmap | Pairwise correlations among happiness score and the six factor contributions. |

## Limitations and possible next steps

Countries appear in up to five editions, and survey periods can overlap. The correlations describe this pooled sample. The report also derives the factor contributions from its own statistical model, which limits causal interpretation.

A follow-up analysis could fit a model with all six factors and account for repeated observations by country. It could also use the 2015 region labels as a fallback, which would recover 16 of the 17 unmatched rows and leave only Gambia without a region. Other extensions include examining country-level patterns in Generosity and comparing the findings with later report editions.

## How to run

Use Jupyter with a Python kernel and install `pandas`, `numpy`, `matplotlib`, and `seaborn`.

1. Place the five raw CSVs in a folder named `archive (4)` beside `final_project.ipynb`. The notebook reads the files listed below. The combined `dataset.csv` is a separate submission file.
2. Start Jupyter in the directory containing the notebook so that `Path.cwd() / "archive (4)"` points to the source files.
3. Once the code issues below are corrected, open `final_project.ipynb`, select the Python kernel, and choose **Restart Kernel and Run All Cells**.

```text
final_project.ipynb
archive (4)/
    2015.csv
    2016.csv
    2017.csv
    2018.csv
    2019.csv
```

**Current working copy.** The `fixer` folder still needs the raw CSV folder for a fresh run. The saved notebook also contains three syntax errors in the cells that print the source column names, count missing regions, and annotate the scatter plot. With the source CSVs supplied and those three errors corrected in a temporary test, all 32 code cells ran and all four charts rendered.
