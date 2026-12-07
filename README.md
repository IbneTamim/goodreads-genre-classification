# What’s in a Name? Book Titles, Genre, and Goodreads Engagement

**Ibne Tamim and Nicole Zhang**  
NYU CSCI-UA 381, Programming Tools for the Data Scientist, Fall 2026

We use UC San Diego’s Goodreads Book Graph to study how book titles differ between Romance and Mystery, Thriller & Crime, and whether titles improve predictions of rating count beyond basic book metadata. We also summarize average star ratings separately from rating counts.

**Final submission:** [Open the combined Part I and Part II notebook](notebooks/CSCI381_Goodreads_Final_Research_Project_Edited.ipynb)

**Reference:** [Original Part I notebook](notebooks/CSCI381_Final_Project_Goodreads_Title_Analysis.ipynb) and [notebook directory guide](notebooks/README.md).

## Results from the combined notebook

| Analysis | Evaluation | Result |
|---|---|---|
| Original genre classification | 23,603 test works from the 117,728-work cohort, grouped by normalized title | **78.98% accuracy**, **76.79% macro F1** |
| Stricter genre holdout | 4,918 test works from a separate balanced cohort of 40,000, with zero overlap in recorded authors, series, or normalized titles | **75.19% accuracy**, **75.17% macro F1** |
| Rating-count prediction | Metadata-only and metadata-plus-title models evaluated on the same 4,918 works | MAE on `log(1 + rating count)` fell from **1.3744 to 1.3386**. The paired improvement was **0.0358**, with a 95% group-bootstrap interval of **[0.0217, 0.0506]**. |
| Average star ratings | Original-cohort works with at least 20 ratings | Mean ratings were **3.836** for Romance and **3.826** for Mystery, Thriller & Crime. The grouped analysis also checked 10- and 50-rating thresholds. |

The two classification experiments use different cohorts and model settings, so their score difference cannot isolate the effect of grouping. Rating counts measure engagement in a historical Goodreads snapshot. The models estimate predictive associations with title features. Estimating the causal effect of changing a title would require a different study design.

## Data and reproduction

The combined notebook uses a fixed seed of **42**. Its download cells fetch the [Romance metadata](https://mcauleylab.ucsd.edu/public_datasets/gdrive/goodreads/byGenre/goodreads_books_romance.json.gz) and [Mystery, Thriller & Crime metadata](https://mcauleylab.ucsd.edu/public_datasets/gdrive/goodreads/byGenre/goodreads_books_mystery_thriller_crime.json.gz) into `goodreads_data/`. See the [data directory](data/) for dataset documentation. Keep the downloaded archives out of Git.

To reproduce the combined analysis:

1. Open the [final combined notebook](notebooks/CSCI381_Goodreads_Final_Research_Project_Edited.ipynb) in a fresh CPU Google Colab runtime.
2. Run the main analysis cells in order. The first run downloads the datasets if they are missing, and the model searches can take substantial time.
3. Leave the optional archive utilities disabled for the main run.
4. Compare the regenerated results with the saved outputs in the notebook.

The repository’s [requirements.txt](requirements.txt) lists the analytical dependencies for the combined notebook. For a local run, install the dependencies with `python -m pip install -r requirements.txt` and use the setup instructions in the final notebook.

## Team contributions

- **Ibne Tamim** developed the original title and genre analysis, classification models, visualizations, and error analysis.
- **Nicole Zhang** added the rating-count and average-rating analyses and the stricter author and series holdout, then integrated and checked the combined notebook.

## Repository structure

| Path | Contents |
|---|---|
| [`notebooks/`](notebooks/) | Final combined notebook with saved outputs, original Part I notebook, and notebook guide |
| [`data/`](data/) | Dataset and download documentation |
| [`results/`](results/) | Statistical and evaluation summaries |
| [`figures/`](figures/) | Research visualizations |
| [`models/`](models/) | Model documentation and the serialized hybrid model from the original Part I experiment. |
| [`docs/`](docs/) | Project documentation and supporting materials |
| [`requirements.txt`](requirements.txt) | Python dependencies |

## Original genre-analysis documentation

The sections below describe the original Part I experiment grouped by normalized title. The combined-run results appear above. Historical calibration scores, artifact verification counts, and the model checksum refer to the original run and its research archive.

### Project overview

Can the literary genre of a book be predicted using only its title?

This part of the project investigates the extent to which titles encode genre-specific linguistic and structural information. Using Goodreads book metadata, we distinguish Romance from Mystery, Thriller & Crime. The classifier uses title-derived features. The work covers natural language processing, statistical analysis, supervised machine learning, model interpretability, probability calibration, and qualitative linguistic error analysis.

### Research objectives

1. Identify statistically meaningful differences in title composition across genres.
2. Examine genre-specific vocabulary and linguistic patterns.
3. Evaluate the predictive contribution of structural title features.
4. Compare lexical, structural, and hybrid classification approaches.
5. Develop and evaluate a genre classifier on held-out data.
6. Investigate model uncertainty, interpretability, and systematic classification errors.

### Dataset

The genre classification analysis uses metadata from the [UCSD Goodreads Book Graph](https://cseweb.ucsd.edu/~jmcauley/datasets/goodreads.html).

| Dataset partition | Observations |
|---|---:|
| Training and model development | 94,125 |
| Held-out testing | 23,603 |
| **Total** | **117,728** |

The two classification categories are Romance and Mystery, Thriller & Crime. We grouped normalized titles and used stratified, group-aware partitioning to reduce duplicate-title leakage and preserve class representation. See the [dataset documentation](data/README.md) for more information.

### Methodological framework

1. Dataset acquisition and preprocessing
2. Missing-value and duplicate-title analysis
3. Exploratory data analysis
4. Statistical hypothesis testing
5. Structural feature engineering
6. Lexical feature engineering
7. Group-aware dataset partitioning
8. Baseline classification
9. Structural machine learning
10. TF-IDF lexical classification
11. Hybrid feature integration
12. Hyperparameter optimization
13. Held-out evaluation
14. Model interpretability
15. Probability calibration
16. Qualitative linguistic error analysis
17. Computational integrity verification for the original research archive

### Feature engineering

#### Structural features

The structural representation contains 45 engineered features across four families.

| Feature family | Features |
|---|---:|
| Length and complexity | 10 |
| Orthographic characteristics | 7 |
| Punctuation characteristics | 15 |
| Formatting characteristics | 13 |
| **Total** | **45** |

#### Lexical features

We built TF-IDF representations with three n-gram configurations:

- Unigrams
- Unigrams and bigrams
- Unigrams, bigrams, and trigrams

#### Hybrid representation

The hybrid representation combines structural title characteristics with TF-IDF vocabulary features.

### Machine learning approaches

We evaluated dummy baselines, Logistic Regression, Random Forest, Histogram-based Gradient Boosting, Complement Naive Bayes, and Hybrid Logistic Regression. Model development used stratified, group-aware five-fold cross-validation with macro F1 as the primary comparison metric.

### Comparative model performance

| Model representation | Best cross-validation macro F1 |
|---|---:|
| Baseline | 0.5002 |
| Structural | 0.6180 |
| Lexical | 0.7583 |
| Hybrid | 0.7665 |

Vocabulary produced the largest gain over title structure alone. Adding structure to vocabulary produced a smaller additional gain.

### Final selected model

**Hybrid Logistic Regression**

The selected model combines lexical and structural features. We evaluated it on the original 23,603-work holdout.

#### Held-out performance

| Metric | Original run |
|---|---:|
| Held-out observations | 23,603 |
| Accuracy | 78.98% |
| Balanced accuracy | 78.53% |
| Macro F1 | 0.767945 |
| Correct classifications | 18,642 |
| Incorrect classifications | 4,961 |
| Overall error rate | 21.02% |
| Brier score | 0.141801 |
| Log loss | 0.436356 |
| Expected calibration error | 0.013405 |

#### Genre-specific performance

| Genre | Observations | Correct | Accuracy |
|---|---:|---:|---:|
| Romance | 16,233 | 12,944 | 79.74% |
| Mystery, Thriller & Crime | 7,370 | 5,698 | 77.31% |

See the [results directory](results/) for detailed evaluation outputs.

### Key research findings

- Book titles contain enough linguistic information to help predict genre.
- Vocabulary provided a stronger signal than structural characteristics alone. The hybrid model achieved the highest observed cross-validation score.
- Genre-consistent vocabulary was associated with lower classification error rates. Vocabulary associated with the other genre was linked to more errors.
- Short titles and titles without recognized genre indicators accounted for approximately 89.6% of held-out errors.
- The classifier generally assigned higher confidence to correct predictions than to incorrect predictions.
- Semantic ambiguity, overlapping genre conventions, and imperfect genre labels limit title-based classification.

### Qualitative linguistic error analysis

We used manually defined lexical indicators to group titles in an exploratory post-evaluation analysis.

| Linguistic category | Observations | Error rate |
|---|---:|---:|
| Genre-consistent indicators | 4,678 | 5.66% |
| Implicit or unrecognized indicators | 14,580 | 21.50% |
| Cross-genre indicators | 71 | 30.99% |
| Short titles without indicators | 3,913 | 33.50% |
| Opposing genre indicators | 361 | 63.43% |

We developed the indicator dictionary after held-out evaluation. These categories summarize where the classifier had difficulty and can guide a separately designed follow-up study.

#### Linguistic classification error rates

![Linguistic Error Rates](figures/final_linguistic_category_error_rates.png)

#### Genre-specific linguistic errors

![Genre-Specific Errors](figures/final_genre_specific_linguistic_errors.png)

#### Prediction confidence

![Confidence Distributions](figures/final_error_confidence_distributions.png)

#### Probability calibration

![Reliability Diagram](figures/final_confidence_reliability_diagram.png)

### Technologies and libraries

- Python, Google Colaboratory, Jupyter Notebook, and GitHub
- NumPy, pandas, SciPy, and scikit-learn
- Matplotlib, Seaborn, and Joblib

### Original research archive and integrity checks

The original analysis used Python in Google Colab. The original research archive recorded the following verification results.

| Verification component | Original archive |
|---|---:|
| Original research artifacts inventoried | 193 |
| Essential artifacts verified | 33/33 |
| Consolidated integrity checks | 8/8 |
| Serialized model artifacts verified | 4/4 |
| Original artifact checksums verified | 193/193 |
| Core dependencies documented | 10/10 |
| Files preserved in complete backup | 210 |

Historical SHA-256 checksum for the selected model:

    6dfcd8910f18ec031e96268baaf965664f8563b5058f17f38b22263de8ba51e5

The checksum identifies the model from the original archive. To regenerate a model and evaluate the combined analysis, follow the instructions in the final notebook.

## Limitations

- The classification task covers two Goodreads genre categories, and the reference labels can overlap in meaning.
- Titles provide limited semantic context. Series names and formatting conventions may influence predictions.
- The linguistic error categories are exploratory.
- Rating counts measure platform activity. Factors such as author reputation and promotion remain unmeasured.
- Generalization to other datasets and complete end-to-end replication in a fresh local environment remain to be independently verified.

## Future research directions

- Extend genre prediction to more categories and multilabel settings.
- Compare title features with transformer-based language representations.
- Test generalization across datasets and publication eras.
- Explore whether adding book descriptions helps with ambiguous titles.

## Conclusion

Book titles contain useful information about genre. In the original experiment, the hybrid classifier reached approximately 79% held-out accuracy, and the separate stricter holdout still showed a genre signal. Title features also modestly improved rating-count prediction beyond basic metadata. Average star ratings describe a separate outcome and were similar across the two genres in this sample.

## Acknowledgments and data usage

We developed this project as part of undergraduate coursework at New York University in Fall 2026. We acknowledge the researchers responsible for the original Goodreads dataset and the open-source scientific computing community.

The repository provides download instructions for the original datasets. Consult the [UCSD Goodreads Book Graph](https://cseweb.ucsd.edu/~jmcauley/datasets/goodreads.html) for the source and its data usage terms.
