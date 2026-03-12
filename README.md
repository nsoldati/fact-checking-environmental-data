# Fact Verification System

## Overview
This project implements a fact verification system that evaluates the truthfulness of claims by retrieving relevant evidence and classifying claims as SUPPORTS, REFUTES, NOT_ENOUGH_INFO, or DISPUTED.

## Method
The system uses a two-stage approach:

1. **Evidence Retrieval**: 
   - Retrieves the top-100 most relevant evidence sentences for each claim using bm25
   - Rerank the evidences using a SentenceTransformer model, with computed cosine similarities
   - Current recall performance: approximately 0.58

2. **Claim Classification**:
   - Implements a BiLSTM Neural Semantic Matching Network (NSMN) model
   - This architecture was chosen to satisfy the project requirement of self-designing a model using one of the following architectures: RNN, LSTM, GRU, or Transformer

## Performance
Accuracy: 0.6558
Weighted F1 Score: 0.5464
Classification Report:
precision recall f1-score support
SUPPORTS 0.59 0.88 0.71 68
REFUTES 0.00 0.00 0.00 27
NOT_ENOUGH_INFO 0.79 1.00 0.88 41
DISPUTED 0.00 0.00 0.00 18
accuracy 0.66 154
macro avg 0.34 0.47 0.40 154
weighted avg 0.47 0.66 0.55 154
### Classification Results

The model performs particularly well at classifying NOT_ENOUGH_INFO cases, outperforming LLM in-context learning approaches that were also tested.

## Analysis
Most claims in the test set are classified as NOT_ENOUGH_INFO, which aligns with the low recall (0.19) of the evidence retrieval component. The primary bottleneck in the system appears to be the evidence retrieval performance.

## Usage
The complete pipeline is implemented in the notebook. The last two cells will:
1. Generate development set results
2. Generate test set results (saved to `predictions.json` and `predictions_test.json`)

## Contributions
- Anna Gan
- Nathan Soldati

(The University of Melbourne)


