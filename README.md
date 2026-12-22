# Real Estate Market Analysis

A Python data-analysis project that explores real-estate market patterns in `data.csv`. The script cleans the dataset, calculates summaries for several market questions, prints the results to the terminal, and displays an area-versus-rate-per-square-foot scatter plot.

## Features

- Cleans column names and removes duplicate records.
- Converts price, area, and rate-per-square-foot values to numeric types.
- Normalizes status, RERA approval, and flat-type fields.
- Reports:
  - the costliest property;
  - the locality with the highest average price;
  - the locality with the highest average rate per square foot;
  - ready-to-move versus under-construction average prices;
  - RERA-approved versus non-RERA average prices;
  - the most expensive BHK configuration;
  - the most expensive property type;
  - the top five builders by average rate per square foot;
- Creates a scatter plot of property area against rate per square foot.

## Dataset

The project uses `data.csv`. Its columns include:

- `Price`
- `Status`
- `Area`
- `Rate per sqft`
- `Property Type`
- `Locality`
- `Builder Name`
- `RERA Approval`
- `BHK_Count`
- `Society`
- `Company Name`
- `Flat Type`

The script normalizes these names to lowercase snake-case values (for example, `Rate per sqft` becomes `rate_per_sqft`). Numeric values containing thousands separators are cleaned before analysis.

## Requirements

- Python 3
- pandas
- matplotlib
- seaborn

Install the Python packages with:

```bash
pip install pandas matplotlib seaborn
```

## Usage

From the project directory, run:

```bash
python main.py
```

Run the command from this directory so `data.csv` can be resolved by the script's relative file path:

```text
Real Estate Market analysis/
```

The script prints the analysis results to the terminal. One analysis in `main.py` is currently a scatter plot and opens a matplotlib window at the end of the run.

## Project Structure

```text
.
├── README.md
├── data.csv
└── main.py
```

## Notes

The project is intended for exploratory analysis and is based on the supplied dataset; results should not be treated as investment advice or current market valuations. Several exploratory operations in `main.py` are commented out, and may be enabled to investigate additional relationships.
