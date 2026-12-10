<p align="center">
  <img src="docs/assets/banner.svg" alt="AutoLearn: from a CSV file to a ranked set of models, with no code" width="100%">
</p>

**Upload a CSV file and get a data quality report, then train and compare machine learning models, all in the browser with no code.**

[![License](https://img.shields.io/github/license/espin086/AutoLearn)](https://github.com/espin086/AutoLearn/blob/main/LICENSE)

## Why it matters

Before a dataset can be modeled, someone has to find its missing values, duplicate rows and odd columns,
then try model after model to see which fits. Done by hand in a notebook, that means repeating the same code
for every new file. AutoLearn does both steps from one screen: upload a file, read the report, pick a
task (and a target column for regression or classification), and get a ranked table of models plus a file you can keep.

## What you can do with it

| You want to | AutoLearn gives you |
|---|---|
| Check a dataset before you trust it | A profile with row and column counts, data types, and alerts for missing values, high cardinality and duplicate rows |
| Understand each column | Histograms, tables and summary statistics for every variable |
| See which variables move together | Interaction plots and a correlation heatmap |
| Predict a number, a category or find groups | Regression, classification and clustering from the same upload |
| Pick a model without trial and error | A leaderboard of trained models ranked by their performance metrics |
| Keep the winner | A one-click download of the best model as a file |
| Score new data | Upload a second CSV, get predictions on screen, and a copy saved to `data/predictions.csv` |

## See it in action

Profiling alerts for an uploaded dataset, then the model leaderboard for a classification run. Both are real screenshots of the app.

![Data alerts shown after uploading a CSV file](images/demo_profile_alerts.png)

![Leaderboard of classification models ranked by metrics](images/demo_classification_model_leaderboard.png)

More screenshots are in the [screenshot tour](#screenshot-tour) under For developers.

## Get started

```bash
git clone https://github.com/espin086/AutoLearn.git
cd AutoLearn
uv sync
make run
```

The app opens at <http://localhost:8501>. Upload any CSV file, for example the
[Iris dataset](https://archive.ics.uci.edu/dataset/53/iris). [INSTALLATION](INSTALLATION.md) covers installing uv.

## How it works

AutoLearn is a Streamlit app with four pages: Upload, ML, Download and Model Inference. The user
interface in `ui/` calls plain Python classes in `backend/` that wrap YData Profiling for the data report
and PyCaret for training and prediction. Uploaded data goes to `data/sourcedata.csv` and the trained model
to `models/best_model.pkl`.

```mermaid
flowchart LR
  A[Upload CSV] --> B[Profile report]
  A --> C[Pick target and task]
  C --> D[Train and compare models]
  D --> E[Download best model]
  D --> F[Predict on a new CSV]
```

**Built with**
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?logo=uv&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

PyCaret and YData Profiling do the modeling and profiling work. They have no logo badges, so they are named in prose here.

## Status and roadmap

In use as a local, single-user tool. The tests cover data loading and saving in `backend/data_handler.py`;
the profiling, training and prediction code has no automated tests yet. Training offers a target column and
a task type (regression, classification or clustering) and uses PyCaret's defaults for the rest. Planned:
tests for the training and prediction modules, and settings for feature engineering and model choice in the
interface. Open work is tracked in [issues](https://github.com/espin086/AutoLearn/issues).

## For developers

### Install options

AutoLearn uses [uv](https://docs.astral.sh/uv/). The repo pins Python 3.11 in `.python-version`;
`requires-python` allows 3.9 to 3.12.
The full steps, including installing uv on macOS, Linux and Windows, are in [INSTALLATION](INSTALLATION.md).

```bash
uv sync                          # create .venv and install locked dependencies
make run                         # same as: uv run streamlit run app.py
make test                        # same as: uv run pytest
```

### Layout and design

AutoLearn separates the interface from the logic. The [QUICK_START](QUICK_START.md) guide has the module
guide, workflow and steps for adding a new ML type or page.

- **Modular design:** the interface lives in `ui/`, the logic in `backend/`.
- **Data storage:** `data/` holds uploaded CSV files and predictions (not tracked by git).
- **Model storage:** `models/` holds the trained model (not tracked by git).
- **Configuration:** all paths and settings are in `config.py`.
- **Logging:** the backend modules log to the console for debugging.

### Testing

```bash
uv run pytest tests/
uv run pytest tests/ --cov=backend --cov=ui --cov-report=html
```

See [tests/README.md](tests/README.md).

### Screenshot tour

#### Upload data

Upload a CSV file with the Upload page. The Iris dataset works as a first try.

![Upload Data](images/demo_upload_data.png)

#### Data profiling

##### Data Overview

The app provides an overview of the loaded dataset, including the number of rows, columns, and data types.

![Data Overview](images/demo_profile_overview.png)

##### Data Alerts

The app identifies potential issues in the dataset, such as missing values, high cardinality, and duplicate rows.

![Data Alerts](images/demo_profile_alerts.png)

##### Rich Column Level Statistics & Visuals

The app generates various statistics and visualizations for each column in the dataset, including histograms, tables, and descriptive statistics.

![Variable Histogram](images/demo_variable_hist.png)

![Variable Table](images/demo_variable_table.png)

![Variable Statistics](images/demo_variable_statistics.png)

##### Identify Correlations Between Variables

The app identifies correlations between variables and visualizes them using interaction plots and heatmaps.

![Interactions](images/demo_interactions.png)

![Heatmap](images/demo_heatmap.png)

##### Visualize Missing Values

The app provides a visualization of missing values in the dataset.

![Missing Values](images/demo_missing_values.png)

##### View Data Samples

The app allows you to view a sample of the loaded dataset.

![Sample Data](images/demo_sample_data.png)

##### Find Duplicate Rows

The app identifies and displays duplicate rows in the dataset.

![Duplicates](images/demo_duplicates.png)

#### Automated machine learning

##### Automated ML Experiment Settings

The app provides settings for running an automated machine learning experiment, where you pick a target column (regression and classification) and an analysis type, then run.

* **Regression**

![Regression Model Experiment](images/demo_regression_model_experiment.png)

* **Classification**

![Classification Model Experiment](images/demo_classification_model_experiment.png)

* **Clustering**

![Clustering Model Experiment](images/demo_clustering_model_experiment.png)

##### Model Leaderboard

The app displays a leaderboard of trained machine learning models, ranked by their performance metrics.

* **Regression**

![Regression Model Leaderboard](images/demo_regression_model_leaderboard.png)

* **Classification**

![Classification Model Leaderboard](images/demo_classification_model_leaderboard.png)

* **Clustering**

![Clustering Model Leaderboard](images/demo_clustering_model_leaderboard.png)

##### Download Best Model

The app allows you to download the best-performing machine learning model for further use.

![Download Model](images/demo_download_model.png)

##### Model Inference

The app provides settings for obtaining predictions from the best model saved.

* **Regression**

![Regression Model Predictions](images/demo_regression_model_predictions.png)

* **Classification**

![Classification Model Predictions](images/demo_classification_model_predictions.png)

* **Clustering**

![Clustering Model Predictions](images/demo_clustering_model_predictions.png)

---

[Support the project](https://buymeacoffee.com/jjespinozag)

## License

MIT. See [LICENSE](LICENSE).
