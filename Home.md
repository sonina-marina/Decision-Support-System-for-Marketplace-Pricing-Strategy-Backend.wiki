# PriceLens

**A decision-support system for marketplace pricing, built on unit economics metrics.**

▶️ [Watch Project Overview on YouTube](https://youtu.be/Itb55IXwvz0?si=TypxJau-3-aq8Yh1)

Sellers on marketplaces enter data about a product, its costs, and sales funnel parameters. PriceLens calculates unit economics metrics, helps identify problem spots in pricing, and lets sellers model alternative pricing scenarios before applying any decision in the real marketplace.

## Why it matters

Built-in marketplace analytics is usually limited to basic statistics - views, orders - and doesn't show whether a specific product is actually profitable after all real costs: platform commission, logistics, advertising, returns. Many sellers don't have a background in economics, which makes pricing decisions harder in a highly competitive environment.

PriceLens applies a unit economics approach: if a single sold unit is profitable, the whole business is very likely profitable too; if a unit is unprofitable, that's a signal to revisit price, costs, or the promotion strategy - before the problem becomes visible in overall revenue.

Target user: marketplace sellers who need to understand how different factors affect a product's profitability and make informed pricing decisions.

## Features

### Implemented
- User registration and login
- Unit economics calculation per product: Conversion, CAC, CPA, LTC, CM, LTV, ROI
- Calculation history saved per product
- Real-time "what-if" calculator - no need to save data, works with an existing product or fully custom numbers
- Pricing scenario modeling - side-by-side comparison of two variants with a delta for every metric
- Automatic warnings for problem zones: unprofitability, low margin, ad spend disproportionate to margin, high share of operating costs
- In-app reference material explaining the domain and every metric
- Report generation (Excel)
- Store and product management, products grouped by store, multi-currency support (USD/EUR/RUB)
- Multilingual interface (Russian/English)
- Light and dark theme

### In progress
- Adding products via Excel import
- Marketplace API integration
- Price selection under given constraints or a target profit
- Charts/visualizations for metrics and their history
- Sensitivity analysis - which factors affect profit the most
- Report generation in different forms with configurable content
- Highlighting problem products and surfacing them on a dedicated page as a recommendation
- Comparing more than two products at once
- Break-even point as a standalone metric
- Role-based access restrictions on the frontend (the backend already issues a role claim; the UI doesn't yet act on it)
- Custom, user-defined metrics
- Custom, user-defined product attributes

## Tech stack

**Frontend:** React, TypeScript, Vite, Tailwind CSS, React Router, react-i18next, lucide-react
**Backend:** Python, FastAPI, SQLAlchemy (async), PostgreSQL, Alembic, Pydantic, JWT authentication

See [Backend](Backend) and [Frontend](Frontend) for architecture details, and [Setup Guide](Setup-Guide) to run the project locally.

## Demo

<!-- TODO: link the walkthrough video here once recorded -->

## Wiki contents
- [Backend](Backend) - architecture, layers, domain model
- [Frontend](Frontend) - architecture, folder structure, key flows
- [Setup Guide](Setup-Guide) - installation, running locally, usage walkthrough
