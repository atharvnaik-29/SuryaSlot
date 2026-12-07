# SuryaSlot

Solar power generation forecasting and appliance scheduling dashboard.

## Project Structure

```text
SuryaSlot/
├── data/
│   ├── raw/
│   │   └── Plant_1_Generation_Data.csv    # Original Kaggle readings
│   └── processed/
│       └── solar_timeseries.csv           # One plant output per timestamp
├── notebooks/
│   └── train_and_compare.ipynb            # Clean data, train models, compare errors
├── models/
│   ├── random_forest.joblib               # Trained primary model
│   ├── lstm.keras                         # Trained comparison model
│   └── lstm_scaler.joblib                 # Reuse training-time scaling
├── src/
│   ├── forecasting.py                     # Prepare inputs and generate predictions
│   └── scheduler.py                       # Find the best appliance start time
├── app.py                                 # Forecast dashboard and appliance form
├── requirements.txt                       # Python packages to install
└── README.md                              # Setup, dataset link, and run instructions
```

## Dataset

Download the **Solar Power Generation Data** dataset from Kaggle (`Plant_1_Generation_Data.csv`):
- https://www.kaggle.com/datasets/anikannal/solar-power-generation-data

Place `Plant_1_Generation_Data.csv` inside `data/raw/`.

## Setup

1. Create and activate a Python virtual environment:
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS/Linux
   source .venv/bin/activate
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Run Instructions

1. **Train & Compare Models:**
   Launch JupyterLab and run `notebooks/train_and_compare.ipynb` to process `data/raw/Plant_1_Generation_Data.csv`, generate `data/processed/solar_timeseries.csv`, and save the trained models in `models/`:
   ```bash
   jupyter lab
   ```

2. **Start the Dashboard:**
   Run the Streamlit app:
   ```bash
   streamlit run app.py
   ```
