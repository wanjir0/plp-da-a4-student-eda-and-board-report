# plp-da-a4-student-eda-and-board-report
# Week 4: Exploratory Data Analysis and Data Storytelling

Two analyst engagements in one repository: **finding the story** (student performance EDA for a county education office) and **telling it** (a one-page board report and live dashboard for Duka Electronics).

## Repository structure

```
├── README.md
├── requirements.txt
├── generate_data.py        # student generator (seed 55) + Duka generator (seed 2026), unchanged
├── student_performance.csv # written by generate_data.py
├── duka_sales.csv          # written by generate_data.py
├── student_eda.ipynb       # Engagement 1
├── board_report.ipynb      # Engagement 2
├── dashboard.md            # Looker Studio link and screenshots
├── figures/                # EDA charts, before.png / after.png, dashboard screenshots
└── reports/
    └── duka_board_report.png
```

## How to run

1. Install the libraries: `pip install -r requirements.txt`
2. Generate the data: `python generate_data.py` (writes `student_performance.csv` and `duka_sales.csv`; both use fixed seeds, so the data is identical every time).
3. Open `student_eda.ipynb`, choose **Restart and run all**.
4. Open `board_report.ipynb`, choose **Restart and run all**. This writes `figures/before.png`, `figures/after.png` and `reports/duka_board_report.png`.

In Google Colab, clone the repo first (`!git clone <repo-url>` then `%cd <repo-name>`) and run step 2 from a cell with `!python generate_data.py`.

## Engagement 1: County education office

**Question.** A County Director of Education needs evidence on which learners are most at risk of poor performance, and what is associated with better results, to decide where to target a learner-support programme.

**Data.** 1,200 learners (one row per learner) with county, school type, gender, attendance rate, weekly study hours (assumed) and maths, English and science scores. The data is complete, with no missing values or duplicates.

**Method (`student_eda.ipynb`).** Five steps: Structure, Univariate, Bivariate, Multivariate and Hypotheses. I created `average_score` (mean of the three subjects) and `performance_band` (At Risk < 60, Meeting 60 to 74, Exceeding 75 and above), then used correlations, group comparisons, pivot tables across attendance bands and study-hour quartiles, and a fitted trend line of `average_score` on `study_hours`.

### Five key EDA insights

1. **About 1 in 12 learners is At Risk.** 99 of 1,200 (8.2%) average below 60; 56.0% are Meeting and 35.8% Exceeding.
2. **Study time is the strongest factor linked to scores.** Correlation with average score r = 0.70; the trend line gives about +2.1 points per extra study hour (R² = 0.495).
3. **Attendance matters too, independently.** r = 0.36 with average score, and attendance is unrelated to study hours (r = -0.03), so each adds its own information.
4. **School type shows the clearest gap.** Private learners score 5.5 points higher, and public learners are 94 of the 99 At Risk learners (10.9% vs 1.5%). The gap holds across every attendance band and study-hour quartile (adjusted gap about 5.9 points).
5. **County and gender do not separate learners.** County averages range only from 71.0 to 73.1 (not significant), and Nairobi's slightly higher At Risk share (9.2%) is consistent with chance. Girls and boys score the same on average.

**Recommendations.** (1) Target public-school learners with low attendance or low study time: 337 learners holding 86% of public At Risk learners. (2) Do not allocate funds by county or gender.

**Limitations.** These are associations, not causes. The data is simulated, has no dates and no unit for study hours, scores are capped at 100, and the straight trend line fails beyond about 18 study hours. See the Limitations section in `student_eda.ipynb`.

## Engagement 2: Duka Electronics board

**Question.** The CEO wants a single-page visual report on H1 2026 sales and a recommendation on where to focus in H2. Board members are non-technical and will read it on their phones.

**Data.** 1,000 orders, 1 Jan to 29 Jun 2026, across five branches, five products and three channels. Revenue is `quantity × unit_price`.

**Method (`board_report.ipynb`).** A storyboard first (audience, decision, Big Idea and Situation-Complication-Resolution), then the code for every chart with insight titles calculated from the data, and a before-and-after chart makeover (`figures/before.png` and `figures/after.png`) explaining each design change. A live Looker Studio dashboard is described in [`dashboard.md`](dashboard.md).

### Final one-page board report

![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

## Board Summary

Duka Electronics earned KES 71.8 million from 1,000 orders in the first half of 2026. Revenue was steady: each quarter brought in about KES 36 million. But the result rests on two things. Laptops are 22% of orders yet 58% of revenue, and Nairobi alone earns 36%, almost twice the next branch. Overall, the business is healthy but concentrated. Monthly swings follow laptop sales: laptops explain 94% of the fall from April's KES 13.5 million peak to June's KES 10.9 million. Chargers and headphones make up 37% of orders but under 3% of revenue. We recommend three priorities for the second half. First, protect laptop sales, because a handful of orders moves the whole month. Second, grow tablets, now 27% of revenue, as a second growth engine. Third, lift Eldoret and Kisumu, our two smallest branches, rather than relying further on Nairobi. Figures cover 1 January to 29 June 2026.

## Dashboard

Live Looker Studio dashboard (public, view only): 

Screenshots and a description of the scorecards, trend, breakdowns and filters are in [`dashboard.md`](dashboard.md).

## Libraries

pandas, numpy, matplotlib, seaborn, scipy (see `requirements.txt`).
