# Dataset Documentation

## Data Source

This research uses Goodreads book metadata from the
UCSD Book Graph dataset collection.

## Selected Literary Genres

- Romance
- Mystery, Thriller & Crime

## Original Dataset Files

- goodreads_books_romance.json.gz
- goodreads_books_mystery_thriller_crime.json.gz

## Dataset Distribution

| Partition | Observations |
|---|---:|
| Training | 94,125 |
| Held-Out Testing | 23,603 |
| Total | 117,728 |

## Data Preparation

The research notebook documents dataset acquisition,
cleaning, title normalization, duplicate analysis,
feature engineering, and group-aware partitioning.

## Data Availability

The original compressed datasets are excluded from
this repository due to their large file sizes and
potential redistribution restrictions.

To reproduce the analysis, obtain the original
datasets and follow the instructions provided in
the main research notebook.
