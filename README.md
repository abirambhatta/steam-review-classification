# Steam review classification

Coursework for CC6057NI Applied Machine Learning. The project predicts whether a player recommends a game on Steam from the text of their review.

**Status:** Milestone 1. The data is cleaned, explored, split and turned into model inputs. Training Logistic Regression, DistilBERT and RoBERTa is planned for Milestone 2.

## Data

The reviews come from [rexarski/Steam_Reviews_980k](https://huggingface.co/datasets/rexarski/Steam_Reviews_980k) (MIT licence). The files are too large for this repository. Download `reviews.csv` (361 MB) and `metadata.csv` and put them in a folder called `data`.

## Running the notebook

Python 3.12 is recommended.

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m nltk.downloader stopwords wordnet
jupyter notebook Steam_Review_Classification.ipynb
```

Run all cells from top to bottom. The notebook takes about a minute, saves its charts in `figures` and writes `train.csv`, `val.csv` and `test.csv` to `data`.

## Files

- `Steam_Review_Classification.ipynb`: cleaning, exploration, split and feature extraction
- `figures/`: charts and diagrams
- `requirements.txt`: library versions
