# **Modeling Decision Log**

## **Why keep multiple metric families?**
MAE supports inventory unit interpretability; MAPE/sMAPE support cross-title normalization; WMAPE supports portfolio-weighted governance; MASE supports baseline-relative performance.

## **Why modularize away from notebook code?**
Notebook cells mix narrative, plotting, and training side effects. Extracting reusable logic into `src/` enables unit tests, deterministic interfaces, and cleaner CI workflows.

## **Why not package full LSTM/SARIMA stacks in src now?**
The objective is portfolio-grade engineering clarity with lean dependencies. The notebook still contains those experiments; src provides the reproducible core and extensible contracts.