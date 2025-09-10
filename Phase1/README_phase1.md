## Phase 1: Data Preprocessing & Initial Graph Construction

**Dataset:** `gdb9.sdf.csv` (molecular graph data)
**Notebook:** `Phase1.ipynb`

### Model Design
- **Architecture:** Multi-task Graph Neural Network (GNN) using PyTorch Geometric
    - 3 GCNConv layers for feature extraction
    - Batch normalization and dropout for regularization
    - Node-level heads: hybridization (6 classes), ring membership (binary), aromaticity (binary)
    - Graph-level heads: toxicity (binary classification), solubility (regression)
    - Global mean pooling for graph-level tasks
- **Input Features:** Atom-level features from QM9 dataset
- **Label Engineering:** RDKit-based functions for solubility and toxicity, plus atom-level labels

### Training & Evaluation
- **Split:** 8,000 train / 4,000 test molecules
- **Loss:** Combined cross-entropy (node tasks), binary cross-entropy (toxicity), MSE (solubility)
- **Metrics:**
    - Hybridization accuracy
    - Ring accuracy
    - Aromaticity accuracy
    - Toxicity accuracy
    - Solubility MSE

### Example Results
- **Toxicity Prediction:**
    - Predicted: No
    - Ground Truth: False
- **Solubility Prediction:**
    - Predicted: -0.7273
    - Ground Truth: -0.5184
- **Atom-level predictions:** Hybridization, ring, and aromaticity labels for each atom

- **Train accuracy:** 
    - Hybridization accuracy 0.8398
    - Ring accuracy 0.8811
    - Aromaticity accuracy 0.9972
    - Toxicity accuracy 0.9988
    - Solubility MSE 0.0593
    - Loss: 0.8810
> *Note: For full accuracy and loss metrics, see the training logs in `Phase1.ipynb` (printed per epoch).*

### Usage
Open `Phase1.ipynb` and run all cells to preprocess data, train the model, and evaluate predictions. The notebook includes visualization and comparison to ground truth for selected molecules.
