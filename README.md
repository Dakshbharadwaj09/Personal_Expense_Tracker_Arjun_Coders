# Personal Expense Tracker

A menu-driven, command-line expense tracker written in C. It records your daily expenses, saves them to a text file, and shows monthly and category-wise totals in rupees.

## Features

- Add an expense with amount, date, category and an optional note
- View all expenses with a running total
- View a report for any month
- See spending by category, with percentages
- Delete an expense by its ID
- Data is saved automatically after every addition or deletion
- Amounts are stored as whole paise (integers), which avoids floating-point rounding errors in totals

## Requirements

- A C compiler that supports C99 or later (such as GCC or Clang)
- Only the standard C library is used

## Build and Run

Save the source code as `expense_tracker.c`, then compile it:

```bash
gcc -std=c99 -Wall -Wextra expense_tracker.c -o expense_tracker
```

Run it on Linux or macOS:

```bash
./expense_tracker
```

Run it on Windows:

```bash
expense_tracker.exe
```

## Usage

The program shows this menu:

```
===== PERSONAL EXPENSE TRACKER =====
1. Add expense
2. View all expenses
3. Monthly report
4. Category summary
5. Delete expense
0. Exit
```

Type the number of an option and press Enter.

### Input Rules

| Field | Rule |
|---|---|
| Amount | Greater than 0, up to 10 digits before the decimal point and 2 after it, e.g. `150` or `150.50`. No commas or currency symbols. |
| Date | `YYYY-MM-DD`, a real calendar date from 1900 onwards. Leap years are handled. |
| Month (for reports) | `YYYY-MM`, e.g. `2026-11` |
| Category | A number from the list below |
| Note | Optional, up to 59 characters. Longer text is cut off, and tabs become spaces. |

### Categories

1. Food
2. Travel
3. Bills
4. Shopping
5. Health
6. Education
7. Other

## Data Storage

Expenses are saved in `expenses.txt` in the folder you run the program from. Each line is one expense, with fields separated by tabs:

```
id    amount_in_paise    date    category    note
```

For example, an expense of Rs 150.50 is stored with the amount `15050`.

When saving, the program writes to `expenses.tmp` first, then replaces `expenses.txt` with it.

## Code Overview

| Function | Purpose |
|---|---|
| `main` | Loads saved data and runs the menu loop |
| `read_line` | Reads one line of input safely |
| `parse_amount` | Converts amount text to paise |
| `valid_date` | Checks the date format and value |
| `load` / `save` | Reads and writes the data file |
| `add_expense` | Collects and stores a new expense |
| `view_expenses` | Lists expenses, optionally filtered by month |
| `monthly_report` | Asks for a month and lists its expenses |
| `category_summary` | Shows totals and percentages per category |
| `delete_expense` | Removes an expense by ID |
| `print_money` | Prints paise as rupees |

## Limitations

- Holds at most 1000 expenses. Extra lines in the data file are not loaded and are lost on the next save.
- Lines in the data file that cannot be read are skipped and are lost on the next save.
- Expenses cannot be edited. Delete the entry and add it again.
- Deletion happens immediately, with no confirmation.
- Expenses are listed in the order they were added, not sorted by date.
- If you delete the newest expense and restart the program, its ID is used again.
- Category and ID inputs accept trailing characters (`2abc` is read as `2`).
- If the program stops after removing the old data file but before renaming the temporary file, your data will be in `expenses.tmp`. Rename it to `expenses.txt` before running the program again.
