# SpaceX Launch Records Dashboard

## Project Overview
This project presents an interactive dashboard for analyzing SpaceX Falcon 9 launch records. It allows users to explore launch outcomes, compare launch-site performance, and investigate the relationship between payload mass and launch success.

## Objectives
- Compare successful launches across different launch sites.
- Analyze launch success rates by launch site.
- Explore the relationship between payload mass and launch outcomes.
- Examine launch success rates across different Falcon 9 booster versions.

## Technologies Used
- Python
- Pandas
- Plotly Express
- Plotly Dash

## Dashboard Features
- Interactive launch-site dropdown.
- Pie chart showing launch success distribution.
- Payload mass range slider.
- Scatter plot showing payload mass against launch outcomes.

## Project Files
- `spacex-dash-app.py` – Python application used to build the dashboard.
- `spacex_launch_dash.csv` – Dataset used for the analysis.

## Key Findings
1. KSC LC-39A recorded the largest share of successful launches (41.7%).
2. KSC LC-39A had the highest launch success rate (76.9%).
3. The 3,000–6,000 kg payload range showed more successful than failed launches.
4. The 6,000–10,000 kg payload range had an observed success rate of approximately 16.7%.
5. The B5 booster version recorded a 100% success rate.

## How to Run the Application
1. Install Python.
2. Install the required libraries:
   `pip install pandas dash plotly`
3. Place the Python application and CSV dataset in the same directory.
4. Run:
   `python spacex-dash-app.py`
5. Open the local address displayed in the terminal in your web browser.

## Author
SpaceX Launch Records Dashboard – IBM Data Science coursework project.
