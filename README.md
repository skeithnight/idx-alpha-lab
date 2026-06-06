# idx-alpha-lab

**idx-alpha-lab** is the standalone quantitative research repository for the AI-Powered IDX Trading Intelligence Platform. It is strictly dedicated to offline alpha discovery, factor evaluation, and strategy backtesting for the Indonesian Stock Exchange (IDX).

## Core Principles
1. **No Forward-Filling OHLCV**: OHLCV data is never forward-filled to prevent false trading opportunities on halted or delisted stocks. Fundamental and Macro data may be forward-filled strictly according to their reporting cadences.
2. **No Look-Ahead Bias**: All feature engineering is rigorously tested to ensure `shift(1)` compliance.
3. **Strict Validation**: All factors must pass Information Coefficient (IC) and Quantile monotonicity tests in Alphalens before entering the Meta-Learner or ensemble composite.
4. **Fast Vectorized Backtesting**: `vectorbt` is the primary backtesting engine.

## Repository Structure
- `configs/`: YAML configurations for base environment, research logic, and backtester params.
- `data/`: Raw and processed parquet datasets (Excluded from VC).
- `idx_alpha/`: The core Python package containing data contracts, feature registry, label generation, and models.
- `mlflow_runs/`: Local MLflow experiment tracking.
- `notebooks/`: The standardized 8-step Jupyter workflow.
- `tests/`: High-coverage `pytest` suite ensuring logic safety.

## Getting Started

1. **Create Virtual Environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. **Install Dependencies**
   Install the package and its development dependencies in editable mode:
   ```bash
   pip install -e ".[dev]"
   ```

3. **Launch the Lab**
   ```bash
   jupyter lab
   ```

## Development Standards
- **Formatting**: We use `black`.
- **Linting**: We use `flake8`.
- **Testing Coverage Targets**:
  - `idx_alpha/data/`: 90%
  - `idx_alpha/data/loaders/`: 95%
  - `idx_alpha/features/`: 95%

## Notebook Workflow
1. `01_data_quality.ipynb`
2. `02_factor_research.ipynb`
3. `03_factor_ic_analysis.ipynb`
4. `04_factor_combination.ipynb` (Weighted composite -> XGBoost Meta-learner)
5. `05_walk_forward.ipynb`
6. `06_backtest.ipynb` (VectorBT simulation)
7. `07_monte_carlo.ipynb`
8. `08_final_tearsheet.ipynb`
# idx-alpha-lab
