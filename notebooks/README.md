# Research Notebook

This directory contains the computational notebooks for our Goodreads project on book titles, genre classification, and reader engagement.

**Final submission:** [CSCI381_Goodreads_Final_Research_Project_Edited.ipynb](CSCI381_Goodreads_Final_Research_Project_Edited.ipynb) contains the combined Part I and Part II analyses, including saved outputs.

The [original Part I notebook](CSCI381_Final_Project_Goodreads_Title_Analysis.ipynb) is archived for historical reference and contains a saved feature-alignment error in Section 21.2D. Use the final combined notebook linked above to reproduce the analysis.

## Notebook Contents

- Data collection and preprocessing
- Exploratory data analysis
- Statistical significance and robustness testing
- Lexical and structural feature engineering
- Machine learning model development
- Cross-validation and hyperparameter optimization
- Final held-out evaluation
- Stricter genre holdout grouped by recorded authors, series, and normalized titles
- Rating-count prediction with and without title features
- Average-rating analysis and minimum-rating sensitivity checks
- Model interpretability and error analysis
- Research findings, limitations, and conclusions
- Reproducibility notes and optional artifact verification

## Research Environment

The notebook was developed using Python in Google Colab. To reproduce the analysis, open the final notebook in a CPU Colab runtime and run the main analysis cells in order. The notebook uses a fixed random seed of 42. The archive utilities are optional.

Required dependencies are listed in the repository’s [requirements.txt](../requirements.txt).

The notebook downloads the two UCSD Goodreads metadata files into `goodreads_data/` when needed. See the [data directory](../data/) for dataset details.
