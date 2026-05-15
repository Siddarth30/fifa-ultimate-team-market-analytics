# FIFA Ultimate Team Market Analytics

Predicting Card Prices and Identifying Mispriced Cards in EA FC / FIFA Ultimate Team

## Overview

This project analyzes the FIFA Ultimate Team (FUT) player-card market using data analytics and machine learning. It asks: **can player-card attributes explain FUT market prices, and can machine learning identify potentially undervalued or overvalued cards?**

The analysis covers data cleaning, exploratory data analysis, baseline linear regression models, a Random Forest model, feature importance analysis, and a model-based valuation (undervalued/overvalued) analysis.

## Repository Structure

```
.
├── FIFA_Ultimate_Team_Market_Analytics.ipynb   # Full analysis notebook (Colab/Jupyter)
├── FIFA Ultimate Team Market Analytics.pptx    # Presentation deck
├── eafc24_players_2024-06-07.csv               # Dataset
└── README.md
```

## Dataset

`eafc24_players_2024-06-07.csv` contains 22,581 EA FC / FIFA Ultimate Team player-card observations across 27 variables, including rating, position, card version, workrates, gameplay stats, popularity, and market price.

## Method

1. **Data cleaning** — Cards with `Price = 0` (60.1% of the dataset, 13,564 cards) were excluded as not actively traded, leaving 9,017 market-active cards.
2. **Log transformation** — `Price` is heavily right-skewed (max ~8.2M, median 0 pre-filter), so `log_price = log(1 + Price)` was used as the modeling target.
3. **EDA** — Examined price distribution, rating vs. price, price by card version, and price by position.
4. **Linear Regression** — Baseline OLS models using `Rating` alone, then `Rating + Skills_Star + Weak_Foot_Star + Popularity`.
5. **Random Forest** — Nonlinear model trained on encoded categorical features (`Main_Position`, `Card_Version`, workrates, `Gender`) plus numeric attributes, after dropping identifier/text columns (`Name`, `Club`, `Nation`, `League`, etc.) and cleaning `Price_Variation` and `Height`.
6. **Feature importance** — Ranked drivers of predicted price.
7. **Valuation analysis** — Converted predictions back to price scale and computed `price_gap = predicted_price - actual_price` to flag potentially undervalued (positive gap) and overvalued (negative gap) cards.

## Key Results

| Model | R² |
|---|---|
| Linear Regression — Rating only | 0.621 |
| Linear Regression — Rating + Skills + Weak Foot + Popularity | 0.642 |
| Random Forest | 0.840 |

- Rating is the dominant predictor of price, but explains only part of the variation — card version, popularity, and in-game stats meaningfully move price beyond rating alone.
- Linear Regression residuals show clear non-random structure, indicating nonlinearity and missing feature interactions — motivating the move to Random Forest.
- Random Forest captures the overall pricing pattern well (R² = 0.840), though spread remains among lower/mid-priced cards, suggesting some market factors (meta relevance, rarity, hype, supply/demand) aren't captured by the available attributes.

## Limitations

Predicted "undervalued"/"overvalued" labels are model-based estimates, not guarantees. Some elite cards appear "overvalued" simply because the model doesn't account for gameplay meta, rarity, community hype, or real-time supply and demand.

## Running the Notebook

The notebook was built for Google Colab:

1. Open `FIFA_Ultimate_Team_Market_Analytics.ipynb` in Google Colab (or Jupyter with the CSV in the same directory).
2. If running in Colab, run the upload cell and select `eafc24_players_2024-06-07.csv` when prompted.
3. If running locally in Jupyter, replace the upload cell with:
   ```python
   df = pd.read_csv("eafc24_players_2024-06-07.csv")
   ```
4. Run all cells top to bottom.

**Requirements:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels`, `scikit-learn`.

```
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn
```

## Author

Siddarth Bakshi
