# CS453 AI Project - Campus Delivery Agent

**Student:** [Ali Amer Ali Dudd] (ID: 09225521)  
**GitHub username:** m09225521-ship-it  
**Project choice:** Campus Delivery Agent  
**Assigned variant:** Variant 2 | Start: S | Target: E | Removed edge: ('C', 'F')

## Open the notebook

[Open in Colab](https://colab.research.google.com/github/m09225521-ship-it/Ali_Amer_09225521/blob/master/project.ipynb)

Private repositories require authorized access; this link does not make the project public.

## Task and scope

The Campus Delivery Agent starts at location `S` carrying a parcel and must navigate an 8-node undirected campus graph (unit-cost roads) to reach the target building `E` and legally execute the `deliver` action. Scope limits: unit-cost roads only, static deterministic environment without obstacles, and a single parcel delivery per mission.

## Files and environment

- `project.ipynb`: agent simulator, BFS, A*, assigned mission outputs and explanations.
- `README.md`: overview and run instructions.

Python 3 / Colab CPU. Uses only Python's standard library (`copy`, `collections`, `heapq`, `platform`).

## Run steps

1. Open `project.ipynb` in Colab using authorized GitHub access, or download it and use Colab's Upload tab.
2. No extra file uploads are required; the initial graph is defined in code.
3. Restart the session and run all cells in order (`Runtime > Restart session and run all`). Inspect the assigned mission outputs for Variant 2 (`S -> E`).

## Progress

| Milestone | Status | Evidence |
|---|---|---|
| Setup | Completed | Workbook configured with Student ID `09225521` |
| Agent and simulator | Completed | Legal actions (`move`, `deliver`) and task goal |
| BFS baseline | Completed | Working uninformed search and assigned mission (`S -> E`) |
| A* search | Completed | Working informed search with supplied admissible heuristic |

## Search methods

- **BFS (uninformed):** Uses a FIFO queue and visited tracking to explore layer by layer without a heuristic, guaranteeing a minimum-move path on this unit-cost graph.
- **A* (informed):** Uses a priority queue ordered by `f(n) = g(n) + h(n)` with the supplied admissible `HEURISTICS` table (shortest distances in the original graph before edge `C-F` was removed).

## Sources and assistance

- Used the supplied `REFERENCE_GRAPH`, `VARIANTS`, `make_variant`, and `HEURISTICS` table from the CS453 two-week project workbook.
- Used an AI assistant to help structure the PEAS description, simulator validation logic, BFS, and A* implementations, then ran and verified all outputs in Colab.
