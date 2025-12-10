# PPI GNN Prediction

Thesis project (circa 2021) exploring graph neural networks for protein–protein interaction prediction. The workflow is organized as a small set of notebooks that handle data acquisition, graph construction, model training, and results visualization.

## Project layout
- `download_datasets.ipynb` — fetch and prepare the protein interaction and sequence data used in the experiments.
- `create_graphs.ipynb` — build graph representations from the processed datasets.
- `protein_sequence_embedings.ipynb` — generate sequence embeddings for proteins that feed into the GNN.
- `train_pp_nteractions_with_lightning.ipynb` — train GNN models with PyTorch Lightning.
- `compare_visualize_data.ipynb` — compare model outputs and visualize results.

## Methodology (high level)
- Build an interaction graph where proteins are nodes and edges are known/putative PPIs from the merged databases.
- Create two alternative protein embeddings: (a) protein language-model embeddings from sequences, (b) autocovariance features over physicochemical property profiles.
- Feed embeddings as node features into a GNN; message passing aggregates neighbor context before predicting edge existence (binary interaction classification).
- Train with standard supervised losses (e.g., BCE) and monitor AUROC/accuracy; see `train_pp_nteractions_with_lightning.ipynb`.

## Data sources
- HuRI (Interactome Atlas) binary PPIs for human; Ensembl IDs remapped to UniProt via the UniProt ID mapping API.
- STRING v11.5 (human) interaction links plus alias table for UniProt ID harmonization; combined scores normalized to 0–1.
- BioPlex 293T network (Dec 2019 release) with interaction confidence `pInt`.
- HINT high-quality human binary interactions with a uniform confidence placeholder.
- PINA2012 Homo sapiens PPIs filtered to UniProt accessions.
- ID cleaning/alias resolution and basic stats live in `download_datasets.ipynb`; adjust paths/filters there before graph construction.

## Getting started
1. Use Python 3.8+ and create a virtual environment.
2. Install the dependencies referenced inside the notebooks (e.g., PyTorch, PyTorch Lightning, torch-geometric, pandas, numpy, matplotlib, scikit-learn).
3. Open the notebooks in the order listed above. Update any data paths or hyperparameters at the top of each notebook to match your environment.

## Reproducing experiments
- Run `download_datasets.ipynb` first to fetch and preprocess the data.
- Proceed with `create_graphs.ipynb`, then `protein_sequence_embedings.ipynb` for embeddings.
- Train models via `train_pp_nteractions_with_lightning.ipynb`.
- Inspect metrics and plots in `compare_visualize_data.ipynb`.