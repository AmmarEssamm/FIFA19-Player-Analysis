# FIFA 19 Player Analysis

What separates a €100M player from a squad player? This analysis of the FIFA 19 player dataset (18,207 players, 651 clubs, 164 nationalities) looks at how rating, age, position, and wages connect.

## Key findings (computed from `fifa_eda.csv`)

- **Average age 25.1** across 18,207 players; the top rating is **94** (Messi, Cristiano Ronaldo), followed by Neymar Jr (92)
- **Wages track rating only loosely:** correlation between wage and Overall is **0.57** — reputation and position move pay as much as pure rating
- **Forwards get paid:** right/left forwards (RF/LF) top the average-wage table by position
- The dataset spans 651 clubs and 164 nationalities, making it a clean base for squad-building and value-for-money questions

## Data & tools

- **Data:** FIFA 19 player dataset (Kaggle) — `fifa_eda.csv` (place next to the notebook)
- **Tools:** Python, pandas, NumPy, matplotlib, seaborn

## How to run

```bash
pip install -r requirements.txt
jupyter notebook FIFA19_Player_Analysis.ipynb
```

## Why it matters

Player valuation is where football analytics meets finance: wage efficiency (rating per euro), age curves, and position premiums are exactly the questions recruitment teams ask. This project is the player-level complement to event-data work (pass networks, pressure zones, shot maps).
