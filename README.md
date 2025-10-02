# Love Island ROI Models

This project provides simple models to analyze and predict viewer ratings (as an ROI proxy) from weekly metrics in `loveIsland.csv`.

## Models
- `LinROI.py`: Simple z-scored weighted scoring.
- `LinRegROI.py`: Tiny MLP regression in PyTorch.
- `PolyNNROI.py`: Degree-2 polynomial regressor (no cross terms) in PyTorch, object-oriented.
- `RidgeROI.py`: Ridge regression trained with AdamW, object-oriented.

## Setup
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Usage
```bash
python "LinROI.py"
python "LinRegROI.py"
python "PolyNNROI.py"
python "RidgeROI.py"
```

Each script loads `loveIsland.csv` (header at line 3), cleans numeric columns, trains (if applicable), prints a ranking, and shows a diagnostic plot.

## Data
Place `loveIsland.csv` in the project root (already present). The weekly section headers start at line 3.
