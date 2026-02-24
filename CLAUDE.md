# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Project Overview

This is a single-file Streamlit web application for interactive machine learning model building. Users can upload a CSV dataset (or use the built-in example), configure a Random Forest Regressor via sidebar controls, train the model, and then download results and visualize performance metrics.

The live demo is deployed at: https://ml-model-builder-template.streamlit.app/

## Repository Structure

```
buyld-ai/
├── streamlit_app.py          # Entire application — single source file (249 lines)
├── requirements.txt          # Python dependencies
├── README.md                 # Project readme (currently a starter template)
├── .streamlit/
│   └── config.toml           # Streamlit UI theme configuration
└── .devcontainer/
    └── devcontainer.json     # VS Code / GitHub Codespaces dev environment
```

There are no subdirectories, modules, packages, tests, or CI/CD pipelines.

## Running the App

### Local development

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

The app runs at `http://localhost:8501`.

### Dev container (VS Code / GitHub Codespaces)

Open the repo in VS Code with the Dev Containers extension. The container will:

1. Install all `requirements.txt` dependencies automatically.
2. Start the Streamlit server via `postAttachCommand`.
3. Forward port `8501` and open a preview automatically.

Dev container config: `.devcontainer/devcontainer.json`
Base image: `mcr.microsoft.com/devcontainers/python:1-3.11-bullseye` (Python 3.11)

## Dependencies

Pinned in `requirements.txt`:

| Package | Version | Purpose |
|---|---|---|
| `streamlit` | `==1.29.0` | Web UI framework |
| `pandas` | `>=1.3.0` | DataFrame / CSV handling |
| `scikit-learn` | latest | `RandomForestRegressor`, train/test split, metrics |
| `altair` | `>=4.0` | Declarative charts (bar chart, scatter plot) |

`numpy` and `zipfile` are used implicitly (numpy pulled by pandas/sklearn; zipfile is stdlib).

## Application Architecture

The entire application lives in `streamlit_app.py`. There is no backend, no database, and no API layer. Everything is stateless and in-memory per Streamlit session.

### Data flow

```
User action (sidebar widget change / file upload)
    └─> Streamlit reruns streamlit_app.py top-to-bottom
            ├─> Sidebar: collect data source + hyperparameters
            ├─> If data present:
            │       ├─> Load DataFrame from upload or GitHub URL
            │       ├─> Split X (all cols except last) / y (last col)
            │       ├─> train_test_split()
            │       ├─> Fit RandomForestRegressor
            │       ├─> Compute MSE + R² on train and test sets
            │       ├─> Write CSVs to disk, zip them
            │       └─> Render metrics, charts, download button
            └─> Else: show upload prompt
```

### Key sections of `streamlit_app.py`

| Lines | Section | Description |
|---|---|---|
| 1–9 | Imports | stdlib + data science stack |
| 11–33 | Page config & About | Page title, icon, expander with app description |
| 36–81 | Sidebar | Data input (upload / example toggle) + all model hyperparameters |
| 83–142 | Model pipeline | Data prep, split, fit, predict, evaluate (inside `st.status`) |
| 144–189 | Input data display | Dataset metrics, expandable dataframes, ZIP download |
| 191–215 | Model results | Parameters, performance table, feature importance bar chart |
| 217–244 | Prediction results | Actual vs predicted table + scatter plot |
| 247–249 | Fallback | Warning shown when no data is loaded |

### Data conventions

- **Feature columns**: all columns except the last one (`df.iloc[:, :-1]`)
- **Target column**: the last column (`df.iloc[:, -1]`)
- Uploaded CSV must have a header row and numeric feature columns
- Example dataset: Delaney solubility dataset with molecular descriptors, fetched from GitHub

### Hyperparameters exposed in the sidebar

| Parameter | Type | Default | scikit-learn arg |
|---|---|---|---|
| Data split ratio | slider (10–90, step 5) | 80% train | `test_size` |
| `n_estimators` | slider (0–1000, step 100) | 100 | `n_estimators` |
| `max_features` | select_slider | `all` (→ `None`) | `max_features` |
| `min_samples_split` | slider (2–10) | 2 | `min_samples_split` |
| `min_samples_leaf` | slider (1–10) | 2 | `min_samples_leaf` |
| `random_state` | slider (0–1000) | 42 | `random_state` |
| `criterion` | select_slider | `squared_error` | `criterion` |
| `bootstrap` | select_slider | `True` | `bootstrap` |
| `oob_score` | select_slider | `False` | `oob_score` |
| `sleep_time` | slider (0–3 s) | 0 | UI pacing only |

> `max_features = 'all'` maps to scikit-learn's `max_features=None` (use all features).

### UI theme (`.streamlit/config.toml`)

```toml
[theme]
primaryColor       = "#F63366"   # Pink/red accent
backgroundColor    = "#FFFFFF"   # White
secondaryBackgroundColor = "#F0F2F6"  # Light gray sidebar
textColor          = "#262730"   # Near-black
font               = "sans serif"
```

Do not change theme values without also updating this file.

## Caching

The `@st.cache_data` decorator is applied to `convert_df()`, which encodes the example CSV to UTF-8 bytes. This prevents redundant encoding on every rerender.

No other caching is in place. The model is retrained on every parameter change (Streamlit reruns the full script).

## File artifacts written to disk

When the model runs, the app writes these files to the **working directory** (next to `streamlit_app.py`):

- `dataset.csv`, `X_train.csv`, `y_train.csv`, `X_test.csv`, `y_test.csv`
- `dataset.zip` (contains all five CSVs)

These are ephemeral scratch files used for the download button and are overwritten on each run. They are not tracked by git and should be added to `.gitignore` if needed.

## Testing

There are no automated tests. No pytest, unittest, or any test framework is configured.

If adding tests, use `pytest` and place test files in a `tests/` directory.

## Deployment

The app is deployed to **Streamlit Community Cloud** from the `main` branch.
Deployment is triggered by pushing to `main` — there is no CI/CD pipeline or GitHub Actions workflow.

## Development Conventions

### Python style

- No strict linting config is present; follow PEP 8.
- The codebase uses snake_case for variables and functions.
- Streamlit widget variables are prefixed with `parameter_` when they correspond to model hyperparameters.

### Adding new features

- Keep changes inside `streamlit_app.py` unless complexity justifies splitting into modules.
- Follow the existing sidebar section pattern: `st.header` → `st.subheader` → `st.expander` for parameter groups.
- Any new chart should use Altair for consistency with existing visualizations.
- New model types should follow the same `st.status` pipeline pattern.

### Modifying dependencies

Update `requirements.txt` and test locally before committing. Pin major versions for stability (e.g., `streamlit==1.29.0`).

### What NOT to do

- Do not add a backend server or REST API — Streamlit handles the UI/server boundary.
- Do not persist state in a database — the app is intentionally stateless.
- Do not import heavy libraries (e.g., TensorFlow, PyTorch) without confirming they are needed; keep the dependency footprint small.
- Do not write files outside the working directory — disk writes are already ephemeral.
