# Setup Guide

## Backend

```bash
git clone https://github.com/sonina-marina/Decision-Support-System-for-Marketplace-Pricing-Strategy-Backend
cd dss_backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

alembic upgrade head

uvicorn src.main:app --reload
```

<!-- TODO: list required environment variables (database connection, JWT secret, etc.) -->

## Frontend

```bash
git clone https://github.com/sonina-marina/Decision-Support-System-for-Marketplace-Pricing-Strategy-Frontend
cd dss_frontend
npm install
npm run dev
```

The app runs at `http://localhost:5173`, the backend at `http://localhost:8000`.

## Usage walkthrough

1. Register or sign in.
2. Create a store - give it a name and pick its currency.
3. Add a product - name, category, price, cost, and sales-funnel data.
4. Open the product page and click **Calculate metrics** to get its unit economics.
   - Metrics highlighted in red are outside the normal range for that metric - click the status badge to read why it can happen and what to do about it.
   - After a few calculations, expand the calculation history to compare past results.
5. Use the **Calculator** for a one-off estimate that isn't saved, or the **Scenarios** page to compare two pricing variants side by side.
6. Generate a report for the stores you choose.

<!-- TODO: link a demo video once recorded -->
