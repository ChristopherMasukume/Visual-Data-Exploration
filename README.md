COVID-19 Global Data Analysis & Visualization

https://img.shields.io/badge/Python-3.7%252B-blue?logo=python
https://img.shields.io/badge/Libraries-Pandas%2520%257C%2520Plotly%2520%257C%2520Seaborn-orange
https://img.shields.io/badge/Status-Complete-green
https://img.shields.io/badge/License-MIT-lightgrey
📖 Project Overview

This project is a comprehensive Exploratory Data Analysis (EDA) and visualization of the global COVID-19 pandemic from January 22, 2020, to March 9, 2023. The analysis transforms raw, complex time-series data from the Johns Hopkins University Center for Systems Science and Engineering (JHU CSSE) into clear, actionable insights through rigorous data engineering and a suite of advanced visualizations.

The report answers critical questions about the pandemic's heterogeneous global impact, compares national response effectiveness, and provides a data-driven narrative of its progression. Key outputs include global choropleth maps, country growth curve comparisons, and deep-dive analyses of the United States and Vietnam.

Final Report: A detailed, ~3000-word academic report synthesizing the analysis is available above.
📊 Key Insights

    Global Scale: As of March 2023, the world recorded over 676 million confirmed cases and 6.88 million deaths, with a global fatality rate of ~1.02%.

    Top Countries: The United States, India, and Brazil led in both total cases and deaths, but with varying fatality rates.

    Divergent Responses: A comparative timeline analysis revealed starkly different national trajectories. Countries like Vietnam and South Korea successfully "flattened the curve" shortly after their first 100 cases, while the US, Brazil, and India experienced prolonged exponential growth.

    US Wave Dynamics: The US experienced severe seasonal spikes, with a massive wave in Winter 2020-2021 where daily new cases often constituted nearly half of the global total.

    Case Study - US vs. Vietnam: Despite having one-third the US population, Vietnam's daily new case count was orders of magnitude lower, showcasing the potential impact of swift, coordinated public health measures.

🗂️ Data Source

All data is sourced from the Johns Hopkins University Center for Systems Science and Engineering (JHU CSSE) COVID-19 repository:

    time_series_covid19_confirmed_global.csv

    time_series_covid19_deaths_global.csv

The data is automatically downloaded by the notebook script for reproducibility.
⚙️ Methodology & Technical Approach

The project follows a standard data science pipeline:

    Data Acquisition: Automated download of the latest datasets from JHU CSSE.

    Data Wrangling & Cleaning:

        Unpivoting wide-format data into a long format using pandas.melt().

        Standardizing country names (e.g., "US" -> "USA").

        Correcting known data inaccuracies (e.g., Hubei case count on 2020-02-12).

        Converting date strings to datetime objects.

    Feature Engineering: Creation of new variables for analysis:

        New Cases & New Deaths (daily differences)

        7-Day Rolling Averages (to smooth trends)

        Fatality Rate ((Deaths / Confirmed Cases) * 100)

        Days Since 100th Case (for aligned country comparisons)

        Month-Year and Season aggregates.

    Exploratory Data Analysis (EDA) & Visualization: Multi-level analysis using:

        Pandas & NumPy: For data manipulation and aggregation.

        Seaborn & Matplotlib: For statistical graphics (KDE plots, time series, boxplots).

        Plotly & Plotly Express: For interactive visualizations and choropleth maps.

        Pygal: For specific charts like solid gauges.

🛠️ Installation & Usage
Prerequisites

    Python 3.7+

    pip (Python package installer)

Steps

    Clone the repository:
    bash

git clone https://github.com/your-username/covid19-global-analysis.git
cd covid19-global-analysis

(Recommended) Create a virtual environment:
bash

python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

Install required packages:
bash

pip install -r requirements.txt

If requirements.txt is not provided, install core libraries manually:
bash

pip install pandas numpy matplotlib seaborn plotly pygal jupyter notebook

Launch Jupyter Notebook:
bash

    jupyter notebook

    Open and run the COVID-19_EDA_and_Visualization.ipynb notebook. The code will automatically download the data and generate all visualizations.

📈 Outputs

Running the notebook will generate:

    Cleaned Dataset: covid19_clean_data.csv

    Visualizations:

        Heat Map Confirmed Cases.png - Global choropleth map of cases.

        Heat Map Deaths.png - Global choropleth map of deaths.

        Global COVID-19 Trend.png - Global daily new cases and deaths.

        Confirmed Cases by Targeted Countries.png - Aligned country growth curves.

        US New Cases Calendar Heatmap.png - US daily cases as a calendar heatmap.

        US_and_The_Rest_New_Cases.png - Bar chart of US vs. Rest of World monthly cases.

        ...and many more statistical charts and graphs.

📁 Project Structure
text

covid19-global-analysis/
│
├── COVID-19_EDA_and_Visualization.ipynb  # Main Jupyter Notebook
├── final_project_report.md               # Comprehensive synthesis report
├── README.md                             # This file
├── requirements.txt                      # Python dependencies (if available)
│
├── data/                                 # (Generated) Directory for data
│   ├── time_series_covid19_confirmed_global.csv
│   ├── time_series_covid19_deaths_global.csv
│   └── covid19_clean_data.csv
│
└── images/                               # (Generated) Directory for exported figures
    ├── Heat Map Confirmed Cases.png
    ├── Heat Map Deaths.png
    └── ...

🔮 Future Work

This EDA provides a foundation for several advanced analyses:

    Integration with Policy Data: Merge with the Oxford COVID-19 Government Response Tracker (OxCGRT) to correlate policies with outcomes.

    Predictive Modeling: Build time-series forecasting models (e.g., ARIMA, Prophet) on the cleaned data.

    Incorporating Vaccination Data: Analyze the impact of vaccination campaigns on case growth and fatality rates.

    Socioeconomic Analysis: Model the impact of factors like GDP, health expenditure, and population density on pandemic outcomes.

👨‍💻 Author

Christopher Masukume

    Data Scientist and GIS Analyst

    LinkedIn | GitHub

📜 License

This project is licensed under the MIT License - see the LICENSE file for details.
🙏 Acknowledgments

    Johns Hopkins University CSSE for providing consistent, reliable, and open-access data.

    The Python data science community for maintaining the incredible libraries that made this analysis possible.

Disclaimer: This is a personal project for educational and analytical purposes. The comments and interpretations reflect the author's own analysis and are not linked to any organization. The results are based on the JHU CSSE data and should be considered with an understanding of its inherent limitations.
New chat
