# SpendSense — Automated Transaction Categorizer

SpendSense is a simple, privacy-focused transaction categorization prototype. Enter one transaction or upload a CSV file to categorize expenses using explainable keyword-based rules.

## Features
- Add a transaction with its description and amount.
- Upload a CSV file and categorize multiple expenses.
- View total spending, transaction count, and category breakdown.
- View recent categorized transactions and clear the current session.
- No database or external categorization API is used.
- Responsive dashboard for desktop and mobile screens.

## Technology
- Python and Flask — backend
- HTML, CSS, and JavaScript — frontend
- Python CSV module — file processing
- Keyword matching — current categorization logic

## CSV format
Your CSV must include a `description` column. An `amount` column is optional.

```csv
description,amount
Paid Uber to airport,450
Walmart groceries,1200
Dominos pizza order,650
```

A sample file is included as `sample_transactions.csv`.

## Run locally (Windows)

Create and activate a virtual environment:

```bash
python -m venv venv
.\venv\Scripts\activate
```

Install dependencies and start the app:

```bash
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000 in your browser.

## Important notes
- The current prototype uses keyword matching; it is not a trained machine-learning model.
- Transactions are not saved to a database. The dashboard holds processed entries in the browser until the page is refreshed or cleared.
- The CSV is sent to the Flask server to be processed, so use trusted local deployment and do not upload sensitive bank statements to a public demo.
- This is a prototype, not a banking or financial-advice product.

## Project links
- Demo video: https://drive.google.com/file/d/1rLMX0iis_zOPpN_MgrOJ96x8WVGoXQKM/view?usp=sharing
- GitHub repository: https://github.com/Amrutadd13/SpendSense-

## Live Demo
Try SpendSense here:
https://spendsense-li11.onrender.com
