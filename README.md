# Electricity Consumption Prediction Using Simple Linear Regression

## Project Overview
This project uses **Simple Linear Regression** to study the relationship between average electrical current and electricity consumption.

The notebook trains a model to predict `t_kWh` using `z_Avg Current (Amp)` from a smart-meter dataset.

> This is an electricity-consumption prediction project, not an electricity-bill prediction project. The dataset does not contain tariff or bill-amount information.

## Dataset

The notebook expects a CSV file named `dataset.csv` in the same folder as the notebook.

Expected columns used by the notebook:

| Column | Meaning |
|---|---|
| `x_Timestamp` | Timestamp of the meter reading |
| `t_kWh` | Electricity consumption in kWh |
| `z_Avg Voltage (Volt)` | Average voltage |
| `z_Avg Current (Amp)` | Average current |
| `y_Freq (Hz)` | Frequency |
| `meter` | Meter identifier |

Dataset reference: [CEEW Smart Meter Dataset – Mathura and Bareilly](https://doi.org/10.7910/DVN/GOCHJH)

Please follow the dataset's license and citation requirements when redistributing it. Do not upload the CSV to GitHub unless its license permits redistribution. You can instead provide the source link and instructions for placing the downloaded file beside the notebook.

## Input and Output

- **Input (X):** `z_Avg Current (Amp)`
- **Target (y):** `t_kWh`

The model learns a linear relationship:

`y = m*x + c`

- `m` is the slope (coefficient).
- `c` is the intercept.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- scikit-learn
- Jupyter Notebook

## How to Run

1. Clone or download this repository.
2. Download the dataset from the source above, subject to its terms.
3. Place the CSV in the project folder and name it `dataset.csv`.
4. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Open `model(1).ipynb` in Jupyter Notebook or VS Code.
6. Run the notebook cells from top to bottom.

## Evaluation

Use the **test set** to report the model's performance. For regression, the notebook should report:

- **R² score:** proportion of target variation explained by the model. An R² of `0.96` means 96% of the variation in the test target is explained; it is not the same as 96% exact prediction accuracy.
- **MAE:** average absolute prediction error, in kWh.
- **RMSE:** root mean squared prediction error, in kWh.

Because the data includes timestamps, a chronological train/test split is preferable for a realistic forecasting-style evaluation. Sort by `x_Timestamp` and train on earlier readings, then test on later readings. A random split can make test performance look more optimistic for time-dependent data.

## Current Scope and Limitations

- The notebook uses one input feature: average current.
- It predicts consumption (`t_kWh`), not the electricity bill.
- The notebook does not currently include a web app, database, or live smart-meter connection.
- Check whether `t_kWh` represents interval consumption or a cumulative meter reading before interpreting predictions.
- Results depend on data quality, meter behavior, and the train/test split.
