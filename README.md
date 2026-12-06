# What’s in a Name? Book Titles, Genre, and Goodreads Engagement

**Ibne Tamim and Nicole Zhang**  
NYU CSCI-UA 381, Programming Tools for the Data Scientist, Fall 2026

We use UC San Diego’s Goodreads Book Graph to study how book titles differ between Romance and Mystery, Thriller & Crime, and whether titles improve predictions of rating count beyond basic book metadata. We also summarize average star ratings separately from rating counts.

## Results from the combined notebook

| Analysis | Evaluation | Result |
|---|---|---|
| Original genre classification | 23,603 test works from the 117,728-work cohort, grouped by normalized title | **78.98% accuracy**, **76.79% macro F1** |
| Stricter genre holdout | 4,918 test works from a separate balanced cohort of 40,000, with zero overlap in recorded authors, series, or normalized titles | **75.15% accuracy**, **75.13% macro F1** |
| Rating-count prediction | Metadata-only and metadata-plus-title models evaluated on the same 4,918 works | Log-scale MAE fell from **1.3744 to 1.3386**, a paired improvement of **0.0358** with a 95% group-bootstrap interval of **[0.0217, 0.0506]** |
| Average star ratings | Original-cohort works with at least 20 ratings | Mean ratings were **3.836** for Romance and **3.826** for Mystery, Thriller & Crime. The grouped analysis also checked 10- and 50-rating thresholds. |

The two classification experiments use different cohorts and model settings, so their score difference cannot isolate the effect of grouping. The rating-count model predicts engagement in a historical Goodreads snapshot. Its results do not establish a causal effect of changing a title.

## Data and reproduction

The combined notebook uses a fixed seed of **42**. Its download cells fetch the [Romance metadata](https://mcauleylab.ucsd.edu/public_datasets/gdrive/goodreads/byGenre/goodreads_books_romance.json.gz) and [Mystery, Thriller & Crime metadata](https://mcauleylab.ucsd.edu/public_datasets/gdrive/goodreads/byGenre/goodreads_books_mystery_thriller_crime.json.gz) into `goodreads_data/`. To reproduce the combined run, open the updated notebook in a fresh CPU Colab runtime and run the main analysis in order. The archive utilities are optional. The repository’s existing requirements file documents the original genre analysis environment.

## Team contributions

- **Ibne Tamim** developed the original title and genre analysis, classification models, visualizations, and error analysis.
- **Nicole Zhang** added the rating-count and average-rating analyses and the stricter author and series holdout, then integrated and checked the combined notebook.

## Original genre-analysis documentation

The material below describes the original title-grouped experiment and its archived artifacts. The combined-run results are summarized above.

# Goodreads Title-Based Genre Classification

### A Comparative Computational Analysis of Romance and Mystery, Thriller & Crime Literature

**New York University | Fall 2026**

**Authors:** Ibne Tamim & Nichole

---

## Project Overview

Can the literary genre of a book be predicted using only its title?

This project investigates the extent to which literary titles encode
genre-specific linguistic and structural information. Using Goodreads
book metadata, we develop a comprehensive computational framework for
distinguishing Romance literature from Mystery, Thriller & Crime.

Rather than relying on book descriptions, reviews, author identities,
or full-text content, the predictive framework focuses exclusively on
information derived from book titles.

The research integrates natural language processing, statistical
analysis, supervised machine learning, model interpretability,
probability calibration, and qualitative linguistic error analysis.

## Research Objectives

1. Identify statistically meaningful differences in title composition
   across literary genres.
2. Examine genre-specific vocabulary and linguistic patterns.
3. Evaluate the predictive contribution of structural title features.
4. Compare lexical, structural, and hybrid classification approaches.
5. Develop and evaluate a genre classification model using an
   independent held-out dataset.
6. Investigate model uncertainty, interpretability, and systematic
   classification errors.

## Dataset

The research uses Goodreads book metadata associated with the
UCSD Book Graph dataset collection.

| Dataset Partition | Observations |
|---|---:|
| Training and Model Development | 94,125 |
| Independent Held-Out Testing | 23,603 |
| Total | 117,728 |

The two classification categories are:

- Romance
- Mystery, Thriller & Crime

Normalized-title grouping and stratified group-aware partitioning
were employed to reduce duplicate-title leakage and preserve
class representation.

Original compressed datasets are excluded from the repository.
Additional information is available in [Dataset Documentation](data/README.md).

## Methodological Framework

The analytical workflow consists of:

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
13. Independent held-out evaluation
14. Model interpretability
15. Probability calibration
16. Qualitative linguistic error analysis
17. Computational integrity verification

## Feature Engineering

### Structural Features

The structural representation contains 45 engineered features
distributed across four feature families:

| Feature Family | Number of Features |
|---|---:|
| Length and Complexity | 10 |
| Orthographic Characteristics | 7 |
| Punctuation Characteristics | 15 |
| Formatting Characteristics | 13 |
| Total | 45 |

### Lexical Features

Lexical representations were constructed using TF-IDF
vectorization and multiple n-gram configurations:

- Unigrams
- Unigrams and bigrams
- Unigrams, bigrams, and trigrams

### Hybrid Representation

The hybrid framework integrates structural title characteristics
with TF-IDF lexical representations, enabling the classification
model to capture complementary linguistic signals.

## Machine Learning Approaches

The comparative modeling framework includes:

- Dummy baseline classifiers
- Logistic Regression
- Random Forest
- Histogram-based Gradient Boosting
- Complement Naive Bayes
- Hybrid Logistic Regression

Model development employed stratified group-aware five-fold
cross-validation, with macro F1-score serving as the primary
comparative evaluation metric.

## Comparative Model Performance

| Model Representation | Best Cross-Validation Macro F1 |
|---|---:|
| Baseline | 0.5002 |
| Structural | 0.6180 |
| Lexical | 0.7583 |
| Hybrid | 0.7665 |

These results demonstrate the substantial predictive contribution
of lexical information and the additional improvement associated
with integrating structural characteristics.

## Final Selected Model

**Hybrid Logistic Regression**

The selected model combines lexical and structural representations
and was evaluated using an independent held-out dataset.

### Held-Out Performance

| Evaluation Metric | Result |
|---|---:|
| Held-Out Observations | 23,603 |
| Accuracy | 78.98% |
| Balanced Accuracy | 78.53% |
| Macro F1-score | 0.767945 |
| Correct Classifications | 18,642 |
| Incorrect Classifications | 4,961 |
| Overall Error Rate | 21.02% |
| Brier Score | 0.141801 |
| Log Loss | 0.436356 |
| Expected Calibration Error | 0.013405 |

### Genre-Specific Performance

| Genre | Observations | Correct | Accuracy |
|---|---:|---:|---:|
| Romance | 16,233 | 12,944 | 79.74% |
| Mystery, Thriller & Crime | 7,370 | 5,698 | 77.31% |

Detailed evaluation results are available in the
[Results Directory](results/).

## Key Research Findings

- Book titles contain substantial genre-specific predictive
  information, even without access to full literary content.

- Lexical features provide stronger predictive information than
  structural characteristics alone.

- Combining structural and lexical information produces the
  strongest observed cross-validation performance.

- Genre-consistent vocabulary is associated with substantially
  lower classification error rates.

- Opposing genre vocabulary creates considerable classification
  difficulty.

- Short titles and titles without recognized genre indicators
  account for approximately 89.6% of all held-out errors.

- Classification confidence is generally higher for correctly
  classified observations than for incorrect predictions.

- Literary genre classification remains constrained by semantic
  ambiguity, overlapping genre conventions, and imperfect
  correspondence between titles and reference genre labels.

## Qualitative Linguistic Error Analysis

An exploratory post-evaluation analysis categorizes titles according
to manually defined lexical indicators.

| Linguistic Category | Observations | Error Rate |
|---|---:|---:|
| Genre-Consistent Indicators | 4,678 | 5.66% |
| Implicit or Unrecognized Indicators | 14,580 | 21.50% |
| Cross-Genre Indicators | 71 | 30.99% |
| Short Titles Without Indicators | 3,913 | 33.50% |
| Opposing Genre Indicators | 361 | 63.43% |

These categories provide descriptive insights into classification
difficulty. Because the indicator dictionary was developed after
held-out evaluation, the findings are exploratory rather than
independent confirmatory evidence or direct model attribution.

### Selected Visualizations

#### Linguistic Classification Error Rates

![Linguistic Error Rates](figures/final_linguistic_category_error_rates.png)

#### Genre-Specific Linguistic Errors

![Genre-Specific Errors](figures/final_genre_specific_linguistic_errors.png)

#### Prediction Confidence

![Confidence Distributions](figures/final_error_confidence_distributions.png)

#### Probability Calibration

![Reliability Diagram](figures/final_confidence_reliability_diagram.png)

## Repository Structure

    goodreads-genre-classification/
    |
    |-- README.md
    |-- requirements.txt
    |-- .gitignore
    |
    |-- notebooks/
    |   |-- Main research notebook
    |
    |-- data/
    |   |-- README.md
    |
    |-- results/
    |   |-- Statistical and evaluation summaries
    |
    |-- figures/
    |   |-- Research visualizations
    |
    |-- models/
    |   |-- final_selected_hybrid_model.joblib
    |
    |-- docs/
    |   |-- Computational environment documentation
    |   |-- Artifact integrity verification reports
    |
    |-- presentation/
        |-- Final presentation materials

The notebook and presentation directories are included in the
planned final repository structure.

## Technologies and Libraries

- Python
- Google Colaboratory
- NumPy
- pandas
- SciPy
- scikit-learn
- Matplotlib
- Seaborn
- Joblib
- Jupyter Notebook
- GitHub

## Reproducibility

The original computational environment used Python 3.13.18
within Google Colaboratory.

Core dependency versions are recorded in requirements.txt.

To attempt reproduction:

1. Clone or download the repository.
2. Create a compatible Python environment.
3. Install the documented dependencies.
4. Obtain the original Goodreads datasets.
5. Follow the dataset paths and setup instructions in the notebook.
6. Execute the analytical workflow sequentially.
7. Compare regenerated results against the preserved evaluation
   and integrity documentation.

Dependency installation:

    pip install -r requirements.txt

The recorded dependency versions reflect the original environment.
Installation and full execution in a fresh environment have not
yet been independently verified.

## Computational Integrity

The completed research workflow includes:

| Verification Component | Result |
|---|---:|
| Original Research Artifacts Inventoried | 193 |
| Essential Artifacts Verified | 33/33 |
| Consolidated Integrity Checks | 8/8 |
| Serialized Model Artifacts Verified | 4/4 |
| Original Artifact Checksums Verified | 193/193 |
| Core Dependencies Documented | 10/10 |
| Files Preserved in Complete Backup | 210 |

All implemented final integrity checks passed.

The complete research archive is preserved separately from this
curated repository.

### Final Model Checksum

SHA-256:

    6dfcd8910f18ec031e96268baaf965664f8563b5058f17f38b22263de8ba51e5

The selected model remained unchanged throughout final
interpretation, error analysis, and integrity verification.

## Limitations

- The classification task is restricted to two literary categories.
- Goodreads reference labels may not represent mutually exclusive
  literary genres.
- Titles provide limited semantic context.
- Series names and formatting conventions may influence predictions.
- Exploratory linguistic categories are not independent causal evidence.
- Generalization to other literary datasets remains untested.
- Complete end-to-end replication in a fresh environment remains
  to be independently verified.

## Future Research Directions

Future extensions could investigate:

- Multiclass literary genre classification
- Multilabel genre prediction
- Transformer-based language representations
- Cross-dataset generalization
- Title and book-description feature integration
- Temporal changes in literary naming conventions
- Improved semantic analysis of ambiguous titles

## Conclusion

This research demonstrates that literary titles contain measurable
and computationally useful genre-specific information.

The selected hybrid classification framework achieves approximately
79% held-out accuracy while providing insights into the linguistic
conventions, structural characteristics, and semantic ambiguities
that influence literary genre prediction.

The project contributes to the intersection of natural language
processing, machine learning, computational linguistics, and
digital humanities.

## Acknowledgments

This project was developed as part of undergraduate coursework
at New York University during the Fall 2026 semester.

We acknowledge the researchers responsible for the original
Goodreads dataset collection and the open-source scientific
computing community.

## Data Usage and Distribution

Original datasets are not redistributed through this repository.
Users should consult the original dataset provider's terms before
obtaining, reproducing, or redistributing the underlying data.

---

**Academic Research Project | New York University | Fall 2026**
