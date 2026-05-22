# PI Vision XY Plot — Operational Limits via Linear Regression

Statistical analysis to determine operational limits of a signal variable as a function
of a positional variable. Results are exported as PI AF Tables ready to import into
PI System and visualize as reference curves in a PI Vision XY Plot.

## Overview

Two independent time series (signal and position) are joined temporally and analyzed
to find the linear relationship between them. A regression model is fitted over
per-integer-position means, and ±2σ / ±3σ limit bands are computed using the global
residual standard deviation.

The output XML contains 6 AF Tables (2 points each) that PI Vision interpolates as
straight reference lines in an XY Plot.

## Methodology

- Temporal join with `merge_asof` (backward) to align two independent time series
- Linear regression over per-integer-position means
- Global σ computed from model residuals
- ±2σ (~95%) and ±3σ (~99.7%) operational limit bands
- Model can be extended beyond the data range using the fitted slope

## Notebook Structure

| Cell | Description |
|---|---|
| 1 | Imports, paths and PI configuration |
| 2 | Data loading and PI bad-state filtering |
| 3 | Temporal join (merge_asof backward) |
| 4 | Per-position statistics and sample size check |
| 5 | Linear regression and global σ |
| 6 | Limit table generation |
| 7 | Visualization |
| 8 | Excel and PI Vision XML export |
| 9 | Summary |

## Outputs

| File | Description |
|---|---|
| `output/limits_table.xlsx` | Limit values per integer position, color-coded |
| `output/linear_model.png` | Model plot with ±2σ and ±3σ bands |
| `output/pi_vision_af_tables.xml` | AF Tables ready to import into PI AF |

## PI Vision Integration

The generated XML contains 6 AF Tables:

| Table | Description |
|---|---|
| `Signal_Position` | X axis of the XY Plot |
| `Signal_Regression` | Linear regression line |
| `Signal_Lim_Sup_2s` | Upper +2σ limit |
| `Signal_Lim_Inf_2s` | Lower -2σ limit |
| `Signal_Lim_Sup_3s` | Upper +3σ limit |
| `Signal_Lim_Inf_3s` | Lower -3σ limit |

Import the XML into PI AF via PI System Explorer → Database → Import from File.
Then create `Table Lookup` attributes in your element template pointing to each table
with config string: `SELECT Value FROM [TableName];TC=Time`

## Configuration

Before running, update these variables in **Cell 1**:

```python
AF_DATABASE   = 'MY_DATABASE'   # Your PI AF database name
TEMPLATE_NAME = 'MY_TEMPLATE'   # Your element template name
TIMEZONE      = '-03:00'        # Your PI server timezone
XML_POS_INI   = 0               # Start of position range for XML export
XML_POS_FIN   = 180             # End of position range for XML export
```

## Stack
Python 3.10
pandas · numpy · scipy · matplotlib · openpyxl

## Input Data Format

CSV files with two columns — `Timestamp` and `Value`:
Timestamp,Value
15/5/2026 11:25:37,113.93
15/5/2026 11:25:38,113.93
...

Bad state strings from PI (`Filtered`, `Calc Failed`, etc.) are automatically filtered.