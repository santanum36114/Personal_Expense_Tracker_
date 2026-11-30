# Personal Expense Tracker

A menu-driven command-line program in C for recording expenses and comparing them against a monthly budget.

## Features

- Set a monthly budget when the program starts
- Add expenses with a name, category and amount
- View all expenses in a table
- See spending by category and the highest spending category
- Check the remaining budget, or how far you have exceeded it
- Get a warning as soon as a new expense takes you over budget
- Rejects non-numeric choices, invalid categories, and zero or negative amounts

## Requirements

A C compiler such as GCC or Clang. Only the standard library is used.

## Build and Run

Save the source code as `expense_tracker.c`, then run:

```bash
gcc -Wall -Wextra expense_tracker.c -o expense_tracker
./expense_tracker
```

On Windows (MinGW):

```bash
gcc expense_tracker.c -o expense_tracker.exe
expense_tracker.exe
```

## Usage

Enter your budget, then choose from the main menu:

| Choice | Action |
|--------|--------|
| 1 | Add Expense |
| 2 | View All Expenses |
| 3 | View Expense Summary |
| 4 | Check Budget |
| 5 | Exit |

Expense categories:

| Number | Category |
|--------|----------|
| 1 | Food |
| 2 | Travel |
| 3 | Books |
| 4 | Entertainment |
| 5 | Other |

### Example

```text
Enter your monthly budget: Rs. 1000
Enter your choice: 1
Enter expense name: Lunch
Enter category number: 1
Enter amount: Rs. 150

Expense added successfully!
Remaining Budget: Rs. 850.00
```

Menus are shortened in this example.

## Code Structure

| Function | Purpose |
|----------|---------|
| `main` | Reads the budget and runs the menu loop |
| `addExpense` | Validates and stores a new expense |
| `viewExpenses` | Prints all recorded expenses |
| `showSummary` | Prints category totals and budget status |
| `checkBudget` | Prints total spent and remaining budget |
| `getCategoryName` | Converts a category number to its name |
| `clearInput` | Discards the rest of an invalid input line |

Expenses are stored in a fixed-size array of `struct Expense` (`name`, `category`, `amount`).

## Limitations

- Data is kept in memory only and is lost when the program exits
- A maximum of 100 expenses can be recorded
- Expense names are limited to 49 characters; extra characters spill into the next prompt
- Names longer than 20 characters push the table columns out of line
- Extra text after a number is not discarded (for example, `1.5` as a category reads `1`, then `.5` as the amount)
- If input ends (EOF) at the budget or menu prompt, the program loops forever
- Amounts use `float`, so very large totals can lose precision
- The budget cannot be changed, and expenses cannot be edited or deleted
- The program does not track dates, so "monthly" means the current session

## Possible Improvements

- Save and load expenses using a file
- Edit and delete expenses
- Add dates and monthly reports
- Read input line by line with `fgets` to fix the input handling issues
