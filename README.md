![CSV Explorer · Streamlit · pandas · Plotly](docs/assets/readme/hero.svg)

<p align="center">
  <a href="#quickstart"><strong>Quickstart</strong></a> &nbsp; · &nbsp;
  <a href="#check-the-sample"><strong>Sample CSV</strong></a> &nbsp; · &nbsp;
  <a href="app.py"><strong>Source</strong></a>
</p>

# CSV explorer

Upload a CSV to inspect its first rows, summary statistics and distributions. [app.py](app.py) chooses the available charts from the types pandas infers.

## Choose a view

| Question | Where to look |
| --- | --- |
| Did the file parse correctly? | Compare **Dataset Overview** with the first lines of the CSV. |
| Is one value unusually high? | Select a numeric column and compare its histogram and box plot. |
| Do two quantities move together? | Read the off-diagonal cell in the correlation heatmap. |

The multiselect controls the individual charts. [The heatmap](app.py) uses the numeric columns in the entire dataset, so deselecting a column may leave it in the matrix.

## Quickstart

Run these commands from the repository root on macOS or Linux. In PowerShell, replace the activation line with `.\.venv\Scripts\Activate.ps1`.

### 1. Install dependencies

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install streamlit pandas plotly
```

### 2. Start the app

```bash
python -m streamlit run app.py
```

## Check the sample

![Upload CSV → Identify types → Plot columns](docs/assets/readme/workflow.svg)

Save the following **synthetic example** as `sample.csv`, upload it and select the two numeric columns first.

```csv
day,visits,orders
Mon,80,6
Tue,105,9
Wed,90,8
Thu,140,12
Fri,112,7
```

| View | What to check |
| --- | --- |
| Distribution | Each selected `int64` or `float64` column gets a histogram and a box plot. |
| Correlation | The heatmap uses all eligible numeric columns when at least two are present. |
| Category counts | Object columns use a frequency table. The chart expects an `index` column that some pandas versions name differently. If the chart fails, deselect the text column to continue exploring numeric data. |

If a number appears as text, inspect the CSV for mixed units or formatting. Use these five rows to check chart behavior. They are too few for a reliable statistical conclusion.

Created by [Tanuj Jain](https://github.com/TANUJ0751).
