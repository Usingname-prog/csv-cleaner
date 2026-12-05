# CSV Report Automation

Clean inconsistent CSV exports and generate a repeatable data-quality report before analysis. The notebook uses Python and pandas to prepare data and Matplotlib to create diagnostic charts.

## Features and methodology

- Normalize column names, trim whitespace, and remove entirely blank or duplicate rows.
- Detect likely date, numeric and categorical columns using column names and the proportion of values that parse successfully.
- Write the cleaned data and a report covering row counts, missing values and column summaries.
- Generate monthly or category-level tables and charts when suitable columns are present.

## Installation and usage

Open [main.ipynb](main.ipynb) in Google Colab or Jupyter. In a local notebook environment, install the dependencies with `python -m pip install -r requirements.txt`.

1. Run the second code cell, which supports selecting the date order.
2. Enter the path to the input CSV. To reproduce the sample, use [data/sample_orders.csv](data/sample_orders.csv) or upload it to your Colab session.
3. Enter `y` when asked about day-first dates for the sample. The notebook writes the results to `output/` in its working directory.

## Example results

The included [sample report](example_output/report.csv) records 31 input rows, one duplicate removed, 30 output rows and four missing cells in the [cleaned CSV](example_output/cleaned_data.csv). The notebook can also generate PNG charts for missing values, numeric distributions, monthly totals and top categories.

## Limitations

Column detection is heuristic. Identifiers can be detected as numbers, and inconsistent category spellings remain separate. Ambiguous dates depend on the date-order setting. Review detected types and summary metrics before using the output for downstream reporting.
