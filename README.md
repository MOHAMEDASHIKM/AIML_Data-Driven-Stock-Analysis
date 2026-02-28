# AIML_Data-Driven-Stock-Analysis
guvi min project 2
📊 Data Driven Stock Analysis Dashboard

An end-to-end stock market data pipeline and analytics dashboard built using Python, MySQL, and Streamlit.

This project extracts stock data from YAML files, processes it into structured datasets, computes financial metrics, and visualizes insights through an interactive dashboard.

🚀 Features

✔ YAML to CSV ETL pipeline
✔ Data cleaning & master data build
✔ Stock return & volatility calculation
✔ Sector performance analytics
✔ Correlation heatmap
✔ Monthly gainers & losers
✔ Power BI integration ready
✔ MySQL database loader
✔ Interactive Streamlit dashboard

🏗 Project Architecture
YAML Files
   ↓
etl_yaml_to_csv.py
   ↓
build_master_prices.py
   ↓
compute_metrics.py
   ↓
data/processed/*.csv
   ↓
Streamlit Dashboard
   ↓
MySQL (Optional)
   ↓
Power BI
📁 Project Structure
Data_driven_stock_analysis/
│
├── app/
│   └── streamlits_app.py
│
├── src/
│   ├── etl_yaml_to_csv.py
│   ├── build_master_prices.py
│   ├── compute_metrics.py
│   └── db_loader.py
│
├── data/
│   ├── raw_yaml/
│   ├── interim/
│   └── processed/
│
├── requirements.txt
└── README.md
⚙️ Installation & Setup (VS Code)
Step 1️⃣ — Clone Repository
git clone https://github.com/yourusername/Data_driven_stock_analysis.git
cd Data_driven_stock_analysis

Or download ZIP and open folder in VS Code.

Step 2️⃣ — Open in VS Code

Open VS Code

Click File → Open Folder

Select the project root folder

⚠ Do NOT open only src or app.

Step 3️⃣ — Create Virtual Environment

Open Terminal in VS Code:

Ctrl + `

Run:

python -m venv venv

Activate:

venv\Scripts\activate

You should see:

(venv)
Step 4️⃣ — Install Dependencies
pip install -r requirements.txt

If requirements.txt not available:

pip install pandas numpy matplotlib seaborn streamlit sqlalchemy pymysql pyyaml
▶ Running the Project (Step-by-Step)

⚠ Run in this exact order.

🥇 Step 1 — Convert YAML to CSV

→ python src/etl_yaml_to_csv.py


Creates:

data/interim/prices_all.csv

🥈 Step 2 — Build Master Data

→ python src/build_master_prices.py

Creates:

data/interim/prices_master.csv

data/interim/symbols_master.csv

🥉 Step 3 — Compute All Metrics

→ python src/compute_metrics.py

Creates:

data/processed/top10_gainers.csv

data/processed/top10_losers.csv

data/processed/metrics_per_symbol.csv

...

🏁 Step 4 — Run Streamlit Dashboard

→ streamlit run app/streamlits_app.py

Then open:

http://localhost:8501
🛠 Common Errors & Fixes
❌ ModuleNotFoundError

Install missing module:

pip install module_name
❌ FileNotFoundError data/processed

You forgot to run:

python src/compute_metrics.py
❌ Wrong Working Directory

Make sure terminal path shows:

Data_driven_stock_analysis>
🗄 Database Integration (Optional)

Make sure MySQL is running.

Then run:

python src/db_loader.py

Default DB connection:

mysql+pymysql://root:12345@localhost:3306/stockdb

Update credentials if needed.

📊 Dashboard Overview

The Streamlit dashboard includes:

Market Summary Metrics

Top 10 Gainers & Losers

Volatility Analysis

Cumulative Returns

Sector Performance

Correlation Heatmap

Monthly Movers

📌 Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Streamlit

SQLAlchemy

MySQL

Power BI

📈 Future Improvements

Add date range filter

Add sector filter

Add stock search

Deploy on Streamlit Cloud

Add Docker support

👨‍💻 Author

# Mohamed Ashik


Python Developer & MERN Developer

⭐ If You Like This Project

Give it a ⭐ on GitHub!

If you want, I can also give you:

✔ A professional requirements.txt
✔ Streamlit Cloud deployment steps
✔ LinkedIn project description
✔ Resume-ready project summary

Just tell me 🚀
