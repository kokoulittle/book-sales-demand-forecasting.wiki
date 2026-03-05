
**# System Architecture**

**## Design Goals**
- Deterministic preprocessing.
- Clear boundaries between feature engineering, modeling, and evaluation.
- Testable units with minimal runtime assumptions.

**## Module Map**
- `src/data`: ingestion and schema contracts.
- `src/features`: lag and calendar transformations.
- `src/models`: forecasting baselines and lightweight supervised model.
- `src/evaluation`: portfolio-relevant metrics.
- `src/utils`: run-time reproducibility helpers.

**## Execution Flow**
1. Load and validate data.
2. Build supervised lagged frame.
3. Split by horizon.
4. Train model(s).
5. Score with MAE/MAPE/sMAPE/WMAPE/MASE.
