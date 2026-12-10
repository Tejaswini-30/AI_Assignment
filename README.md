# Travelling Salesman Problem: local search vs genetic algorithm

**Module:** AI for Search (2026/27) · **Task:** shortest closed route through 50 cities (`data/cities_2_1.csv`, Euclidean distances)

Four algorithms are implemented and compared in Jupyter notebooks:

| Stage | Algorithms |
| --- | --- |
| Stage 1 | Hill climbing, simulated annealing, tabu search (all use 2-opt moves) |
| Stage 2 | Genetic algorithm (edge recombination crossover, insert mutation) against the best Stage 1 algorithm |

## Headline result (50 cities, 200,000 tour evaluations, 30 independent runs)

| Algorithm | Best | Mean | Worst | Std | Runs at best |
| --- | --- | --- | --- | --- | --- |
| Hill climbing | 559.865 | 571.4 | 585.6 | 6.6 | 4 |
| **Simulated annealing** | 559.865 | **570.9** | 581.9 | 6.5 | 4 |
| Tabu search | 559.865 | 575.5 | 600.7 | 12.2 | 5 |
| Genetic algorithm (Stage 2) | 563.023 | 578.5 | n/a | 9.2 | 0 |

- The exact optimum, found with an integer-programming solver, is **559.8647**, so no algorithm can do better.
- **Simulated annealing is chosen, narrowly.** It has the shortest mean at the full budget, the best worst case, and is significantly better than the genetic algorithm at 50 cities (Mann-Whitney U, p = 0.0015) and about 15 times faster.
- It is **not** significantly different from hill climbing at any budget, and hill climbing converges faster. The choice depends on the criterion (shortest mean vs speed), and the report says so.

The full write-up is the technical report (submitted separately).

## Repository layout

```
.
├── README.md
├── data/
│   └── cities_2_1.csv                 the 50 cities (header: City,X,Y)
├── notebooks/                         all notebooks, one question each (see table below)
└── results/                           every CSV and chart, one folder per notebook / algorithm
    ├── Hill_Climbing/
    ├── Simulated_Annealing/
    ├── Tabu_Search/
    ├── Genetic_Algorithm/
    ├── Compare_Stage1_Algorithms/
    ├── Final_Comparision/             Stage 2: simulated annealing vs genetic algorithm
    └── Start_City_Comparison/
```

Every notebook finds the cities file in `data/` and writes only to its own folder under `results/`. Files are overwritten on each run.

## Notebooks (what each is for, and where its output goes)

Read them in this order.

| # | Notebook | What it does | Output folder in `results/` |
| --- | --- | --- | --- |
| 1 | `hill_climbing_random_cities.ipynb` | Hill climbing on 10, 20, 30, 40 and 50 randomly chosen cities, 30 runs each; best route per size, before/after tour length. | `Hill_Climbing/` |
| 2 | `simulated_annealing.ipynb` | Simulated annealing on the same sizes; **section 3b is the start-temperature study** (1, 5, 10, 20, 50, 100, 200) that justifies the start temperature of 20; routes and before/after length. | `Simulated_Annealing/` |
| 3 | `tabu_search_random_cities.ipynb` | Tabu search on the same sizes. | `Tabu_Search/` |
| 4 | `compare_all_stage1_algorithms.ipynb` | **Stage 1 comparison.** The three algorithms at six budgets (5,000 to 200,000 evaluations) on 50 cities; convergence curves; consistency; run time; Mann-Whitney U hypothesis tests. **Section 10 repeats the comparison at 10, 20, 30, 40 and 50 cities (scalability).** | `Compare_Stage1_Algorithms/` |
| 5 | `budget_compare2.ipynb` | Same budget study with a win-probability chart and box plots. See the note on shared output folders below. | `Compare_Stage1_Algorithms/` (shared) |
| 6 | `stage2_sa_vs_genetic2.ipynb` | **Stage 2.** Genetic algorithm against simulated annealing at 10, 20, 30, 40 and 50 cities, 30 runs each; charts, convergence, best routes, hypothesis test per size. | `Final_Comparision/` |
| 7 | `start_city_all_algorithms.ipynb` | Robustness check: does simulated annealing still win if **every** algorithm starts from the same city? Four algorithms, two budgets, 30 runs. | `Start_City_Comparison/` |

> **Shared folder note:** notebooks 4 and 5 both write to `results/Compare_Stage1_Algorithms/` and use some of the same file names, so running one overwrites the other's files. To keep both, change the line `RESULTS = Path("results")/ "Compare_Stage1_Algorithms"` in one of them (for example to `"Budget_Study"`).

## How to run

1. Python 3.10 or later with: `numpy`, `pandas`, `matplotlib`, `scipy`, `jupyter`.

   ```
   pip install numpy pandas matplotlib scipy jupyter
   ```
2. Keep the folder layout above (cities file in `data/`).
3. Start Jupyter from the repository root, open a notebook in `notebooks/`, and use **Kernel → Restart & Run All**. Run each notebook from the top; cells depend on earlier cells.
4. The budget and scalability notebooks run 30 seeds at up to 200,000 evaluations and take a while. For a quick check, reduce `seeds` and `tour_evals` in the first code cell.

Each notebook prints its **selection seed**. Setting `selection_seed` to that number repeats the same random choice of cities.

## Experimental design (the same in every comparison)

- **Fair budget:** every run stops after a fixed number of tour evaluations (200,000 by default), so no algorithm gets more work than another.
- **30 independent runs** per algorithm and size (seeds 0 to 29). Parameter tuning used separate seeds (1000 to 1009), never the seeds of the final results.
- **Scalability:** 10, 20, 30, 40 and 50 cities. Smaller sizes are random selections from the 50 cities, identical for every algorithm within a comparison.
- **Measures:** best, mean, worst and standard deviation of the final tour length, runs at the best length, convergence (evaluations to get within 5% of the shortest length found), and run time.
- **Statistics:** for each pair of algorithms, H0: the final lengths come from the same distribution; H1: they differ. Mann-Whitney U test (two-sided), reject H0 when p < 0.05. Failing to reject H0 does not prove the algorithms are equal.

## Algorithm settings (chosen by grid search on the tuning seeds)

| Algorithm | Key idea | Settings |
| --- | --- | --- |
| Hill climbing | Accept only shorter tours; restart after failed moves | Restart after 2,500 failed moves |
| Simulated annealing | Accept a longer tour with probability exp(-increase / temperature); geometric cooling | Temperature 20 to 0.1 |
| Tabu search | Best of sampled moves, even if longer; recent moves forbidden; aspiration | 500 candidates, tenure 10 |
| Genetic algorithm | Population, tournament selection, edge recombination, insert mutation, elitism | Population 200, tournament 3, crossover 1.0, mutation 0.6, 2 elite |

## Where to find specific evidence

| Question | Notebook and section | Files in `results/` |
| --- | --- | --- |
| How was the start temperature chosen? | `simulated_annealing.ipynb`, section 3b | `Simulated_Annealing/sa_temperature_study.csv`, `.png` |
| Which Stage 1 algorithm is best at each budget? | `compare_all_stage1_algorithms.ipynb`, sections 5 and 6 | `Compare_Stage1_Algorithms/tour_eval_compare_summary.csv`, `..._winners.csv` |
| How quickly does each converge? | same, section 8 | `convergence_table.csv`, `convergence_curves.png` |
| Are the differences bigger than chance? | same, hypothesis test cell in section 9 | `tour_eval_statistics.csv`, `tour_eval_p_values.png` |
| How does it scale from 10 to 50 cities? | same, section 10 | `city_size_summary.csv`, `city_size_statistics.csv`, `city_size_boxplots.png` |
| Simulated annealing vs genetic algorithm? | `stage2_sa_vs_genetic2.ipynb` | `Final_Comparision/sa_vs_ga_summary.csv`, `sa_vs_ga_statistics.csv`, `sa_vs_ga_boxplots.png`, `sa_vs_ga_best_routes_50.png` |
| Does a fixed start city change the ranking? | `start_city_all_algorithms.ipynb`, section 4 | `Start_City_Comparison/start_city_statistics.csv`, `start_city_boxplots.png` |

## Code quality

Python (NumPy, pandas, Matplotlib, SciPy), written to PEP 8 with docstrings on the main functions. Distances are computed once in a matrix, and all algorithms share the same `tour_length` and `reverse_segment` (2-opt) helpers.

## AI-use declaration

The code, notebooks and report were drafted with the help of an AI assistant (Claude, by Anthropic). I reviewed the code, ran the experiments and understand the methods and results described here. *(Edit to match the module's wording.)*
