# B2B Sales and Revenue Analysis

A Business Data Management coursework notebook exploring monthly account sales from April through September. The analysis aggregates monthly revenue, ranks high-value accounts, and visualizes trends for the FY 2025–26 project period.

## Data requirement

The source sales dataset is not included in this repository. Before running the notebook, place an authorized, cleaned CSV named `data.csv` in the project root. The notebook expects monthly columns named `Apr`, `May`, `Jun`, `Jul`, `Aug`, and `Sep`, along with the account fields used in the analysis.

Do not commit confidential customer or company information without permission.

## Run locally

```bash
git clone https://github.com/sparsh0106/BDM-Project-Data-Analysis.git
cd BDM-Project-Data-Analysis
python -m pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook analysis.ipynb
```

Run the notebook cells in order after checking that the CSV columns match the expected names.

---

## License

This project is licensed under the [MIT License](LICENSE).
