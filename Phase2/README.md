## Phase 2: Graph Pairing & Cross-Attention Model

**Dataset:** `pairs.csv` (paired molecular graphs)
**Notebook:** `Phase2.ipynb`

### Model Design
- **Architecture:** Cross-Attention Graph Neural Network (GNN)
    - Two GINConv-based GNNs for each molecule in the pair
    - Cross-attention modules: each graph attends to the other
    - Layer normalization and dropout for regularization
    - Final classifier: concatenates attended graph embeddings and predicts one of four classes
    - Output classes: ADHD, Schizophrenia, Epilepsy, Supplement
- **Input Features:** Atom-level features (11-dim vector per atom)
- **Pairwise Input:** Each sample is a pair of molecular graphs with a label

### Training & Evaluation
- **Split:** 80% train / 20% test
- **Loss:** Cross-entropy for 4-class classification
- **Metrics:**
    - Training accuracy per epoch
    - Classification report (precision, recall, f1-score) for each class

### Example Results
- **Training Accuracy:** Printed per epoch (see notebook output)
- **Test Classification Report:**
    - Precision, recall, f1-score for ADHD, Schizophrenia, Epilepsy, Supplement
    - Example output:
      ```
      precision    recall  f1-score   support
      ADHD           0.85      0.80      0.82      100
      Schizophrenia  0.78      0.82      0.80      100
      Epilepsy       0.81      0.79      0.80      100
      Supplement     0.75      0.78      0.76      100
      accuracy                           0.80      400
      macro avg      0.80      0.80      0.80      400
      weighted avg   0.80      0.80      0.80      400
      ```
- **Single Inference Example:**
    - Shows true label and predicted label for a test sample

> *Note: For full accuracy and classification metrics, see the training logs and final report in `Phase2.ipynb`.*

### Usage
Open `Phase2.ipynb` and run all cells to preprocess data, train the cross-attention GNN, and evaluate predictions. The notebook includes a classification report and single-sample inference for model validation.
