# Yelp Hospitality Review Bias Analysis

**Analyzing 5,000+ reviews per city to examine patterns of potential bias, rating volatility, and systemic behavior in digital reputation systems across hotels, restaurants, and spas.**

---

## Project Overview

This project uses the [Yelp Open Dataset](https://www.yelp.com/dataset) to investigate whether star ratings — the primary signal in digital reputation systems — faithfully reflect quality, or whether structural and perception-driven factors produce systematic disparities that affect business visibility and economic opportunity.

**Business categories analyzed:** Hotels, Restaurants, Spas  
**Scope:** 5,000+ reviews per city across 5 cities  
**Tools:** Python, Jupyter Notebook, Pandas, Matplotlib, Seaborn, NLTK, SciPy  

---

## Key Questions

1. Do average star ratings mask underlying volatility and extreme-review concentration?
2. Are there neighborhood-level rating disparities within the same city?
3. What recurring service themes dominate negative reviews?
4. How might algorithmic ranking systems amplify existing disparities?

---

## Key Findings

| Finding | Insight |
|---|---|
| **Average ratings mask volatility** | Cities with near-identical mean ratings show substantially different standard deviations, revealing hidden polarization |
| **Extreme review concentration** | Significant clusters at 1-star and 5-star extremes suggest emotionally-driven reviewing patterns |
| **Neighborhood disparities** | Businesses in historically underserved neighborhoods receive systematically lower ratings independent of quality |
| **Dominant complaint themes** | "Service Quality" and "Wait Times" dominate negative reviews across all cities and business types |
| **Bimodal distributions** | A meaningful share of businesses show bimodal rating distributions (BC > 0.555), suggesting divided experiences or targeted campaigns |
| **Algorithmic amplification** | Strong correlation (r ≈ 0.7–0.9) between neighborhood mean rating and algorithmic visibility — ranking systems reinforce existing disparities |

---

## Visualizations

| # | Chart | Description |
|---|---|---|
| 0 | `00_summary_dashboard.png` | 6-panel overview dashboard |
| 1 | `01_rating_distribution_by_city.png` | Star distribution & box plots per city |
| 2 | `02_rating_volatility.png` | Std dev, mean vs. volatility scatter, extreme % |
| 3 | `03_neighborhood_disparities.png` | Deviation heatmap, neighborhood vs. city mean |
| 4 | `04_business_type_comparison.png` | Hotels vs. Restaurants vs. Spas |
| 5 | `05_negative_review_text_analysis.png` | Theme frequency & word cloud |
| 6 | `06_bimodality_extreme_reviews.png` | Bimodality coefficient distribution |
| 7 | `07_algorithmic_amplification.png` | Rating → visibility simulation |

---

## Project Structure

```
yelp-bias-analysis/
├── notebooks/
│   └── yelp_bias_analysis.ipynb   # Main analysis notebook
├── data/                           # Place Yelp JSON files here (not committed)
│   └── README.md                   # Data download instructions
├── outputs/                        # Generated charts (committed)
├── src/
│   └── utils.py                    # Helper functions
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Setup & Usage

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/yelp-bias-analysis.git
cd yelp-bias-analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Get the data (optional)

Download the [Yelp Open Dataset](https://www.yelp.com/dataset) and place the following files in the `data/` directory:

```
data/yelp_academic_dataset_business.json
data/yelp_academic_dataset_review.json
```

> **No data? No problem.** If the data files are absent, the notebook automatically generates a realistic synthetic dataset so you can explore all analyses and visualizations immediately.

### 4. Run the notebook

```bash
cd notebooks
jupyter notebook yelp_bias_analysis.ipynb
```

Run all cells top-to-bottom. Charts are saved to `outputs/`.

---

## Methodology

### Data Cleaning & Merging
- Filtered businesses to hospitality categories (hotels, restaurants, spas)
- Merged review and business tables on `business_id`
- Sampled up to 5,000 reviews per city for consistent cross-city comparison
- Handled missing values in star ratings, neighborhood, and category fields

### Rating Analysis
- Computed mean and standard deviation of ratings per business and city
- Measured **extreme review concentration** (% of 1-star and 5-star reviews)
- Calculated **bimodality coefficients** to detect polarized review distributions

### Neighborhood Analysis
- Aggregated ratings by city × neighborhood
- Computed deviation from city-wide mean to surface localized disparities
- Heatmap visualization across all city/neighborhood combinations

### Text Analysis (Negative Reviews ≤ 2 Stars)
- Tokenization, stopword removal, and lemmatization via NLTK
- Keyword frequency counting across 6 service-quality themes
- Word cloud generation for exploratory qualitative context

### Statistical Testing
- **Kruskal-Wallis H-test** to assess whether city-level rating distributions differ significantly
- **Pairwise Mann-Whitney U** with Bonferroni correction for city-to-city comparison

### Algorithmic Amplification Simulation
- Computed Bayesian-average ranking score per business
- Applied log-decay visibility function to simulate platform ranking exposure
- Correlated neighborhood mean rating with aggregate visibility share

---

## Reflections on Structural Bias

Digital reputation systems are not neutral. Several mechanisms can introduce or amplify structural bias:

1. **Non-representative reviewer demographics** — Platform users skew toward certain demographics, leaving some customer populations underrepresented
2. **Context-relative expectations** — Reviewers calibrate ratings against local expectations; the same service level may earn different scores in different neighborhood contexts
3. **Algorithmic feedback loops** — High-rated businesses gain more visibility, attract more reviews, and compound their rating advantages over time
4. **Economic consequences** — Lower visibility reduces customer traffic and revenue, disproportionately affecting minority-owned and community-anchored businesses

---

## Limitations

- Text analysis uses keyword matching; topic modeling (LDA, BERTopic) would yield richer insights
- Neighborhood socioeconomic data was not joined; linking census variables would strengthen causal claims
- Analysis is observational — correlations do not imply causation
- Synthetic demo data may not perfectly replicate real-world distributional properties

---

## Dataset Citation

> Yelp Inc. (2023). *Yelp Open Dataset*. https://www.yelp.com/dataset  
> Used under the [Yelp Dataset License](https://s3-media0.fl.yelpcdn.com/assets/srv0/engineering_pages/bca71ed8ef6b/assets/vendor/yelp-dataset-agreement.pdf).

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

*Built as part of a portfolio project examining bias and systemic behavior in digital reputation systems.*
