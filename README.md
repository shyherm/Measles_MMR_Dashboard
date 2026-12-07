# UK Measles & MMR Vaccination Coverage Dashboard
An interactive public health dashboard built with Python, Jupyter, and Voilà that tracks measles outbreaks and MMR (Measles, Mumps, and Rubella) vaccination rates across the UK using live data from the **UK Health Security Agency (UKHSA) API**.

[![Binder](https://mybinder.org)](https://2i2c.mybinder.org/v2/gh/shyherm/Measles_MMR_Dashboard/HEAD?urlpath=voila/render/Dashboard_.ipynb)
> **Note on Live Demo:** Click the Binder badge above to launch the interactive dashboard. Please allow 30-60 seconds for the free cloud environment to spin up. If Binder experiences a timeout, see the full dashboard preview and feature breakdown below.

---

 ## Dashboard Preview
 * **0:00-0:44:** Overview of 2023-2025 baseline graphs
 * **0:45-0:49:** Overview of dynamic KPI cards
 * **0:59-1:02:** Clicking refresh to fetch 2026 UKHSA API data
 * **1:03-1:29:** Overview of updated graphs and KPI cards to 2026 data

https://github.com/user-attachments/assets/ec6e6568-0b17-4f50-a2c0-66488a13c654

---

## Key Features

### Live Data Ingestion & Refresh
* **Historical Baseline (2023-2025):** Automatically loads historical epidemiological and immunization datasets upon startup.
* **On-Demand 2026 Data Refresh:** Includes an interactive refresh button queries the UKHSA API in real time to fetch and append the latest 2026 surveillance data.

### Interactive Visualizations
Each chart includes independent year drop-downs or sliders to explore trends across different time periods:
1. **Measles Cases by Week:** Tracks weekly confirmed case counts to highlight seasonal spikes and outbreak waves.
2. **Measles Cases by Age Group:** Displays monthly average cases broken down by age demographics to identify vulnerable populations.
3. **MMR Vaccination Coverage:** Compares annual MMR1 and MMR2 uptake rates against public health herd-immunity benchmarks.

### Dynamic KPI Summary Cards
Four summary cards at the bottom of the dashboard dynamically update based on the selected year:
* **Total Measles Cases:** Cumulative confirmed cases for the selected year.
* **Most Affected Age Group:** Identifies the demographic with the highest case concentration for the selected year.
* **Latest MMR Coverage:** Displays the most recent vaccination uptake percentage for the selected period.
* **MMR2 Gap to Target:** Calculates the percentage shortfall between current MMR2 coverage and the WHO 95% herd immunity target

---

## Tech Stack
* **Language:** Python 3.13
* **Data Manipulation & API:** `requests`, `pandas`, `numpy`
* **Visualization & UI:** `matplotlib`, `ipywidgets`, `ipympl`, `mplcursors`
* **Deployment:** Jupyter Notebook, Voilà, MyBinder

---

## Running Locally
If you prefer to run the dashboard locally instead of using Binder: 
1. **Clone the repository:**
   ```bash
   git clone https://github.com/shyherm/Measles_MMR_Dashboard.git
   cd Measles_MMR_Dashboard
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Launch with Voilà:**
   ```bash
   voila Measles_MMR_Dashboard.ipynb
   ```
---

## Data Source
All epidemiological and immunization data is sourced directly from the official [UK Health Security Agency (UKHSA) Data Dashboard API](https://data.gov.uk).

