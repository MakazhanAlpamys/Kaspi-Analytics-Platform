# Kaspi Analytics Platform

A web app for analysing about 210,000 products from the Kaspi.kz marketplace: catalogue exploration, category and brand analytics, niche and competition analysis, and a sales-prediction model. 14 pages, 18 API endpoints, dark and light themes.

![Kaspi Analytics Platform](image.png)

A recorded walkthrough is in [demo.mp4](https://github.com/MakazhanAlpamys/Kaspi-Analytics-Platform/raw/main/demo.mp4).

## Features

- **Dashboard:** KPIs, ABC analysis, top categories and brands.
- **Catalogue:** search, filters, sorting, CSV/XLSX export.
- **Categories and brands:** revenue, prices, ratings, scatter plots, radar comparison.
- **Niche finder:** market niches with low competition.
- **Competition:** monopolies and seller distribution.
- **Time analysis:** how listings were added over time, weak products.
- **Correlations:** heat map of relationships between metrics.
- **Product comparison:** up to 5 products side by side.
- **Sales prediction:** gradient-boosting model (R² = 0.68).
- **Price calculator:** price niches and gap analysis.
- **ABC / Pareto:** the 80/20 rule and A/B/C classes.
- **What to sell:** category recommendations from the model.

## Layout

```
backend/
  main.py            FastAPI server (18 endpoints)
  train_model.py     trains the model
  model.joblib       trained GradientBoosting model
  encoders.joblib    label encoders for categories and brands
  kaspi.csv          dataset (210,000 products)
frontend/
  src/app/           one folder per page (products, categories, brands, niches,
                     competition, time, correlation, compare, predict, calculator,
                     pareto, recommender, product/[code])
```

## Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Recharts |
| Backend | FastAPI, pandas, NumPy |
| ML | scikit-learn (GradientBoostingRegressor), joblib |
| Export | CSV, XLSX (openpyxl) |

## Run

Requires Python 3.10+ and Node.js 18+.

```bash
git clone https://github.com/MakazhanAlpamys/Kaspi-Analytics-Platform.git
cd Kaspi-Analytics-Platform

# backend
cd backend
pip install -r requirements.txt
python train_model.py   # train the model once
python main.py          # API on http://localhost:8000

# frontend (second terminal)
cd frontend
npm install
npm run dev             # http://localhost:3000
```

## API

| Method | Path | Description |
|---|---|---|
| GET | `/api/dashboard` | KPIs, ABC, top categories and brands |
| GET | `/api/products` | Catalogue with filters and pagination |
| GET | `/api/filters` | Category and brand lists for filters |
| GET | `/api/categories/{name}` | Category analytics |
| GET | `/api/brands/{name}` | Brand analytics |
| GET | `/api/brands/compare` | Compare up to 5 brands |
| GET | `/api/product/{code}` | Product page with similar products |
| GET | `/api/products/compare` | Compare up to 5 products |
| POST | `/api/predict` | Sales prediction |
| GET | `/api/niches` | Market niches |
| GET | `/api/competition` | Competition analysis |
| GET | `/api/time-analysis` | Time analysis |
| GET | `/api/correlation` | Correlation matrix |
| GET | `/api/search` | Global search |
| GET | `/api/export/products` | CSV/XLSX export |
| GET | `/api/price-calculator` | Price gap analysis |
| GET | `/api/abc-pareto` | ABC / Pareto analysis |
| GET | `/api/recommender` | Category recommendations |

## Model

- Algorithm: GradientBoostingRegressor.
- Features: category, brand, price, number of sellers.
- Target: log(sale_qty + 1).
- Metric: R² = 0.68 on the dataset of about 210,000 products.

## Dataset columns

`product_code`, `product_name`, `category_name`, `_category_name` (parent category), `brand_name`, `sale_price` (KZT), `sale_qty`, `sale_amount` (KZT), `product_rate` (0-5), `review_qty`, `merchant_count`, `amount_abc` (1=A, 2=B, 3=C), `created_dt`, `last_sale_date`.
