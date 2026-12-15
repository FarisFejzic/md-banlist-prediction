# Predicting Yu-Gi-Oh! Master Duel Card Restrictions from Usage Data

Course project for IBU 511 Machine Learning at IBU.

## Files

- `01_data_check.ipynb`: downloads the data, builds the dataset and shows the data analysis
- `02_modeling.ipynb`: trains and evaluates all models
- `md_banlist_dataset.csv`: the dataset used in the paper
- `requirements.txt`: required Python libraries

## How to run

### Locally

Requires Python 3.12.

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Then open `02_modeling.ipynb` and run all cells from top to bottom. It reads `md_banlist_dataset.csv` from this folder.

### Google Colab

1. Open `Modeling.ipynb` in Google Colab
2. Click the folder icon on the left and upload `md_banlist_dataset.csv` from this repository.
3. Click **Runtime → Run all**.

The first cell installs the scikit-learn version used for the paper. All other libraries are already installed in Colab.

### Rebuilding the dataset

Running `01_data_check.ipynb` / `Data check.ipynb` (Google Colab) is only needed to rebuild the dataset. It downloads the data from the Master Duel Meta and YGOPRODeck APIs and saves `md_banlist_dataset.csv`.