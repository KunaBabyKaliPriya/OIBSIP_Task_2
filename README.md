# Customer Segmentation Analysis — UrbanCart Loyalty Members
**Oasis Infobyte · Data Analytics Internship · Task 2**
*Author: Kali Priya*

---

## 1. What this project is

UrbanCart is a (fictional) mid-sized e-commerce retailer. Its marketing team
sends the **same** campaigns to every loyalty member, which wastes budget on
low-intent shoppers and under-rewards the best ones.

This project uses **K-Means clustering** on a behaviour-rich dataset of 320
members to discover natural customer groups and turn each group into a clear
business action.

## 2. Why I built it the way I did

Most Mall-Customer notebooks online cluster on just *income* and *spending
score*. I deliberately added two more behavioural fields — **VisitsPerMonth**
and **AvgBasketValue\_\$** — so the clusters separate engagement from raw
spending power. That extra dimension is what lets us spot the
*high-income-but-low-spending* "Cautious High-Earners" segment that a 2-feature
model would miss.

## 3. Project structure

```
KaliPriya_Task2/
├── data/
│   ├── urbancart_customers.csv            ← raw dataset
│   ├── urbancart_customers_segmented.csv  ← created when notebook is run
│   └── cluster_profile.csv                ← centroid summary
├── notebook/
│   └── Customer_Segmentation_Analysis.ipynb
├── images/                                ← all charts as PNG
├── README.md
├── requirements.txt
└── insights.txt
```

## 4. Tech stack

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-Learn · Jupyter

## 5. How to run

```bash
# 1. Clone / unzip and enter the folder
cd KaliPriya_Task2

# 2. (Recommended) create a virtual environment
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter and open the notebook
jupyter notebook notebook/Customer_Segmentation_Analysis.ipynb
```

Then run the cells **top-to-bottom** (Shift+Enter). The notebook is split into
12 phases — each cell has its own explanation and observation.

> Don't have Jupyter? `pip install notebook` (already in requirements.txt).
> Prefer VS Code? Just open the `.ipynb` file — VS Code renders notebooks natively.

## 6. Project phases (high level)

1. **Planning** — business problem, objectives, key questions
2. **Dataset understanding** — schema, column dictionary, issues
3. **Data cleaning** — duplicates, missing values, outlier sanity-check
4. **EDA** — age, income, spending, gender, purchase behaviour, correlations
5. **Feature engineering** — selecting 4 features, standardising them
6. **K-Means** — elbow method → chose k = 5
7. **Cluster visualisation** — income/spending, age/spending, cluster sizes
8. **Business interpretation** — named personas per cluster
9. **Recommendations** — concrete actions per persona
10. **Documentation** — this file, requirements, insights
11. **LinkedIn content** — see `insights.txt`
12. **Demo video script** — see `insights.txt`

## 7. Headline findings

- Five clearly separated segments emerge — the **Premium Loyalists** are only
  ~16 % of members but command the largest baskets.
- A **"Cautious High-Earners"** group (~19 %) shows high income with the
  lowest spending score — the biggest untapped revenue opportunity.
- Gender is **not** a useful segmentation axis here; behavioural features carry
  the signal.

Full per-cluster recommendations are in the notebook (Phase 8 & 9) and in
`insights.txt`.

## 8. Notes about the dataset

The dataset is **synthetic** — generated with a fixed random seed for
reproducibility — but designed to mirror realistic loyalty-program distributions
(roughly normal age/income, behaviour correlations, a few injected
missing/duplicate rows so the cleaning phase has real work to do).
This keeps the project original and free of any third-party data licensing.

---
*Submitted for the Oasis Infobyte Data Analytics Internship · 2026*
