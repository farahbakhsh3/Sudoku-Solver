# Sudoku Solver

A small Python command-line Sudoku solver that uses recursive backtracking and NumPy.

## How it works

The example in `main.py` creates a 9×9 board. Empty cells use `0`. The `Sudoku` class in `clsSudoku.py`:

1. Finds the first empty cell, scanning rows from top to bottom and columns from left to right.
2. Tries candidate values from 1 through 9.
3. Rejects a candidate when it already appears in the same row, column, or 3×3 sub-grid.
4. Recursively continues and backtracks when a candidate leads to a dead end.

Candidate order is shuffled once when the module is imported. Therefore, the solver may explore valid candidates in a different order between fresh processes.

## Requirements

- Python 3
- NumPy

Install NumPy:

```bash
python -m pip install numpy
```

## Run

From the repository root:

```bash
python main.py
```

The example board is defined directly in `main.py`. If a solution is found, the program prints the solved board; otherwise, it prints a no-solution message.

## Use the solver in another script

```python
import numpy as np
from clsSudoku import Sudoku

board = np.array([
    [5, 3, 0, 0, 7, 0, 0, 0, 0],
    [6, 0, 0, 1, 9, 5, 0, 0, 0],
    [0, 9, 8, 0, 0, 0, 0, 6, 0],
    [8, 0, 0, 0, 6, 0, 0, 0, 3],
    [4, 0, 0, 8, 0, 3, 0, 0, 1],
    [7, 0, 0, 0, 2, 0, 0, 0, 6],
    [0, 6, 0, 0, 0, 0, 2, 8, 0],
    [0, 0, 0, 4, 1, 9, 0, 0, 5],
    [0, 0, 0, 0, 8, 0, 0, 7, 9],
], dtype=int)

solver = Sudoku(board)
if solver.solveBoard():
    solver.draw()
else:
    print("No solution found.")
```

The solver expects a NumPy integer array with shape `(9, 9)`. It modifies that array in place while solving.

## Project structure

- `main.py`: contains the sample puzzle and command-line entry point.
- `clsSudoku.py`: contains the `Sudoku` class, validation, recursive search, and board display.
- `LICENSE`: GNU General Public License v3.

## Limitations

- The implementation is limited to standard 9×9 Sudoku with 3×3 sub-grids.
- The input board is expected to contain integers; this project does not provide a separate input parser or puzzle-file format.
- The solver uses recursive backtracking and does not implement advanced constraint-propagation heuristics.
- No automated test suite or packaging configuration is currently included.

## License

This project is distributed under the GNU GPL v3. See [LICENSE](LICENSE).
