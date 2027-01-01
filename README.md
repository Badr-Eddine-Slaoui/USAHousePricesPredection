# USA House Prices Prediction (HousePredict)

**Applied machine learning · Regression · REST API**

An end-to-end machine learning prototype designed to estimate residential property market values in King County, USA. The project incorporates an end-to-end data pipeline: exploratory data analysis, feature engineering, linear regression model training and evaluation, an asynchronous FastAPI backend service, and a modern glassmorphic web interface.

---

## Architecture Overview

```text
USAHousePricesPredection/
├── kc_house_data.csv        # King County housing dataset (21k+ records)
├── train.py                 # Data preprocessing, feature engineering & model training
├── model.joblib             # Serialized trained scikit-learn LinearRegression model
├── api/
│   ├── __init__.py          # API package marker
│   ├── model.py             # Pydantic schema for request validation (HouseFeatures)
│   └── main.py              # FastAPI application and /predict endpoint
├── frontend/
│   ├── index.html           # Modern UI with responsive property details form
│   ├── style.css            # Dark mode glassmorphism styling, ambient orbs & animations
│   └── script.js            # Dynamic form handling, API integration & price formatting
└── .gitignore               # Excludes virtualenvs, bytecode, and temporary files
```

---

## Features & Highlights

- **Comprehensive Feature Engineering**:
  - Temporal decomposition: parses sale date to extract `sale_year` and `sale_month`.
  - Property age: computes `house_age = sale_year - yr_built`.
  - Renovation indicator: derives binary `was_renovated` flag from `yr_renovated`.
  - Spatial and room ratios: calculates `sqft_per_bedroom`, `sqft_per_bathroom`, and `lot_size_per_sqft`.
- **Model Evaluation**:
  - Linear Regression baseline evaluated on an 80/20 train/test split.
  - Metrics tracked: Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R² Score.
  - Feature coefficient and intercept explainability.
- **REST API prototype**:
  - Built with **FastAPI** and **Pydantic** for automatic input validation and serialization.
  - Runtime feature transformation mirrors training pipeline logic.
  - CORS middleware is not currently configured; see the integration audit below.
- **Modern User Interface**:
  - Responsive multi-section form covering basic details, property quality, construction specs, coordinates, and neighborhood metrics.
  - Glassmorphic card design with subtle micro-animations and loading spinners.
  - Formatted currency presentation using the JavaScript Internationalization API (`Intl.NumberFormat`).

---

## Tech Stack

- **Machine Learning & Data Processing**: Python 3, Pandas, NumPy, Scikit-Learn, Joblib
- **API & Backend**: FastAPI, Uvicorn, Pydantic
- **Frontend**: HTML5, TailwindCSS (CDN), Vanilla CSS3, Modern JavaScript (ES6+)

---

## Getting Started

### 1. Prerequisites
- Python 3.10+
- Git; a static file server (Python's built-in server is sufficient)

### 2. Environment Setup

Clone the repository, then create and activate a Python virtual environment:

```bash
git clone https://github.com/Badr-Eddine-Slaoui/USAHousePricesPredection.git
cd USAHousePricesPredection
```

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the required dependencies:

```bash
pip install pandas numpy 'scikit-learn>=1.4' joblib fastapi uvicorn pydantic
```

### 3. Model Training

Train the regression model and regenerate `model.joblib` from the checked-in CSV. The training script prints MAE, MSE, RMSE and R²; no verified numerical benchmark is committed. Train and serve with the same dependency versions. Only load trusted Joblib artifacts: loading an untrusted serialized model can execute code.

```bash
python train.py
```

### 4. Running the API

Start the FastAPI application with Uvicorn:

```bash
uvicorn api.main:app --reload --host 127.0.0.1 --port 8000
```

The interactive API documentation (Swagger UI) will be available at:
- `http://127.0.0.1:8000/docs`

### 5. Launching the Frontend

Serve the `frontend/` directory using any static file server (such as Python's HTTP server or VS Code Live Server):

```bash
# Using Python's built-in HTTP server on port 5500
python3 -m http.server 5500 --directory frontend
```

Open your browser and navigate to `http://localhost:5500`. The form is currently a UI preview: its cross-origin request and expected response key need the fixes described below. For inference before those fixes, use Swagger UI at `/docs` or a direct HTTP client.

---

## API Endpoints

The implemented application route is `POST /predict`. FastAPI also exposes `/docs`, `/redoc` and `/openapi.json`; no custom root health endpoint is implemented.

### `POST /predict`
Predicts property market value based on input features.

**Sample Request Body:**
```json
{
  "bedrooms": 3,
  "bathrooms": 2.5,
  "sqft_living": 1800,
  "sqft_lot": 5000,
  "floors": 1.5,
  "waterfront": 0,
  "view": 0,
  "condition": 3,
  "grade": 7,
  "sqft_above": 1800,
  "sqft_basement": 0,
  "yr_built": 1990,
  "yr_renovated": 0,
  "zipcode": 98103,
  "lat": 47.68,
  "long": -122.35,
  "sqft_living15": 1700,
  "sqft_lot15": 5000,
  "date": "2014-10-13T00:00:00"
}
```

**Illustrative response (actual values depend on the trained model):**
```json
{
  "price": 542310.45
}
```

---

## Source audit and next steps

| Priority | Finding | Recommended follow-up |
|---|---|---|
| High | `api/main.py` returns `price`, but `frontend/script.js` reads `predicted_price`. | Align the response contract and add an API/UI integration test. |
| High | API has no CORS middleware and the frontend is served on a different origin. | Configure explicit permitted development origins or serve the UI through the same origin. |
| Medium | Pydantic validates types but not realistic ranges or consistency between property attributes. | Add bounds and cross-field validation; test invalid requests. |
| Medium | The frontend endpoint is hard-coded to localhost. | Make the API base URL configurable. |
| Medium | No pinned dependency manifest or automated test suite is tracked. | Add reproducible dependencies and training/inference contract tests. |
| Medium | Random train/test split does not establish geographic or time-based generalization. | Evaluate with temporal or spatial splits before interpreting estimates outside King County. |

The dataset and model are a historical regression demonstration, not a validated current property valuation tool. Predictions can be implausible outside the training distribution. Static source review only; the model, browser integration and runtime were not executed in this overhaul.

## Project metadata

- **Skills:** Regression, exploratory data analysis, feature engineering, REST API development, input validation, HTML/CSS/JavaScript
- **Dataset:** tracked `kc_house_data.csv`, King County housing data. Source provenance and data reuse terms should be confirmed separately.
- **Model:** ordinary least-squares linear regression, 25 input features after engineering, random 80/20 split with seed 42.

## License

The previous README identifies MIT; however, no standalone license file or GitHub-detected license was found on the reviewed default branch. This documentation update does not grant, change or revoke licensing rights. Confirm the intended license with the repository owner before redistribution.
