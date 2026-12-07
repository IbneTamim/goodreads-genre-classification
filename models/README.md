# Final Machine Learning Model

The Hybrid Logistic Regression model was developed for Goodreads title-based genre classification. It combines lexical and structural information to distinguish Romance from Mystery, Thriller & Crime.

## Model Architecture

- TF-IDF lexical representation
- 45 engineered structural features
- Hybrid Logistic Regression
- Group-aware stratified cross-validation
- Hyperparameter optimization

## Original Genre Classification Held-Out Performance

- Test observations: 23,603
- Accuracy: 78.98%
- Macro F1-score: 76.79%

## Reproducing the Model

To train and evaluate the model, run Part I of the [final combined notebook](../notebooks/CSCI381_Goodreads_Final_Research_Project_Edited.ipynb). The serialized model from the original Part I experiment is available as [final_selected_hybrid_model.joblib](final_selected_hybrid_model.joblib).
