# -Global-Weather-and-Air-Quality-Analysis
This project explores Kaggle’s Global Weather Repository dataset to analyze worldwide weather patterns and air‑quality indicators. The goal is to uncover insights about environmental health, data quality, and global variability using Python‑based data analysis.

Tools & Libraries
Python (Jupyter Notebook)

Pandas – data manipulation

NumPy – numerical operations

Matplotlib / Seaborn – visualization

Dataset Description
The dataset includes weather and air‑quality metrics for multiple countries and locations:

Temperature (°C / °F)

Humidity, Pressure, Wind Speed

Air‑quality indicators: PM2.5, PM10, Ozone, Nitrogen Dioxide, Sulphur Dioxide

Sunrise, Sunset, Moon Phase, and other atmospheric data

Project Workflow
Data Loading & Inspection

Import CSV using Pandas

Explore column names, data types, and missing values

Data Cleaning

Convert timestamps (last_updated) to datetime

Handle missing and anomalous values (e.g., negative PM10 readings)

Remove or impute outliers

Exploratory Data Analysis (EDA)

Summary statistics for temperature and air‑quality metrics

Correlation analysis between weather and pollution variables

Identify global patterns and anomalies



Visualization

Temperature trends over time

PM2.5 and PM10 distributions

Temperature vs. Humidity scatter plots

Average temperature by country



Insights & Reporting

PM2.5 and PM10 averages exceed WHO safe thresholds

High variability in PM10 suggests extreme pollution events or sensor errors

Negative PM10 values indicate faulty data collection

Recommendations for data cleaning and targeted monitoring


Key Results
Metric	Mean	Std Dev	Min	Max
PM2.5	23.5 µg/m³	35.8	0.17	1614.1
PM10	47.2 µg/m³	145.6	-1848.1	6037.3

Interpretation:  
Average particulate levels exceed WHO guidelines (PM2.5 < 5 µg/m³, PM10 < 15 µg/m³), indicating widespread exposure risks. Outliers and negative values highlight data‑quality issues requiring correction.

Skills Demonstrated

Data wrangling and cleaning
Exploratory data analysis
Visualization and storytelling
Statistical interpretation
Communicating insights for decision‑making


How to Run
pip install pandas numpy matplotlib seaborn
jupyter notebook

Future Improvements

Integrate geospatial mapping (Plotly or Folium)
Build predictive models for air‑quality forecasting
Automate data cleaning pipelines


Author
Peter Offor  
Data Analyst | Environmental Insights Enthusiast
email: peterifeoffor@gmail.com
linkedin.com/in/peter-ifechukwude-offor-a07a5a355 |















