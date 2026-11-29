# An Introduction to Graph Neural Networks

**English** | [Español](README_ES.md)

Comparison of classical machine learning models and **Graph Neural Networks (GNNs)** for node classification on [ogbn-arxiv](https://ogb.stanford.edu/docs/nodeprop/#ogbn-arxiv), a citation network of ~170,000 Computer Science papers. Each paper is described by a 128-dimensional vector and the task is to predict which of 40 subject areas it belongs to.

## Inductive setup

In the official OGB benchmark the problem is transductive, so the full graph is available during training. Since citations build up over time, this project follows an **inductive** setup instead, in which each phase only sees the papers published up to that moment.

| Phase      | Evaluated papers | Graph used        |
|------------|------------------|-------------------|
| Train      | up to 2017       | papers up to 2017 |
| Validation | 2018             | papers up to 2018 |
| Test       | 2019–2020        | full graph        |

## Models

- **No graph:** XGBoost and MLP, using only each paper's own features.
- **Hand-crafted graph features:** XGBoost with the mean features of 1-hop and 2-hop neighbours, plus a variant that adds centrality measures (degree, closeness and betweenness).
- **Learned graph:** GCN, GraphSAGE (with and without neighbour sampling) and GAT.

## How to run it

Open `gnn-ogbn-arxiv-inductivo.ipynb` and run all cells. Dependencies are installed in the first cell and the dataset is downloaded automatically. A GPU is recommended.

## Author

**Joan Merlos Cremades**
