# **Reproducibility Runbook**

## **Environment**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## **Test**
```bash
pytest -q
```

## **Notebook**
Original notebook remains unchanged under `notebooks/`. Update path references to your local data directory when running outside Colab.

## **Determinism**
Use `src.utils.runtime.set_random_seed(42)` before model fitting for deterministic stochastic components.