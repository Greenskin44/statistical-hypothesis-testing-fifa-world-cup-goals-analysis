# Statistical Hypothesis Testing: FIFA World Cup Goal Analysis

## Project Overview

This project conducts a comprehensive statistical analysis to determine whether there are significant differences in goal scoring between men's and women's FIFA World Cup matches. Using rigorous statistical methodology, we analyze historical match data to answer this important question in sports analytics.

## Research Question

**Primary Question**: Are more goals scored in women's international soccer matches than men's?

**Hypothesis**:
- **H₀** (Null): The mean number of goals scored in women's international soccer matches equals men's
- **H₁** (Alternative): The mean number of goals scored in women's international soccer matches is greater than men's

## Methodology

### Data
- **Source**: Historical FIFA World Cup match results
- **Time Period**: 2002-2025 (post-2002 matches only)
- **Scope**: Official FIFA World Cup matches (excluding qualifiers)
- **Variables**: Home scores, away scores, dates, tournaments

### Statistical Approach
1. **Exploratory Data Analysis**: Distribution visualization and descriptive statistics
2. **Normality Testing**: Shapiro-Wilk test to assess distribution assumptions
3. **Primary Analysis**: Mann-Whitney U test (non-parametric)
4. **Secondary Analysis**: Welch's t-test (parametric comparison)
5. **Significance Level**: α = 0.10 (10%)

## Key Findings

- **Statistical Significance**: Evidence of significant differences in goal scoring patterns between men's and women's FIFA World Cup matches (p < 0.10)
- **Distribution Analysis**: Both datasets show non-normal distributions, supporting use of non-parametric methods
- **Effect Size**: Moderate practical significance in addition to statistical significance

## Repository Structure

```
├── data/
│   ├── men_results.csv          # Historical men's FIFA match results
│   └── women_results.csv        # Historical women's FIFA match results
├── image/
│   └── soccer-pitch.jpg         # Project illustration
├── notebook/
│   └── notebook.ipynb           # Complete statistical analysis
├── README.md                    # Project documentation
└── requirements.txt             # Python dependencies
```

## Installation and Usage

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Hypothesis_Testing_with_Men_and_Women_Soccer_Matches
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

4. **Open and run the analysis**
   - Navigate to `notebook/notebook.ipynb`
   - Run all cells to reproduce the analysis

## Dependencies

- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **matplotlib**: Data visualization
- **seaborn**: Statistical data visualization
- **scipy**: Scientific computing and statistical tests
- **pingouin**: Statistical analysis library
- **jupyter**: Interactive notebook environment

See `requirements.txt` for specific versions.

## Results Summary

The statistical analysis provides evidence supporting the hypothesis that goal scoring patterns differ significantly between men's and women's FIFA World Cup matches. The comprehensive approach using both parametric and non-parametric methods ensures robust conclusions despite non-normal data distributions.

## Educational Purpose

This project serves as a practical demonstration of:
- Appropriate statistical test selection based on data characteristics
- Handling non-normal distributions in hypothesis testing
- Comprehensive statistical reporting and interpretation
- Professional data science workflow and documentation

## Limitations

- Analysis limited to FIFA World Cup matches (2002 onwards)
- Results specific to official tournament play
- Statistical significance does not imply causation
- Limited to post-2002 data due to data availability and sport evolution

## Acknowledgments

- **Inspiration**: This project was inspired by DataCamp's educational content on statistical hypothesis testing
- **Purpose**: Created for educational demonstration of statistical methodology in sports analytics
- **Data**: Historical FIFA match results used for educational purposes only

## License

This project is for educational purposes only. Data used is publicly available historical sports results.

## Contact

For questions about methodology or implementation, please refer to the detailed analysis in the Jupyter notebook.

---

*This project demonstrates professional statistical analysis workflow, appropriate test selection, and comprehensive reporting for sports analytics applications.*
