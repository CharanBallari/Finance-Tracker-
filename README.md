# Personal Finance Tracker

A simple command-line Python script that collects your monthly income and expenses, then generates a detailed financial analysis report — including savings rate, expense breakdowns, financial health checks, and key ratios.

## Features

- **Personal Info Capture** — name, age, salary, savings account status, and financial goal
- **Income Tracking** — main salary, side income, and other income sources
- **Expense Tracking** — rent, food, transport, entertainment, utilities, and miscellaneous costs
- **Automatic Calculations**
  - Total monthly & projected annual income
  - Total monthly expenses (with per-category percentages)
  - Monthly & annual savings
  - Savings rate and expense ratio
- **Financial Health Check**
  - Whether you're saving money or overspending
  - Emergency buffer status
  - High income earner flag
  - High entertainment spending flag
- **Financial Ratios** — debt-to-income, food budget, and entertainment budget ratios
- **Formatted Report** — a clean, readable summary printed to the console

## Requirements

- Python 3.x (no external libraries needed — uses only built-in functions)

## How to Run

1. Save the script as `finance_tracker.py`
2. Open a terminal in the script's directory
3. Run:
   ```bash
   python finance_tracker.py
   ```
4. Follow the prompts to enter your personal, income, and expense details
5. View your full Financial Analysis Report printed at the end

## Example Flow

```
👤 PERSONAL INFORMATION
Enter your full name: Jane Doe
Enter your age: 29
Enter your monthly salary ($): 5000
...

💰 MONTHLY INCOME DETAILS
Main job salary ($): 4500
Side hustle/part-time income ($): 500
Other income (investments, gifts, etc.) ($): 0
...

💸 MONTHLY EXPENSES
Rent/Mortgage ($): 1500
Food & Groceries ($): 400
...
```

The script then prints a full report with income/expense breakdowns, savings analysis, and a personalized summary.

## Notes & Limitations

- All inputs are expected to be valid numbers; the script does not currently handle invalid input (e.g., entering text where a number is expected) and will raise an error if given bad input.
- Division calculations (e.g., savings rate, expense percentages) assume `total_income` and `total_expenses` are non-zero — entering all zeros will cause a divide-by-zero error.
- Data is not saved between runs; each session starts fresh.

## Potential Improvements

- Add input validation and error handling
- Save/load data to a file (CSV/JSON) for tracking over time
- Add monthly comparison or trend charts
- Export the report to a PDF or text file
