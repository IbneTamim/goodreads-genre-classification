# Dataset Documentation

## Data Source

This project uses Goodreads book metadata from the [UC San Diego Goodreads Book Graph](https://cseweb.ucsd.edu/~jmcauley/datasets/goodreads.html). We focus on Romance and Mystery, Thriller & Crime.

## Original Dataset Files

| Genre | Download |
|---|---|
| Romance | [goodreads_books_romance.json.gz](https://mcauleylab.ucsd.edu/public_datasets/gdrive/goodreads/byGenre/goodreads_books_romance.json.gz) |
| Mystery, Thriller & Crime | [goodreads_books_mystery_thriller_crime.json.gz](https://mcauleylab.ucsd.edu/public_datasets/gdrive/goodreads/byGenre/goodreads_books_mystery_thriller_crime.json.gz) |

## Analysis Samples

The project uses two analysis samples from the same source files.

| Analysis | Training works | Held-out works | Total works |
|---|---:|---:|---:|
| Part I, original genre classification | 94,125 | 23,603 | 117,728 |
| Part II, stricter holdout and rating-count prediction | 35,082 | 4,918 | 40,000 |

Part I groups works by normalized title. Part II uses a separate sample balanced by genre. Its training and test sets have zero overlap in recorded authors, series, and normalized titles. The two samples and evaluation designs differ, so their scores should be interpreted separately.

## Data Preparation

The [final combined notebook](../notebooks/CSCI381_Goodreads_Final_Research_Project_Edited.ipynb) documents data acquisition, cleaning, title normalization, duplicate handling, feature engineering, and group-aware partitioning.

The rating-count analysis uses the number of Goodreads ratings as a measure of engagement. The average-rating analysis summarizes star ratings among works with at least 20 ratings and checks thresholds of 10 and 50 in the grouped analysis.

## Data Availability and Reproduction

The original compressed datasets are excluded from this repository due to their size. Consult the dataset provider’s terms before redistributing the files.

To reproduce the analysis, open the final combined notebook in Google Colab and run the main analysis cells in order. The notebook downloads both files into `goodreads_data/` when needed. If an automatic download fails, download the files using the links above and place them in `goodreads_data/` with their original names. Keep the files compressed.
