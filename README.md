# Smart Grid FDIA Detection with GCN-BiLSTM

This repository contains the V12 evaluation notebook, trained model checkpoints, and datasets for detecting False Data Injection Attacks (FDIA) in smart grid systems using a hybrid Graph Convolutional Network and BiLSTM workflow.

## Repository Contents

- `V_12_evaluation_final.ipynb` - V12 notebook for evaluation and experiment reproduction.
- `dataset_30bus2nd.pt` - IEEE 30-bus processed dataset.
- `dataset_118bus-2nd.pt` - IEEE 118-bus processed dataset.
- `model/` - saved model checkpoints for 30-bus experiments across proposed and ablated runs.

## Data and Model Files

The `.pt` files are stored with Git LFS because the datasets and checkpoints are large binary artifacts. After cloning the repository, install Git LFS and pull the binary files:

```bash
git lfs install
git lfs pull
```

## Typical Environment

The notebook is intended for a Python deep learning environment with packages such as:

- Python 3.10+
- PyTorch
- NumPy
- pandas
- scikit-learn
- matplotlib
- seaborn

Install the exact dependencies used by your local environment before running the notebook.

## Usage

1. Clone the repository.
2. Run `git lfs pull` to download datasets and checkpoints.
3. Open `V_12_evaluation_final.ipynb` in Jupyter Notebook or JupyterLab.
4. Update local paths in the notebook if needed.
5. Run the notebook cells to reproduce evaluation results.

## Notes

The repository currently includes the V12 notebook and binary artifacts supplied with the project workspace. If additional training scripts or dependency lock files are added later, this README can be extended with exact training and reproduction commands.
