Department Monthly Sales Forecasting Project

Run steps:
1. Open terminal inside this folder.
2. Run: python -m pip install -r requirements.txt
3. Run: python app.py
4. Open: http://127.0.0.1:5001

Render online hosting:
1. Upload this project folder to a GitHub repository.
2. Go to https://render.com and create a new Web Service.
3. Connect your GitHub repository.
4. Use these settings:
   Root Directory: Department_Monthly_Sales_Forecasting_Project
   Build Command: pip install -r requirements.txt
   Start Command: gunicorn app:app
5. After deploy finishes, Render gives you a public onrender.com link.

CSV format:
date,department,sales
2023-01-01,Electronics,42800
2023-01-01,Furniture,31650

This version is monthly-only. It does not include weekly sales forecasting.
