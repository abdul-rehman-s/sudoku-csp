# Sudoku Solver using CSP

## 📌 Overview

This project implements a Sudoku solver using Constraint Satisfaction Problem (CSP) techniques. The solver uses backtracking search enhanced with forward checking and the AC-3 algorithm to efficiently solve Sudoku puzzles of varying difficulty.

---

## ⚙️ Algorithms Used

* **Backtracking Search** (core solving algorithm)
* **Forward Checking** (early pruning of invalid values)
* **AC-3 Algorithm** (arc consistency for domain reduction)
* **MRV Heuristic** (Minimum Remaining Values for variable selection)

---

## 📂 Files Included

* `sudoku_solver.py` → Main implementation
* `easy.txt` → Easy puzzle
* `medium.txt` → Medium puzzle
* `hard.txt` → Hard puzzle
* `harder.txt` → Very hard puzzle
* `report.pdf` → Assignment report

---

## ▶️ How to Run

```bash
python sudoku_solver.py
```

---

## 📊 Results & Performance

| Difficulty | Backtrack Calls | Failures |
| ---------- | --------------- | -------- |
| Easy       | 1               | 0        |
| Medium     | 26              | 0        |
| Hard       | 84              | 30       |
| Very Hard  | 599             | 543      |

---

## 📈 Analysis

The results clearly show how puzzle difficulty affects computational effort:

* **Easy puzzle** required almost no search due to strong constraint propagation.
* **Medium puzzle** required moderate effort with no failures.
* **Hard puzzle** involved noticeable backtracking and constraint conflicts.
* **Very hard puzzle** required extensive search, demonstrating exponential growth in complexity.

The combination of **forward checking and AC-3** significantly reduced the search space and improved efficiency.

---

## 🧠 Conclusion

This project demonstrates the effectiveness of CSP techniques in solving Sudoku. Backtracking ensures completeness, while forward checking and AC-3 improve efficiency by pruning invalid possibilities early.

---

## 👨‍💻 Author

**Abdul Rehman**
