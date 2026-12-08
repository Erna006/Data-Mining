# <center>Airline Passenger Satisfaction Prediction

Data Mining, Final Project (Classification)

## Team: Nasse
- Sarsemkhan Yernazar
- Zhaisanbay Kazybek
- Shadi Yrysbek

## Problem
We predict whether an airline passenger is satisfied or neutral/dissatisfied (binary classification)
and identify which factors (service ratings, class, travel type, loyalty, delays) are associated with
satisfaction. The results show an airline which service factors and passenger segments matter most.

## Dataset
Airline Passenger Satisfaction (Kaggle):
https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction

- `train.csv`: 103,904 rows, `test.csv`: 25,976 rows (129,880 in total), 22 features + target `satisfaction`
- Feature types: numerical, categorical, and 14 ordinal service ratings (1-5, 0 = not applicable)
- Class distribution (train): 56.7% neutral or dissatisfied, 43.3% satisfied

## Setup
1. Python 3.9 or newer.
2. Install the libraries (scikit-learn 1.2 or newer is required):
   ```
   pip install pandas numpy scikit-learn matplotlib seaborn scipy jupyter
   ```
3. Download `train.csv` and `test.csv` from the Kaggle link above and put them in the `data/` folder.

## File structure
```
.
├── README.md
├── data/
│   ├── train.csv
│   └── test.csv
├── notebooks/
│   └── airline_satisfaction.ipynb
└── docs/
    ├── report
    └── presentation
```

## Run order
Open `notebooks/airline_satisfaction.ipynb` and run **Restart & Run All** (top to bottom).
The notebook has three parts:
1. Part 1: problem definition, dataset description, preprocessing
2. Part 2: exploratory data analysis, feature engineering, feature selection, PCA
3. Part 3: baseline, four models, tuning, evaluation, final test, results

The notebook reads only `data/train.csv` and `data/test.csv` and creates no other files.