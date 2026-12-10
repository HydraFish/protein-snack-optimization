# Protein Snack Selection Under a Sugar Limit

A small algorithm comparison project: choose a subset of snack bars that maximizes **total protein** while keeping **total sugar at or below 15 g**. Each product can be selected at most once, so the task is a 0/1 knapsack problem.

The repository implements three approaches to the same selection problem: brute force, dynamic programming, and simulated annealing. It was created for an Data Structures and Algorithms Analysis course project.

## Problem and methods

For each product, the dataset supplies a protein value and a sugar value. The objective is to maximize the sum of protein values subject to the 15 g sugar limit. Brute force and simulated annealing prefer less sugar when their best protein totals tie; dynamic programming maximizes protein and may select any optimal combination.

| Method | Approach | What it provides |
| --- | --- | --- |
| Brute force | Enumerates nonempty subsets with `itertools.combinations`. | An exhaustive reference solution for this small dataset. |
| Dynamic programming | Builds a table indexed by products and integer sugar budget, then reconstructs a selection. | An exact solution for the integer values used by the code. |
| Simulated annealing | Starts from an empty selection and repeatedly toggles one product, accepting some non-improving moves as the temperature cools. | A heuristic solution; the best result found is retained. |

The simulated annealing script sets `random.seed(42)`, runs 10,000 iterations, starts at temperature 100, and multiplies it by 0.995 per iteration with a minimum of 0.001. These parameters are part of the current implementation, not a guarantee of finding the optimum.

## Dataset

[`Snack Bar Protein and Sugar Value.csv`](Snack%20Bar%20Protein%20and%20Sugar%20Value.csv) contains **20 snack bar products** with these columns:

| Column | Meaning |
| --- | --- |
| `No` | Row number; not used by the algorithms. |
| `Nama Produk` | Product name. |
| `Protein (gram)` | Protein amount in grams. |
| `Gula (gram)` | Sugar amount in grams. |

All three scripts read this local CSV file. They convert each protein and sugar value with `int(float(...))`, so any fractional value would be truncated before optimization. The comparisons therefore use the integer values seen by the programs.

## Run

**Requirement:** Python 3 with the standard library. No third-party packages are required.

Clone the repository or download its files, keep the CSV beside the three scripts, and run each command from the repository directory:

```bash
python bruteForce.py
python dynamicProgramming.py
python simulatedAnnealing.py
```

On systems where `python` refers to Python 2, use `python3` instead.

Each script prints the chosen products, total protein, total sugar, number of products, and execution time. The sugar limit is set by `batasGula = 15` near the top of each script. If you change it, update the same value in all three scripts before comparing results.

## Files

| File | Purpose |
| --- | --- |
| [`bruteForce.py`](bruteForce.py) | Exhaustive subset search. |
| [`dynamicProgramming.py`](dynamicProgramming.py) | Table-based 0/1 knapsack solution. |
| [`simulatedAnnealing.py`](simulatedAnnealing.py) | Seeded simulated annealing search. |
| [`Snack Bar Protein and Sugar Value.csv`](Snack%20Bar%20Protein%20and%20Sugar%20Value.csv) | Input products and nutrition values. |

## Interpreting the comparison

Brute force and dynamic programming solve the integer-valued optimization problem exactly; simulated annealing is a heuristic and may return a different selection. The printed time uses `time.perf_counter()` around each algorithm call, after CSV loading. A single run is useful for exploration, but is not a controlled runtime benchmark. For a stronger comparison, repeat timing runs under the same conditions and compare the selected combinations against the exhaustive reference.

This is a programming exercise based on the supplied product table, not individualized dietary advice.
