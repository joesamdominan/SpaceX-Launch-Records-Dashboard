# SpaceX Launch Records Dashboard

## Project Overview

This project presents an interactive dashboard for exploring and analyzing SpaceX Falcon 9 launch records. It enables users to investigate launch outcomes, compare launch-site performance, and examine the relationship between payload mass and launch success.

The dashboard was developed using Python and Plotly Dash as part of the IBM Applied Data Science Capstone.

## Project Objectives

- Compare successful launches across different launch sites.
- Analyze launch success rates by launch site.
- Investigate the relationship between payload mass and launch outcomes.
- Examine launch success rates across different Falcon 9 booster versions.

## Technologies and Tools

- Python
- Pandas
- Plotly Express
- Plotly Dash

## Dashboard Preview

The interactive dashboard provides visual insights into SpaceX Falcon 9 launch records.

![SpaceX Launch Records Dashboard](interactive_visualization/SpaceX_Dashboard_All_Sites.png.png)

## Dashboard Features

- Interactive dropdown for selecting launch sites.
- Pie chart displaying launch success distribution.
- Payload mass range slider for filtering launch records.
- Scatter plot examining payload mass against launch outcomes.

## Project Files

| File | Description |
|---|---|
| `spacex-dash-app.py` | Python script containing the dashboard application. |
| `spacex_launch_dash.csv` | Dataset used for the dashboard analysis. |

## Key Findings

1. KSC LC-39A recorded the largest share of successful launches (41.7%).
2. KSC LC-39A had the highest launch success rate (76.9%).
3. The 3,000–6,000 kg payload range showed more successful than failed launches.
4. The 6,000–10,000 kg payload range had an observed success rate of approximately 16.7%.
5. The B5 booster version recorded a 100% success rate.

## How to Run the Application

### 1. Install Python

Ensure Python is installed on your computer.

### 2. Clone the Repository

```bash
git clone https://github.com/joesamdominan/SpaceX-Launch-Records-Dashboard.git
```

### 3. Navigate to the Project Directory

```bash
cd SpaceX-Launch-Records-Dashboard
```

### 4. Install the Required Libraries

```bash
pip install pandas dash plotly
```

### 5. Run the Application

```bash
python spacex-dash-app.py
```

### 6. Open the Dashboard

Open the local address displayed in your terminal in a web browser to interact with the dashboard.

## Author

**Samuel Joseph**

IBM Data Science Professional Certificate

GitHub: [@joesamdominan](https://github.com/joesamdominan)

---

*Developed as part of the IBM Applied Data Science Capstone, demonstrating practical skills in Python, data analysis, data visualization, and interactive dashboard development.*
