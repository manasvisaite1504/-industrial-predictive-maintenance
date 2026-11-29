
# AI-Driven Industrial Energy Optimisation & Predictive Maintenance

## Project Overview

An end-to-end industrial analytics project focused on predictive
maintenance, equipment failure analysis, mechanical power estimation,
and operational efficiency.

The project combines Python, SQL, data analytics, industrial feature
engineering, and machine learning to identify high-risk operating
conditions and support data-driven maintenance decisions.

The objective is to demonstrate how artificial intelligence and
digital technologies can support industrial reliability, resource
optimisation, and sustainability.

## Business Objectives

- Identify operating conditions associated with equipment failure.
- Analyse industrial equipment performance using sensor data.
- Investigate relationships between temperature, torque,
  rotational speed, and tool wear.
- Estimate mechanical power and identify abnormal operating conditions.
- Develop machine learning models for equipment failure prediction.
- Support preventive maintenance and operational efficiency.
- Communicate actionable insights through interactive dashboards.

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming and data processing |
| SQL | Database querying and analysis |
| SQLite | Relational database management |
| Pandas | Data cleaning and transformation |
| NumPy | Numerical computations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Scikit-learn | Planned machine learning and anomaly detection |
| Power BI | Planned interactive dashboard |
| Jupyter Notebook | Development and experimentation |
| Git/GitHub | Version control and documentation |

## Dataset

**AI4I 2020 Predictive Maintenance Dataset**

Source: UCI Machine Learning Repository

[Download Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)

The dataset contains 10,000 synthetic industrial equipment
observations representing different operating conditions
and machine failure scenarios.

### Dataset Features

| Feature | Description |
|---------|-------------|
| UDI | Unique observation identifier |
| Product ID | Product identifier |
| Product Type | Product quality category |
| Air Temperature | Ambient operating temperature |
| Process Temperature | Equipment process temperature |
| Rotational Speed | Rotational speed in RPM |
| Torque | Mechanical load in Nm |
| Tool Wear | Accumulated tool wear in minutes |
| Machine Failure | Binary classification target |
| TWF | Tool wear failure |
| HDF | Heat dissipation failure |
| PWF | Power failure |
| OSF | Overstrain failure |
| RNF | Random failure |

## Project Workflow

1. Data collection and understanding
2. Data cleaning and validation
3. SQLite database integration
4. SQL-based industrial analysis
5. Exploratory data analysis
6. Industrial feature engineering
7. Predictive maintenance model development
8. Model evaluation and comparison
9. Anomaly detection
10. Interactive dashboard development
11. Business recommendations and documentation

## Exploratory Data Analysis

The exploratory analysis investigates:

- Machine failure distribution
- Failure rates across product categories
- Tool wear and equipment failure relationships
- Torque and rotational speed relationships
- Temperature distributions
- Feature correlations
- Mechanical power distribution
- Equipment operating conditions

## Key Findings

| Metric | Result |
|--------|-------:|
| Total observations | 10,000 |
| Normal observations | 9,661 |
| Machine failures | 339 |
| Overall failure rate | 3.39% |
| Low tool-wear failure rate | 2.21% |
| Very high tool-wear failure rate | 15.36% |
| Average torque - normal | 39.63 Nm |
| Average torque - failed | 50.17 Nm |
| Average tool wear - normal | 106.69 min |
| Average tool wear - failed | 143.78 min |
| Torque and rotational speed correlation | -0.88 |

### Industrial Insights

- Observations with tool wear of 200 minutes or more
  demonstrated substantially higher failure rates.

- Failed observations exhibited higher average torque
  and accumulated tool wear.

- Heat dissipation was the most frequently flagged
  failure mechanism.

- Product type L exhibited the highest observed
  machine failure rate.

- Torque and rotational speed demonstrated a strong
  negative correlation.

- All ten observations with the highest estimated
  mechanical power experienced machine failure.

- The dataset demonstrates significant class imbalance,
  making accuracy alone insufficient for evaluating
  predictive maintenance models.

## Industrial Feature Engineering

Additional features were developed to improve the
representation of industrial operating conditions.

| Engineered Feature | Purpose |
|--------------------|---------|
| Mechanical Power (kW) | Estimate mechanical operating power |
| Temperature Difference | Analyse thermal operating conditions |
| Wear-Load Index | Combine accumulated wear and mechanical load |
| Air Temperature (Celsius) | Improve temperature interpretation |
| Process Temperature (Celsius) | Support operational analysis |
| Wear Category | Segment observations by tool wear |

### Mechanical Power Estimation

Mechanical rotational power is calculated using:

P (kW) = Torque × Rotational Speed × 2π / 60,000

This provides an estimate of mechanical output power
rather than measured electrical energy consumption.

### Wear-Load Index

Wear-Load Index = Tool Wear × Torque

This engineered feature combines accumulated tool wear
with mechanical loading conditions to investigate
potential equipment failure patterns.

It is an exploratory analytical indicator rather than
a validated engineering damage measurement.

## Machine Learning

Status: Planned

The following classification models will be developed
and evaluated:

- Dummy Classifier
- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

### Model Evaluation

The models will be evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Precision-Recall AUC
- Confusion Matrix
- Stratified Cross-Validation

Special attention will be given to class imbalance
and the prevention of data leakage.

## Anomaly Detection

Status: Planned

Isolation Forest will be used to investigate unusual
industrial operating conditions and identify
observations that may require further inspection.

## Interactive Dashboard

Status: Planned

The dashboard will communicate:

- Equipment failure rates
- Industrial performance indicators
- Mechanical power estimates
- Tool wear and maintenance indicators
- Failure probability
- Anomalous operating conditions
- Maintenance priorities
- Operational efficiency insights

## Business and Sustainability Implications

The project aims to support:

- Data-driven preventive maintenance planning.
- Early identification of high-risk operating conditions.
- Improved understanding of industrial equipment behaviour.
- Thermal management and mechanical load monitoring.
- Resource optimisation and operational efficiency.
- Potential reduction of unnecessary maintenance and waste.

These are proposed applications of the analytical findings,
not measured industrial savings or validated maintenance outcomes.

## Project Structure

    industrial-predictive-maintenance/
    ├── data/
    │   ├── raw/
    │   └── processed/
    ├── database/
    ├── notebooks/
    │   ├── 01_data_understanding.ipynb
    │   ├── 02_sql_analysis.ipynb
    │   ├── 03_exploratory_analysis.ipynb
    │   └── 04_feature_engineering.ipynb
    ├── models/
    ├── dashboard/
    ├── reports/
    ├── src/
    ├── .gitignore
    ├── requirements.txt
    └── README.md

## Installation and Setup

### Clone the Repository

    git clone https://github.com/manasvisaite1504/industrial-predictive-maintenance.git

### Navigate to the Project Directory

    cd industrial-predictive-maintenance

### Create a Virtual Environment

    python3 -m venv .venv

### Activate the Virtual Environment

macOS/Linux:

    source .venv/bin/activate

Windows:

    .venv\Scripts\activate

### Install Dependencies

    pip install -r requirements.txt

### Create Required Directories

    mkdir -p data/raw data/processed database models dashboard reports src

### Download the Dataset

Download the AI4I 2020 Predictive Maintenance Dataset
from the UCI Machine Learning Repository.

Place the CSV file in:

    data/raw/ai4i2020.csv

### Run Jupyter Notebook

    jupyter notebook

Execute the notebooks sequentially, starting with
01_data_understanding.ipynb.

The processed datasets and SQLite database will be
generated during notebook execution.

## Project Progress

- [x] Project environment setup
- [x] Data collection and understanding
- [x] Data cleaning and validation
- [x] SQLite database integration
- [x] SQL-based industrial analysis
- [x] Exploratory data analysis
- [x] Industrial feature engineering
- [ ] Predictive maintenance model development
- [ ] Class imbalance handling
- [ ] Model evaluation and comparison
- [ ] Feature importance analysis
- [ ] Anomaly detection
- [ ] Interactive dashboard
- [ ] Final business recommendations

## Limitations

- The dataset contains synthetic industrial observations.
- Mechanical power is estimated rather than directly measured.
- Mechanical power does not represent electrical energy consumption.
- Observed relationships do not establish causation.
- Maintenance thresholds require validation using real equipment data.
- Actual energy savings, carbon reductions, and financial
  benefits have not been established.
- Predictive models require further validation before
  real-world industrial deployment.

## Future Enhancements

- Machine learning hyperparameter optimisation
- Explainable AI and feature importance analysis
- Advanced anomaly detection
- Interactive equipment monitoring dashboard
- Integration with real industrial sensor data
- Maintenance risk scoring
- Model deployment and automated reporting

## Author

**Manasvi Saite**

MSc Health Data Science | University of Galway

B.Tech Computer Science and Engineering

- [LinkedIn](https://www.linkedin.com/in/Manasvisaite15)
- [GitHub](https://github.com/manasvisaite1504)
