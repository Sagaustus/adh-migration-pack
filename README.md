<!-- BEGIN GENERATED -->
# African Migration Practice Pack

Practice notebooks on **African migration**, one per data-science and Digital
Humanities technique. Built from open sources: UN DESA, UNHCR, the World Bank
and ISO-3166. Companion to the housing-and-migration pack, same method arc,
different domain.

## Using them

Each notebook is self-contained — open any one without having run the others.

**In Google Colab:** click the badge at the top of a notebook, then run the
first cell. It will ask you to upload the CSVs; pick them from this pack's
`data/` folder. The upload is remembered for the rest of the session.

**Locally:** put the notebook in the same folder as the CSVs and run it.
Needs `pandas`, `numpy`, `matplotlib`, `scipy`, `scikit-learn`, `statsmodels`.

**Inside CourseHub:** every notebook is also the 📓 Lab Notebook tab on its
lesson, next to the quiz. Nothing to install and no upload step.

## Data

Bilateral migration between African countries of origin and every destination
in the world, 1990-2020, with a country-year context panel and forced-displacement
counts. All figures are national aggregates; nothing here is individual-level.
See `data/PROVENANCE.md` for sources, retrieval date and every transformation.

| File | What it is |
|---|---|
| `migration_corridors.csv` | UN DESA bilateral migrant stock, African origins x world destinations (17,368 rows) |
| `country_indicators.csv` | World Bank panel: net migration, population, urbanisation, GDP per capita, unemployment (1,836 rows) |
| `displacement.csv` | UNHCR refugees, asylum seekers and IDPs by origin and country of asylum for 2022 (2,416 rows) |
| `country_meta.csv` | ISO-3166 codes with UN M49 and region labels, the join key throughout (249 rows) |

## The notebooks

| # | Notebook | Technique |
|---|---|---|
| | **Module 00 — Introduction to African Migration Data** | |
| `00` | [A First Look at African Migration Data](notebooks/00_first_look.ipynb) | Loading and inspecting a bilateral migration table with pandas |
| | **Module 01 — Framing the Right Question** | |
| `01a` | [Descriptive, Analytical and Policy Questions](notebooks/01a_question_typology.ipynb) | Question typology — matching a question to the method that can answer it |
| `01b` | [Reading Data for What Is Missing](notebooks/01b_absence_audit.ipynb) | Absence audit — missing variables, missing populations, missing granularity |
| | **Module 02 — Describing and Comparing Corridors** | |
| `02a` | [Descriptive Statistics](notebooks/02a_descriptive_stats.ipynb) | Mean, median, IQR — and why migration data breaks the mean |
| `02b` | [Distributions and Shape](notebooks/02b_distributions_shape.ipynb) | Histograms, log transforms, and heavy-tailed social data |
| `02c` | [Comparing Corridor Types](notebooks/02c_group_comparison.ipynb) | Group comparison, and the difference between totals and typical cases |
| `02d` | [Concentration and Ranking](notebooks/02d_corridor_concentration.ipynb) | Ranking responsibly, and measuring how concentrated a distribution is |
| | **Module 03 — Integrating Multiple Data Sources** | |
| `03a` | [Join Keys and Row Explosions](notebooks/03a_join_keys.ipynb) | Merges across sources that disagree about how to name a country |
| `03b` | [Missingness After Merging](notebooks/03b_missingness_after_merge.ipynb) | Structural vs join-induced missingness, and conservation checks |
| | **Module 04 — Statistical Inference** | |
| `04a` | [The t-Test](notebooks/04a_t_test.ipynb) | Two-sample t-test on log corridor size |
| `04b` | [Multiple Comparisons and the Bonferroni Correction](notebooks/04b_bonferroni.ipynb) | Family-wise error rate, Bonferroni and Holm corrections |
| `04c` | [Effect Size — Cohen's d](notebooks/04c_cohens_d.ipynb) | Standardised effect size, and why significance is not magnitude |
| | **Module 05 — Regression Analysis** | |
| `05a` | [Ordinary Least Squares](notebooks/05a_ols.ipynb) | OLS, and reading a coefficient on a logged outcome |
| `05b` | [Origin Fixed Effects](notebooks/05b_fixed_effects.ipynb) | Dummy variables, the dummy trap, and controlling for the sending country |
| `05c` | [Heteroskedasticity, Robust and Clustered Standard Errors](notebooks/05c_robust_se.ipynb) | Non-constant residual variance, HC1, and clustering by origin |
| | **Module 06 — Clustering and Segmentation** | |
| `06a` | [Feature Scaling](notebooks/06a_feature_scaling.ipynb) | StandardScaler, and why distance-based methods need it |
| `06b` | [K-Means, the Elbow and the Silhouette](notebooks/06b_kmeans.ipynb) | K-Means clustering of countries, and choosing k |
| `06c` | [Ward Hierarchical Clustering](notebooks/06c_ward_hierarchical.ipynb) | Ward linkage, dendrograms, and cross-algorithm agreement as validation |
| | **Module 07 — Machine Learning and Interpretability** | |
| `07a` | [Train/Test Split and Overfitting](notebooks/07a_train_test_split.ipynb) | Holding out data, and why the unit you model decides whether ML is possible |
| `07b` | [Gradient Boosting](notebooks/07b_gradient_boosting.ipynb) | Gradient boosted trees, and testing whether the complexity earns its keep |
| `07c` | [Permutation Importance](notebooks/07c_permutation_importance.ipynb) | Shuffling a feature to measure what a model actually relies on |
| | **Module 08 — Index and Metric Design** | |
| `08a` | [Min-Max vs Z-Score Normalisation](notebooks/08a_normalization.ipynb) | Making units disappear, and inverting polarity so high means one thing |
| `08b` | [Building a Composite Index](notebooks/08b_composite_index.ipynb) | Constructing a mobility index that does not exist in the data |
| `08c` | [Weighting and Rank Sensitivity](notebooks/08c_weighting_sensitivity.ipynb) | Treating weights as a value judgement and testing how much they matter |
| | **Module 09 — Spatial and Corridor Geography** | |
| `09a` | [Corridor Geography Without a Map](notebooks/09a_ranking_grouping.ipynb) | Ranking, grouping and nesting when you have no coordinates |
| `09b` | [The Modifiable Areal Unit Problem](notebooks/09b_maup.ipynb) | How the choice of spatial unit changes the answer |
| `09c` | [Measuring Spatial Concentration](notebooks/09c_spatial_inequality.ipynb) | Coefficient of variation vs standard deviation for comparing dispersion |
| | **Module 10 — Visualization and Communication** | |
| `10a` | [KDE and Density Estimation](notebooks/10a_kde.ipynb) | Kernel density estimation, bandwidth choice, and log-scale densities |
| `10b` | [Ranked Bars, Annotation and Encoding](notebooks/10b_ranked_bars.ipynb) | Encoding choices as argument — what a chart claims before it is read |
| `10c` | [Small Multiples](notebooks/10c_small_multiples.ipynb) | Repeated panels, the shared-axis rule, and a constant backdrop |
| | **Module 11 — Policy and Domain Reasoning** | |
| `11a` | [The 'So What?' Test](notebooks/11a_evidence_classification.ipynb) | Classifying findings by what they license — action, monitoring, or context |
| `11b` | [From Coefficient to Recommendation](notebooks/11b_coefficient_to_policy.ipynb) | Reading a confidence interval as a policy constraint |
| | **Module 12 — Advanced Synthesis** | |
| `12` | [Capstone — Choosing the Right Tool and Stating Honest Limits](notebooks/12_synthesis_capstone.ipynb) | Method selection and writing the scope of valid inference |

## Rebuilding

Notebooks are generated from `colab_pack/` in the coursehub repo.
Edit the content modules there, not the `.ipynb` files:

```bash
python colab_pack/build_pack.py --pack africa --check --zip
```

Every notebook is executed end to end as part of the build, so the worked
answers are known to reproduce the figures quoted in the course.

<!-- END GENERATED -->
