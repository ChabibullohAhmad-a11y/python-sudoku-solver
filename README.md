# Python Sudoku Solver

A command-line Sudoku solver built in Python using Object-Oriented Programming (OOP) and a recursive backtracking algorithm.

## Features
- **Object-Oriented Design:** Encapsulates board state, validation rules, and solving logic inside a clean `Board` class.
- **Constraint Validation:** Checks row, column, and 3x3 subgrid rules before placing any candidate number.
- **Recursive Backtracking:** Efficiently explores valid numbers (`1–9`) for empty cells and backtracks automatically upon reaching dead ends.
- **Formatted Console Output:** Displays both the initial unsolved board (with `*` representing empty cells) and the final solved grid.

## Project Structure
- `main.py` — Contains the `Board` class, backtracking solver logic, and an example 9x9 puzzle to demonstrate the output.

## How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd python-sudoku-solver
   ```

2. **Run the script:**
   ```bash
   python main.py
   ```

## Example Output

```text
Puzzle to solve:
* * 2 * * 8 * * *
* * * * * 3 7 6 2
4 3 * * * * 8 * *
* 5 * * 3 * * 9 *
* 4 * * * * * 2 6
* * * 4 6 7 * * *
* 8 6 7 * 4 * * *
* * * 5 1 9 * * 8
1 7 * * * 6 * * 5

Solved puzzle:
9 6 2 1 7 8 3 5 4
8 1 5 9 4 3 7 6 2
4 3 7 6 5 2 8 1 9
6 5 8 2 3 1 4 9 7
7 4 3 8 9 5 1 2 6
2 9 1 4 6 7 5 8 3
5 8 6 7 2 4 9 3 1
3 2 4 5 1 9 6 7 8
1 7 9 3 8 6 2 4 5
```
