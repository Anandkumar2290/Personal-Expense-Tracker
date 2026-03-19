# Personal Expense Tracker (CLI)

## Features
- Add expenses (amount, category, description)
- View all expenses in a table
- Total spending
- Category summary
- Saves data to JSON and loads on restart

## How to Run

### Option 1: Using Virtual Environment (Recommended)
```bash
.venv\Scripts\activate
python src/main.py
```

### Option 2: Without Virtual Environment
```bash
py src/main.py
```

## How to Use

1. **Add Expense**: Enter amount, category, and description
2. **View All Expenses**: See all expenses in a table
3. **Total Spending**: View total amount spent
4. **Category Summary**: See spending by category
5. **Save & Exit**: Save data and quit

## Data Storage
- Expenses are automatically saved to `data/expenses.json`
- Data loads automatically when you restart the app
- Categories are case-insensitive (Food, food, FOOD are the same)

## Requirements
- Python 3.7+
- tabulate package (install with: `pip install tabulate`)

## Project Structure
```
expense-tracker/
├── src/
│   ├── main.py          # Main application
│   ├── tracker.py       # Expense functions
│   └── storage.py       # Data save/load
├── data/
│   └── expenses.json    # Your expense data
└── README.md
```
