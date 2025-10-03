# Monsoon Rainfall Data Analysis

## Overview
This project analyzes monsoon rainfall data spanning from 1901 to 2020, covering the months of June through September. The dataset provides insights into rainfall patterns, variability, and trends over more than a century.

## Dataset Description
- **Source**: `data.json` - JSON formatted rainfall data
- **Time Period**: 1901 to 2020 (120 years)
- **Variables**:
  - YEAR: Calendar year
  - JUN: June rainfall (mm)
  - JUL: July rainfall (mm)
  - AUG: August rainfall (mm)
  - SEP: September rainfall (mm)
  - JUN-SEP: Total monsoon rainfall (mm)

## Key Findings and Conclusions

### 1. Rainfall Variability
- **Total Monsoon Rainfall**: Ranges from 674.4mm (1972) to 1099.8mm (1917)
- **Average Annual Total**: Approximately 900mm
- **High Inter-annual Variability**: Standard deviation indicates significant year-to-year fluctuations
- **Extreme Events**: Both drought and flood years observed throughout the period

### 2. Monthly Patterns
- **July Dominance**: July consistently receives the highest rainfall, contributing significantly to the total monsoon
- **Seasonal Distribution**:
  - June: ~160mm average
  - July: ~290mm average (highest)
  - August: ~260mm average
  - September: ~180mm average

### 3. Temporal Trends
- **Long-term Stability**: 10-year moving average shows relatively stable rainfall patterns over the century
- **No Clear Trend**: No significant increasing or decreasing trend in total monsoon rainfall
- **Cyclical Patterns**: Some multi-decadal variations observed

### 4. Correlations
- **Strong Positive Correlations**: July rainfall shows high correlation with total monsoon rainfall
- **Inter-month Relationships**: Moderate correlations between consecutive months
- **Predictive Value**: July rainfall is a strong indicator of overall monsoon performance

### 5. Extreme Years
- **Driest Years** (lowest total rainfall):
  - 1972: 674.4mm
  - 2002: 687.1mm
  - 1965: 707.2mm
  - 2009: 709.2mm
  - 1905: 722.7mm

- **Wettest Years** (highest total rainfall):
  - 1917: 1099.8mm
  - 1988: 1052.7mm
  - 1961: 1051.1mm
  - 1959: 1043.3mm
  - 1933: 1030.3mm

## Implications
1. **Agricultural Planning**: High variability necessitates robust drought/flood management strategies
2. **Water Resource Management**: Understanding monthly patterns crucial for reservoir operations
3. **Climate Change Context**: Baseline data for monitoring future changes in monsoon patterns
4. **Economic Impact**: Rainfall extremes can significantly affect agriculture, GDP, and livelihoods

## Methodology
- **Data Processing**: JSON parsing and pandas DataFrame creation
- **Statistical Analysis**: Descriptive statistics and correlation analysis
- **Visualization**: Time series plots, box plots, and correlation heatmaps
- **Trend Analysis**: Moving averages to identify long-term patterns

## Files
- `data_analysis.ipynb`: Jupyter notebook containing the complete analysis
- `data.json`: Raw rainfall data
- `README.md`: This documentation file

## Dependencies
- pandas
- matplotlib
- seaborn
- json (built-in)

## Usage
1. Open `data_analysis.ipynb` in Jupyter Notebook or VS Code
2. Execute cells in order to reproduce the analysis
3. View generated plots and statistical outputs

## Future Work
- Seasonal forecasting model development
- Climate change impact assessment
- Regional comparison with other monsoon areas
- Machine learning for rainfall prediction