# CodeAlpha_SudokuSolver

Sudoku Solver built in C++ for the CodeAlpha C++ Programming Internship (Task 3).

## Features (per task requirements)
- Sudoku grid represented as a 9x9 2D array (`vector<vector<int>>`)
- Backtracking algorithm fills empty cells with valid numbers
- Checks row, column, and 3x3 subgrid rules before placing any number
- Recursively tries numbers 1-9 until the puzzle is solved (or proven unsolvable)
- Validates the initial puzzle for rule violations before attempting to solve
- Includes a built-in sample puzzle for a quick demo, plus manual entry mode

## How to run in VS Code
1. Open this folder in VS Code (`code .`)
2. Make sure the C/C++ extension (Microsoft) is installed
3. Open a terminal (Ctrl+`) and run:
   ```
   g++ -std=c++17 -Wall -o sudoku.exe main.cpp
   .\sudoku.exe
   ```
   On Mac/Linux: `g++ -std=c++17 -Wall -o sudoku main.cpp && ./sudoku`
4. Choose:
   - Option 1: Enter your own puzzle (9 rows, 9 numbers each, use 0 for empty cells)
   - Option 2: Use the built-in sample puzzle for a quick demo

## Sample puzzle input format
```
5 3 0 0 7 0 0 0 0
6 0 0 1 9 5 0 0 0
0 9 8 0 0 0 0 6 0
8 0 0 0 6 0 0 0 3
4 0 0 8 0 3 0 0 1
7 0 0 0 2 0 0 0 6
0 6 0 0 0 0 2 8 0
0 0 0 4 1 9 0 0 5
0 0 0 0 8 0 0 7 9
```

## Next steps for submission
1. Create a GitHub repo named `CodeAlpha_SudokuSolver` and push this code.
2. Record a short video walking through the code and a demo run.
3. Post on LinkedIn tagging @CodeAlpha with the GitHub link.
4. Submit via the CodeAlpha submission form.
