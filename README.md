# Weather Analysis Project

## Overview

This project analyzes historical weather data from [Time and Date](https://www.timeanddate.com/weather/) for different cities. The goal is to explore trends, correlations, and factors that influence weather patterns, including temperature, precipitation, and other relevant metrics.

## Project Structure

- `data/` – CSV files of raw and processed data
- `notebooks/` – Exploratory analysis and visualizations
- `src/` – Python scripts for:
  - Web scraping
  - Database import
  - Database queries
  - Streamlit app

## Requirements & Dependencies

Install dependencies using:

```bash
pip install -r requirements.txt
```

Dependencies include:

- numpy
- pandas
- matplotlib
- plotly
- seaborn
- streamlit
- selenium
- gunicorn

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/NatalyaKhvan/weather_analysis.git
```

2. Navigate to the project folder:

```bash
cd weather_analysis
```

3. Run the Streamlit app:

```bash
streamlit run src/app.py
```

## Screenshot

![Streamlit App Screenshot](path/to/screenshot.png)
