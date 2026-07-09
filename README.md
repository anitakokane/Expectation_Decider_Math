# Math Project 1 — Probability Analysis

This notebook applies core probability concepts to a student performance dataset (`expectation_decider_dataset.csv`), covering everything from basic definitions to conditional probability and Bayes' theorem.

## Requirements

- Python 3
- `numpy`
- `pandas`
- `matplotlib`
- `matplotlib_venn`

Install with:
```bash
pip install numpy pandas matplotlib matplotlib_venn
```

## Dataset

The notebook expects a CSV file named `expectation_decider_dataset.csv` in the same directory. It should contain (at minimum) the following columns, based on how they're used in the analysis:

| Column | Description |
|---|---|
| `final_exam_pass` | Whether a student passed the final exam (`Pass`/`Fail`) |
| `study_hours` | Weekly study hours |
| `attendance` | Class attendance percentage |
| `previous_test_score` | Score used for grade bucketing (D/C/B/A) |
| `group_discussion` | Whether the student participated in group discussion (`Yes`/`No`) |

## Contents

1. **Setup** — imports `numpy`, `pandas`, `matplotlib`, and `matplotlib_venn`, then loads the dataset.

2. **Question 1 — Probability Basics**
   Defines probability and key terminology (experiment, trial, sample space, outcome, event), with worked examples of simple and compound events (e.g., passing the final exam; high study hours and high attendance).

3. **Question 2 — Empirical vs. Theoretical Probability**
   Compares probability derived from real data (empirical) against probability based on assumed equally-likely outcomes (theoretical), using pass rates and grade bands as examples.

4. **Question 3 — Binomial Distribution**
   Computes the probability of passing (`p`) and failing (`q`) from the dataset, then builds a binomial probability distribution table for `n = 3` trials, along with the mean and variance.

5. **Question 4 — Venn Diagram**
   Identifies students who study more than 10 hours/week, students with attendance above 80%, and the overlap between the two groups, visualized with a two-set Venn diagram.

6. **Question 5 — Joint, Marginal, and Conditional Probability**
   Uses a cross-tabulation of `group_discussion` vs. `final_exam_pass` to calculate:
   - Joint probability (discussion AND pass)
   - Marginal probability (pass overall)
   - Conditional probability (pass given discussion)

7. **Question 6 — Mutual Exclusivity, Independence, and Dependence**
   Tests whether "discussed in group" and "passed the exam" are:
   - Mutually exclusive → **No**
   - Independent → **No** (fails both the product rule and conditional probability checks)
   - Dependent → **Yes** (discussion participation raises pass probability from 60% to ~71.8%)

8. **Question 7 — Bayes' Theorem**
   Given `P(High Attendance | Pass)`, `P(High Attendance | Fail)`, and `P(High Attendance)`, derives `P(Pass)` and `P(Pass | High Attendance)` using Bayes' theorem.

## How to Run

1. Place `expectation_decider_dataset.csv` in the same folder as the notebook.
2. Open `Math_Project1.ipynb` in Jupyter Notebook/Lab (or VS Code).
3. Run all cells in order from top to bottom.

## Output

The notebook prints probability calculations and summary statistics to the console and renders a Venn diagram showing the overlap between high-study-hours and high-attendance students.
