# AI-Graph-Project

## Overview
This repository contains the code, data, and models for the "AI-Graph-Project," a multi-phase research and development effort focused on graph-based machine learning and AI applications. The project is documented in three main reports:
- AI-Graph-Project_1.pdf
- AI-Graph-Project_2.pdf


Each phase builds on the previous, covering data preprocessing, model development, and application to real-world datasets.

## Project Structure
```
Phase1/
    gdb9.sdf.csv
    Phase1.ipynb
Phase2/
    pairs.csv
    Phase2.ipynb

```

## Phases
### Phase 1: Data Preprocessing & Initial Graph Construction
- **Dataset:** `gdb9.sdf.csv` (molecular graph data)
- **Notebook:** `Phase1.ipynb`
- **Goal:** Load, clean, and preprocess molecular data. Construct initial graph representations for downstream ML tasks.

### Phase 2: Graph Pairing & Model Development
- **Dataset:** `pairs.csv` (paired graph data)
- **Notebook:** `Phase2.ipynb`
- **Goal:** Develop models to learn relationships between graph pairs. Includes feature engineering, model training, and evaluation.



## Models
- **Graph Neural Networks (GNNs):** Used for learning representations from graph-structured data.
- **Pairwise Graph Models:** Designed to predict relationships or similarities between pairs of graphs.


## Requirements
- Python 3.8+
- Jupyter Notebook
- Common ML/data science libraries (numpy, pandas, scikit-learn, pytorch, torch_geometric, etc.)

## Documentation
For detailed methodology, results, and discussion, refer to:
- [AI-Graph-Project_1.pdf](AI-Graph-Project_1.pdf)
- [AI-Graph-Project_2.pdf](AI-Graph-Project_2.pdf)


