# DCSI-312-ML-Final-Project
911 Emergency Call
# Daily 911 Call Volume Forecasting

**Author:** Reshawna Curley  
**Course:** DS 312 – Machine Learning  
**Institution:** Embry-Riddle Aeronautical University

## Project Overview

This project evaluates the effectiveness of a Long Short-Term Memory (LSTM) neural network in predicting next-day 911 call volume using historical emergency call records from Montgomery County, Pennsylvania.

## Dataset

The dataset contains historical emergency 911 call
records from Montgomery County, Pennsylvania.

- Source: [Kaggle - 911 Calls](https://www.kaggle.com/datasets/mchirico/montcoalert)
- Original records: 663,522
- Records after preprocessing: 583,146
- Study period: 2016–2019
- Daily observations: 1,461

## Requirements

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow

## Execution Instructions

1. Download the Jupyter notebook from this repository.
2. Download the original dataset.
3. Place the dataset in the same directory as the notebook and ensure its filename is `911.xls`.
4. Install the required libraries using:

   `pip install numpy pandas matplotlib scikit-learn tensorflow`

5. Open the notebook in Jupyter Notebook or Visual Studio Code.
6. Run all cells in sequential order.

## Experimental Results

| Model | MAE | RMSE |
|---|---:|---:|
| Persistence | 56.13 | 79.10 |
| Weekly Seasonal | 52.77 | 77.71 |
| Historical Weekday | 37.85 | 59.96 |
| LSTM | 43.98 | 63.79 |

## Conclusion

The LSTM outperformed two statistical baselines. However, the historical weekday average achieved the lowest prediction error.

The findings demonstrate that increased model complexity does not necessarily improve forecasting accuracy.

## Future Work

Future research could evaluate a multivariate LSTM incorporating calendar features, holidays, and weather conditions to improve emergency call volume forecasting.
