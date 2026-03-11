# Udacity Ford GoBike Data Visualization

## Overview
This repository contains my Udacity Data Analyst Nanodegree data visualization project, built around the February 2019 Ford GoBike trip dataset for the San Francisco Bay Area. The work is split into exploratory analysis (Part I) and explanatory analysis (Part II), moving from pattern discovery to polished storytelling with focused visual evidence.

## GitHub Download
- **Repository:** [Udacity-Ford-Gobike-Data-Visualization](https://github.com/gour6380/Udacity-Ford-Gobike-Data-Visualization)

## Objectives
- Analyze the distribution of trip duration and account for skew/outliers.
- Examine temporal demand patterns by hour of day and day of week.
- Compare ride behavior between Subscribers and Customers.
- Identify high-demand stations and commonly used routes.
- Present key findings through clear explanatory visualizations.

## Dataset
- **Dataset:** Ford GoBike trip records for **February 2019**.
- **Local file:** [201902-fordgobike-tripdata.csv](201902-fordgobike-tripdata.csv)
- **Source:** [Ford GoBike System Data (Udacity-hosted CSV)](https://video.udacity-data.com/topher/2020/October/5f91cf38_201902-fordgobike-tripdata/201902-fordgobike-tripdata.csv)

## Repository Structure
```text
.
├── 201902-fordgobike-tripdata.csv
├── Part_I_exploration.ipynb
├── Part_I_exploration.html
├── Part_II_explanatory.ipynb
├── Part_II_explanatory.html
├── requirements.txt
└── README.md
```

## Key Insights
- Trip duration is strongly right-skewed; most rides are short.
- Subscribers account for the majority of total ride volume.
- Customers generally take longer and more variable trips than Subscribers.
- Weekday demand shows commute peaks (morning/evening), while weekend usage is flatter across the day.
- Thursday records the highest trip count, and top stations/routes concentrate a large share of ride demand.

## Tools & Libraries
- Python 3.13
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## How to Run
```bash
python3.13 -m venv env
source env/bin/activate
pip install -r requirements.txt
jupyter notebook
```

## Outputs
- Exploratory notebook: [Part_I_exploration.ipynb](Part_I_exploration.ipynb)
- Exploratory HTML report: [Part_I_exploration.html](Part_I_exploration.html)
- Explanatory notebook: [Part_II_explanatory.ipynb](Part_II_explanatory.ipynb)
- Explanatory HTML report: [Part_II_explanatory.html](Part_II_explanatory.html)

## Author
**Gourav Karwasara**  
Udacity Data Analyst Nanodegree
