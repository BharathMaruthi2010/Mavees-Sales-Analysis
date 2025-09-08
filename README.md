# Mavees — Power BI Dashboard

**Mavees dashboard**: interactive Power BI report showing sales, customers, regional performance, returns, brand & store KPIs.

#example

<img width="1049" height="588" alt="Screenshot 2025-09-08 133831" src="https://github.com/user-attachments/assets/b355dfd6-055f-4946-b6ea-3fa227b8057a" />


![Preview screenshot](docs/screenshots/preview1.png)

## Table of contents
- [About](#about)
- [Files](#files)
- [Getting started](#getting-started)
- [Data](#data)
- [How to open / refresh](#how-to-open--refresh)
- [Measures & KPIs](#measures--kpis)
- [Contributing](#contributing)
- [License](#license)

## About
Short description: this dashboard is built for Mavees to analyze monthly sales, customer cohorts, returns and store-level profitability.

## Files
- `dashboard/mavees-dashboard.pbit` — Power BI template (recommended)
- `dashboard/mavees-dashboard.pbix` — full pbix (if included)
- `data/sample_data.csv` — reduced dataset to test the report locally
- `docs/screenshots/` — preview images
- `scripts/` — ETL scripts to prepare data

## Getting started
Prerequisites:
- Power BI Desktop (latest stable)
- (Optional) Git & Git LFS if cloning this repo

To open:
1. Download/clone the repo.
2. Open `dashboard/mavees-dashboard.pbit` in Power BI Desktop.
3. When prompted, point the queries to `data/sample_data.csv` (or configure your database connection).

## Data
Describe the original data source(s): e.g., `SQL Server (SalesDB)`, `CSV exports`, etc.

**Sample data** is provided in `data/sample_data.csv` for testing. See `data/data_dictionary.md` for field descriptions.

## How to open & refresh
- Open the template `.pbit` and provide credentials for your source.
- If using local CSV: go to **Transform Data → Data source settings** and change the path to `data/sample_data.csv`.
- To refresh visuals: Home → Refresh.

## Measures & KPIs
- **Revenue**: [your measure definition or DAX snippet]
- **New vs Returning Customers**: [brief description — optionally add DAX in `docs/measures.md`]
- **Customer Lifetime Value (CLV)**: formula/approach used

## Contributing
If you'd like to contribute, please:
1. Fork the repo
2. Branch from `main` with `feature/your-feature`
3. Open a Pull Request with a clear description

## License
Choose a license and replace this section. Example: MIT — see `LICENSE` file.

## Contact

Your name — email@example.com
