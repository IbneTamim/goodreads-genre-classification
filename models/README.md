# Final Machine Learning Model

This directory contains the serialized final Hybrid Logistic Regression model developed for Goodreads title-based genre classification.

## Model Architecture

- TF-IDF lexical representation
- 45 engineered structural features
- Hybrid Logistic Regression
- Group-aware stratified cross-validation
- Hyperparameter optimization

## Final Held-Out Performance

- Test observations: 23,603
- Accuracy: 78.98%
- Macro F1-score: 76.79%

The final model combines lexical and structural information to distinguish Romance from Mystery, Thriller & Crime literature.

The serialized model is retained to support reproducibility and future research.
