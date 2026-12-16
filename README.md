# Streamlit hands-on: Penguin Explorer

Starter code for the Streamlit class (ISB, Data Science). In class we build `main.py` into a
Streamlit app that explores the Palmer Penguins data and predicts a penguin's species and body mass.

The model training is **given** (`scripts/train_model.py`), so the class can focus on Streamlit.

## Folder layout

```
handson-streamlit/
├── main.py                  ← the app we build in class (starts with the imports only)
├── scripts/train_model.py   ← trains, evaluates and saves the models (given)
├── models/                  ← the saved models (.joblib) the app loads
├── data/penguins_size.csv   ← the dataset
└── requirements.txt
```

## Setup

```bash
git clone https://github.com/LuisSsiuL/handson-streamlit.git
cd handson-streamlit

python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python scripts/train_model.py      # re-creates models/ with YOUR scikit-learn version
streamlit run main.py
```

Python 3.10 or newer.

## Dataset

Palmer Archipelago (Antarctica) penguin data, `penguins_size.csv` from Kaggle
(Gorman, Williams & Fraser, 2014; collected at Palmer Station, Antarctica LTER).
