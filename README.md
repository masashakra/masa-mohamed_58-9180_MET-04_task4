# Task 4: Synthesize the bookings

CSEN1095 Data Engineering · German University in Cairo (GUC)

- **Name:** Masa Mohamed El Shakra
- **ID:** 58-9180
- **Major / lab:** MET-04

## What is in this repository

| File | What it is |
|---|---|
| `task4.ipynb` | The notebook, saved with its outputs. It runs top to bottom. |
| `bookings.csv` | The real (seed) bookings, unchanged: 259 bookings over 61 days. |
| `requirements.txt` | The Python packages the notebook needs (Python 3.12). |

The notebook learns a small model from `bookings.csv` (bookings per day, club shares, cancel rate and each club's totals), then generates fake bookings: a Poisson number of bookings per day, each with a club, a total and a status drawn from the real data. Every draw uses one generator, `np.random.default_rng(seed)`, with `SEED = 42`.

## How to run

```bash
python3.12 -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Open `task4.ipynb`, select the `.venv` kernel and run all cells.
