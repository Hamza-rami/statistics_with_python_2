# Madrid Real Estate Data Analysis 🏠

A comprehensive data analysis project exploring the Madrid housing market. This project includes data cleaning, exploratory data analysis (EDA), and insights about residential properties in Madrid.

## 📋 Project Overview

This project analyzes real estate data from Madrid, Spain, examining housing prices, properties characteristics, and market trends. The analysis is divided into two main phases:

1. **Data Cleaning** - Raw data processing and preparation
2. **Exploratory Data Analysis (EDA)** - Statistical analysis and visualization of cleaned data

## 📁 Project Structure
├── houses_Madrid_-_Practice_2-2-Data_Cleaning.ipynb    # Data cleaning and preprocessing
├── Madrid_Cleaned_data_EDA__1.ipynb                       # Exploratory data analysis
├── houses_Madrid.csv                                        # Raw dataset
└── README.md                                               # This file
## 📊 Dataset Description

The dataset contains information about residential properties in Madrid with the following key features:

| Variable | Description |
|----------|-------------|
| `id` | Unique property identifier |
| `city` | Neighborhood/city location |
| `sq_mt_built` | Total built area in square meters |
| `n_rooms` | Number of rooms |
| `n_bathrooms` | Number of bathrooms |
| `rent_price` | Monthly rental price |
| `buy_price` | Purchase price |
| `buy_price_by_area` | Price per square meter |

## 🔧 Data Cleaning Process

The data cleaning notebook handles:

✅ **Data Loading** - Import raw data from CSV  
✅ **Exploratory Check** - Initial data structure and info assessment  
✅ **Duplicate Removal** - Identify and remove duplicate rows  
✅ **Column Selection** - Extract relevant features for analysis  
✅ **Data Renaming** - Standardize column names for consistency  
✅ **Missing Value Handling** - Process NaN values appropriately  

### Key Cleaning Steps:

- Removed unnecessary columns
- Renamed columns for clarity (e.g., `subtitle` → `city`)
- Handled missing values
- Identified data quality issues

## 📈 Exploratory Data Analysis

The EDA notebook provides:

- **Descriptive Statistics** - Mean, median, distribution of key variables
- **Data Visualizations** - Plots and charts using Plotly and Matplotlib
- **Correlation Analysis** - Relationships between numeric variables
- **Market Insights** - Trends in Madrid's real estate market
- **Neighborhood Analysis** - Price variations across different areas

## 🛠️ Technologies & Libraries

```python
pandas          # Data manipulation and analysis
numpy           # Numerical computing
plotly.express  # Interactive visualizations
matplotlib      # Static plotting
seaborn         # Statistical data visualization
jupyter         # Interactive notebooks
```

## 🚀 Getting Started

### Prerequisites

- Python 3.7+
- Jupyter Notebook
- Required packages (see Technologies section)

### Installation

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd madrid-real-estate-analysis
```

2. **Install dependencies**
```bash
pip install pandas numpy plotly matplotlib seaborn jupyter
```

3. **Run the notebooks**
```bash
jupyter notebook
```

4. **Execute in order:**
   - First: `houses_Madrid_-_Practice_2-_2_-_Data_Cleaning.ipynb`
   - Second: `Madrid_Cleaned_data_EDA__1_.ipynb`

## 📌 Key Findings

*(Update this section after analyzing the notebooks)*

- Summary of major insights from the EDA
- Key statistics about Madrid's real estate market
- Notable patterns in pricing and property characteristics
- Neighborhood trends and comparisons

## 📝 Notes

- The raw dataset (`houses_Madrid.csv`) should be placed in the project directory
- Notebooks are designed to run sequentially
- Output from cleaning notebook feeds into EDA notebook
- All visualizations are interactive and can be explored in Jupyter

## 🔄 Workflow
Raw Data (houses_Madrid.csv)
↓
Data Cleaning Notebook
↓
Cleaned Data
↓
EDA Notebook
↓
Insights & Visualizations
