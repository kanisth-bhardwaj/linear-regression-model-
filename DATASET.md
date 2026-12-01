# Dataset Information

## Dataset used by the notebook

**Source:** CEEW Smart Meter Dataset – Mathura and Bareilly  
**Dataset reference:** https://doi.org/10.7910/DVN/GOCHJH

The notebook reads a local file named `dataset.csv`. Download the appropriate aggregated smart-meter CSV from the source and place it in the same directory as the notebook.

## Columns referenced

| Column | Role in this project |
|---|---|
| `x_Timestamp` | Time information; useful for sorting readings chronologically |
| `t_kWh` | Target variable (electricity consumption) |
| `z_Avg Voltage (Volt)` | Available dataset feature, not currently used |
| `z_Avg Current (Amp)` | Input feature (average current) |
| `y_Freq (Hz)` | Available dataset feature, not currently used |
| `meter` | Meter identifier |

## Important notes

- The model uses `z_Avg Current (Amp)` to predict `t_kWh`.
- This dataset contains smart-meter consumption readings, not actual bill amounts.
- Verify the meaning and time interval of `t_kWh` in the dataset documentation before modeling.
- Check for missing values and duplicate records before training.
- Respect the dataset's license and citation requirements. Do not redistribute the raw CSV unless the terms allow it.
