# 📊 Business Data Management (BDM) — Sales & Revenue Data Analysis

Exploratory data analysis and visualization notebook created for the **Business Data Management (BDM)** capstone project. This repository analyzes monthly B2B account-level sales performance across April–September (H1 FY 2025–26) to identify seasonal demand patterns, revenue concentration, and top-performing customer accounts.

---

## 📂 Repository Structure

- `analysis.ipynb`: End-to-end Jupyter Notebook containing data ingestion, monthly aggregation, top-customer ranking, summary statistics, and revenue visualizations.
- `README.md`: Project overview and analytical summary.

---

## 🔍 Key Analyses Performed

1. **Monthly Sales Aggregation (Apr–Sep FY 25–26)**:
   - Computes total and average monthly billing across all active accounts from April through September.
   - Visualizes monthly revenue trajectories using `matplotlib` bar charts with non-scientific scalar formatting.
2. **Customer Concentration & Pareto Ranking**:
   - Identifies the **Top 5 Revenue-Generating Accounts** overall (`Total Amt.`) and month-by-month (`nlargest(5, ...)`).
   - Evaluates customer dependency and month-over-month volatility across key B2B clients.
3. **Descriptive Statistics**:
   - Computes monthly means, medians, and variance across customer segments to support inventory and working-capital planning.

---

## 🚀 Getting Started

1. **Clone the repository**:
   ```bash
   git clone https://github.com/sparsh0106/BDM-Project-Data-Analysis.git
   cd BDM-Project-Data-Analysis
   ```

2. **Install dependencies**:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Run the notebook**:
   Place your cleaned sales dataset as `data.csv` in the project root and launch:
   ```bash
   jupyter notebook analysis.ipynb
   ```

---

## 👤 Author

**Sparsh Agarwal** — [GitHub](https://github.com/sparsh0106) · [LinkedIn](https://www.linkedin.com/in/sparsh-agarwal-4b443b304/)
