# SME Financial Health Dashboard

An analytics dashboard that highlights the financial health of small and medium-sized enterprises (SMEs) by aggregating accounting data from Xero and surfacing actionable metrics calculated in Python.

## Features
- Consolidate Xero financial data into a single source of truth for SMEs.
- Calculate liquidity, profitability, efficiency, and growth metrics tailored to small businesses.
- Visualize performance trends to highlight early warning signs and opportunities.
- Provide configurable alert thresholds for proactive decision-making.

## Data Sources
- **Xero Accounting API** for balance sheet, profit and loss, cash flow, and invoice data.
- **Derived Metrics** computed in Python from raw ledger entries and transactions.

> Important: Handle all financial data in accordance with your organization's compliance and privacy policies. Use environment variables or a secrets manager to store Xero credentials.

## Tech Stack
- **Core Language:** Python 3.10+
- **Data Access:** Xero API (OAuth 2.0)
- **Analytics:** Pandas, NumPy
- **Visualization:** (e.g., Plotly, Dash, or Streamlit)

## Getting Started
1. **Clone the repository**
   ```bash
   git clone https://github.com/your-org/SME-Financial-Health-Dashboard.git
   cd SME-Financial-Health-Dashboard
   ```
2. **Create and activate a virtual environment**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\Activate.ps1
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
4. **Configure environment variables**
   - `XERO_CLIENT_ID`
   - `XERO_CLIENT_SECRET`
   - `XERO_REDIRECT_URI`
   - `XERO_TENANT_ID`

   Store secrets in `.env` (not committed) or your preferred secrets manager.

## Usage
- **Initialize data sync**: `python scripts/fetch_xero_data.py`
- **Recompute metrics**: `python scripts/calculate_metrics.py`
- **Launch dashboard**: `python app.py`

Adjust script names and entry points to match the implementation as the project evolves.

## Project Structure
```
SME-Financial-Health-Dashboard/
|-- app.py                 # Dashboard entry point
|-- scripts/
|   |-- fetch_xero_data.py # Ingest data from Xero API
|   `-- calculate_metrics.py
|-- data/
|   |-- raw/               # Source exports pulled from Xero
|   `-- processed/         # Derived datasets and metrics
|-- notebooks/             # Exploratory analysis and prototyping
`-- requirements.txt
```
_Update directory names as modules land in the repo._

## Testing
```bash
pytest
```
Add unit tests for new metrics and data transformations to maintain accuracy.

## Roadmap
- [ ] Automate OAuth token refresh and secure storage.
- [ ] Implement daily ETL scheduling.
- [ ] Expand dashboard visualizations for cash flow forecasting.
- [ ] Add KPI benchmarking against industry peers.

## Contributing
1. Fork the repository and create a feature branch.
2. Run tests and linters before submitting.
3. Open a pull request with a clear description of changes and validation steps.

## License
No license has been specified yet. If you intend to make the project open source, add a license file (e.g., MIT, Apache 2.0).

## Contact
For questions or collaboration requests, reach out to the maintainers or open an issue on GitHub.
