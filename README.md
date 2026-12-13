# Scheduling DAG Workflows on Heterogeneous Cloud Resources

> C++ implementation behind the paper **"Scheduling of DAG Workflows on Heterogeneous Cloud Resources"**, published at **IEEE MIUCC 2026** (Cairo, Egypt).
>
> 📄 [Read the paper on IEEE Xplore](https://ieeexplore.ieee.org/document/11794555) · DOI: [10.1109/MIUCC70118.2026.11794555](https://doi.org/10.1109/MIUCC70118.2026.11794555)

## The problem

Scientific workflows are often modeled as **Directed Acyclic Graphs (DAGs)**: each node is a task, and each edge is a data dependency. A task can start only after its predecessors finish and send their outputs.

Running such a workflow in the cloud means assigning every task to one of several **virtual machines (VMs) with different speeds**, so that the whole workflow finishes as early as possible. Minimizing this finish time (the **makespan**) is NP-hard, so practical schedulers rely on heuristics.

## What this project does

It implements and compares five schedulers on the same DAGs:

| Scheduler | Approach | Source |
|---|---|---|
| **HEFT-A** | Greedy: HEFT priority ranking with earliest-finish-time VM selection (append-only) | `core/heft.cpp` |
| **Bounded-Lookahead HEFT** | HEFT that looks a few steps ahead before committing a task | `core/dp.cpp` |
| **EDP-HEFT** | Beam-pruned dynamic programming, seeded with the HEFT-A schedule | `core/Edp.cpp` |
| **Divide & Conquer** | Splits the DAG, schedules the parts and combines them | `core/dac.cpp` |
| **Merge** | Structure-aware hybrid that picks a strategy based on the DAG's shape | `core/merge.cpp` |

For each scheduler the program reports the makespan and the task-to-VM assignment, so they can be compared side by side.

## Key results (from the paper)

- 21 workflow traces × 5 VM pool sizes × 3 VM-speed seeds = **315 configurations**.
- In **79.7%** of cases, at least two schedulers tied for the best makespan.
- **EDP-HEFT** had the best average rank and never did worse than HEFT-A. It improved on HEFT-A in 23.8% of 3-VM configurations, against 7.9% of 50-VM configurations.
- **Merge** produced the largest single improvement (**8.38%**), but did worse than HEFT-A in 44.4% of cases, so it needs threshold tuning before practical use.

**Takeaway:** the best scheduler depends on the number of VMs and on the workflow's structure.

## Project structure

```
core/      Scheduler implementations (heft, dp, Edp, dac, merge)
models/    Data types: DAG, Task, VM, AlgorithmResult
utils/     Random DAG generator and validation
Paper/     LaTeX source and PDF of the paper
main.cpp   Entry point: builds a DAG, validates it, runs all schedulers
test_ratios.ps1  Runs the program across several task/VM ratios
```

## How to run

**Windows (Visual Studio 2022):**
```bat
build_and_run.bat
```

**Any OS (g++):**
```bash
g++ -std=c++17 -O2 -I. -Imodels -Icore -Iutils main.cpp core/*.cpp utils/dag_generator.cpp -o scheduler
./scheduler
```

The program asks for the number of tasks and VMs (press Enter to keep the defaults). It then generates a random DAG, checks that it is valid, and prints the results of all five schedulers.

## Authors

Ahmed Mahmoud, Fatma Ashraf, Jana Khatab, **Mahmoud Emam**, Shaza Ali, Ashraf AbdelRaouf. Misr International University.

## Cite

```bibtex
@inproceedings{emam2026dag,
  title     = {Scheduling of DAG Workflows on Heterogeneous Cloud Resources},
  author    = {Mahmoud, Ahmed and Ashraf, Fatma and Khatab, Jana and Emam, Mahmoud and Ali, Shaza and AbdelRaouf, Ashraf},
  booktitle = {2026 International Mobile, Intelligent, and Ubiquitous Computing Conference (MIUCC)},
  year      = {2026},
  publisher = {IEEE},
  doi       = {10.1109/MIUCC70118.2026.11794555}
}
```
