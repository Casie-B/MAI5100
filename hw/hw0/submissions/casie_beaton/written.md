# HW0 Written Answers

**Name: Cassie Beaton**
**Student ID: 1031329**

---

## Part B: Written Problems

### B1. State spaces and uninformed search

1.
2.
3.
4.

### B2. Problem formulation and heuristics

1.
2.
3.
4.

### B3. Proofs about heuristics

1.
2.
3.

### B4. Hand trace: Bartica to Ituni

Straight-line distances to Ituni (km) used for A*:

| Town | h (km) |
|---|---|
| | |

**BFS** (expansion order, fringe at each step):

**UCS** (expansion order, fringe and g at each step):

**A\*** (expansion order, fringe with g, h, f at each step):

| Algorithm | Route | Cost (km) | Optimal? |
|---|---|---|---|
| BFS | | | |
| UCS | | | |
| A* | | | |

Why A* expanded fewer (or not fewer) nodes than UCS:

---

## Part C: Route Planning in Guyana

### Autograder output

Paste the final lines of `python autograder.py --no-graphics`:

```
```

### Heuristic for the "hours" cost mode

Explain the speed you divide by and why it guarantees admissibility:

### C3.1 Results table

| Start → Goal | Mode | Algorithm | Cost | Expanded | ms | Route |
|---|---|---|---|---|---|---|
| | | BFS | | | | |
| | | DFS | | | | |
| | | UCS | | | | |
| | | Greedy | | | | |
| | | A* | | | | |

### C3.2 Analysis

### C3.3 Formulation critique

---

## Part D: Search vs. LLMs

### D1. Transcripts

For each instance: model and version, exact prompt, full response.

#### Instance 1

#### Instance 2

#### Instance 3

#### Instance 4 (8-puzzle)

#### Instance 5 (8-puzzle)

### D2. Evaluation

| Instance | LLM answer valid? | LLM cost | Optimal cost (A*/BFS) | Hallucinations? |
|---|---|---|---|---|
| | | | | |

### D3. Reflection (200–300 words)

---

## Generative AI Log

List every use of generative AI for this homework, excluding the Part D experiments above.

| Tool | What I asked | How I used the answer |
|---|---|---|
| Claude Code (Claude Opus 5.5) | 2026-11-09: Ran `/init` so Claude would read the repository and the HW0 instructions, and asked it to keep this Generative AI log for the homework. | Claude keeps this log of its actions and contributions.|
| Claude Code (Claude Opus 5.5) | 2026-11-09: Asked for help setting up my HW0 workspace and how to approach Q1 (DFS). | **WorkSpace Setup** Claude checked my submission folder against the README, committed the unmodified starter code, summarised the HW0 requirements and set up the development environment. |
| Claude Code (Claude Opus 5.5) | 2026-11-09: Asked why BFS run gave an error. | **Debugging** Claude ran the Q1 and Q2 autograder and explained that `breadthFirstSearch` still had the `util.raiseNotDefined()` placeholder. It also found a bug in `depthFirstSearch`: `actions.append(action)` returns `None` and modifies the shared list. Code should instead build a new list for each successor. It also pointed out that DFS should return an empty list when no goal is found so I made these fixes.|
| Claude Code (Claude Opus 5.5) | 2026-11-09: Asked Claude to check my DFS and BFS. | **Code review** Claude ran the Q1 and Q2 autograder (both 3/3) and the 8-puzzle with my BFS, then read through `depthFirstSearch` and `breadthFirstSearch`. It pointed out that neither function returns an empty list when the frontier runs out. Added return lines after loop in both functions.|
| Claude Code (Claude Opus 5.5) | 2026-11-09: Asked why Pacman didn't move when running UCS. | **Debugging** Claude ran the Q3 autograder, which showed `uniformCostSearch` returning an empty solution with no states expanded. It explained that an extra `frontier.pop()` before the `while` loop removes the start state, so the loop never runs and the function returns `[]`, leaving Pacman with no actions to take.|
| Claude Code (Claude Opus 5.5) | 2026-11-09: Asked why D is expanded in the `astar_1_graph_heuristic` test solution when G looked cheaper from C. | **Conceptual explanation** Claude traced the test step by step and explained that A* pops the lowest f = g + h from the whole frontier, not only among the current node's children. D was added from S (g = 5, f = 6.0625) and expanded before C (f = 6.125). The D reached through C (f = 7.0625) was never expanded because G (f = 7) was popped first. It also explained why B is never expanded and why G does not appear in `expanded_states`.|
| Claude Code (Claude Opus 5.5) | 2026-11-09: Asked Claude to check my A*. | **Code review** Claude ran the Q3 and Q4 autograder (both 3/3) and `bigMaze` with `manhattanHeuristic` (Pacman won), then read through `aStarSearch`. It confirmed that the priority uses g + h while the stored cost stays the real g, and found no issues.|
| Claude Code (Claude Opus 5.5) | 2026-11-12: Asked why `currentPosition` throws 'is not defined' error in the `CornersProblem.getSuccessors` snippet. | **Debugging and conceptual explanation** Claude explained that `currentPosition` in the provided snippet is a placeholder for the current position, which `x, y = state` already unpacks, so the snippet's line can be removed instead of duplicated.|
| Claude Code (Claude Opus 5.5) | 2026-11-12: Asked why Pacman only goes to the bottom-right corner and stays there on `tinyCorners`. | **Debugging** Claude explained that BFS reaches the four corners on different branches, and the shared `self.visitedCorners` set reaches 4 when the last corner is popped. `isGoalState` then returns the path to that one corner. It explained that which corners have been visited needs to be part of the state.|
| Claude Code (Claude Opus 5.5) | 2026-11-12: Asked Claude to confirm my `CornersProblem` passes. | **Code review** Claude ran the Q5 autograder (3/3) and `mediumCorners` with BFS (cost 106, 2448 nodes expanded, Pacman won), then read through `getStartState`, `isGoalState` and `getSuccessors`. It pointed out that algorithm ran with more nodes expanded than necessary. I didnt adjust this since pacman won and the autograder scored me 3/3 with the code as is |
| Claude Code (Claude Opus 5.5) | 2026-11-12: Asked why Pacman gets stuck in the bottom-right corner for Q6 and why `cornersHeuristic` only scores 2/3. | **Debugging and conceptual explanation** Claude ran the Q6 autograder and `AStarCornersAgent` on `tinyCorners`, `mediumCorners` and `bigCorners`. Pacman won on all three, so the stuck run could not be reproduced. It explained that the lost point is because the heuristic expands 1357 nodes on `mediumCorners`, above the 1200-node threshold for full credit, and that the max Manhattan distance to one remaining corner ignores the cost of reaching the other remaining corners.|
| Claude Code (Claude Opus 5.5) | 2026-11-12: Shared the command I ran for Q6 (no `-l` layout). | **Debugging** Claude reran the command and explained that without `-l`, `pacman.py` uses the default `mediumClassic` layout, which has ghosts and food outside the corners. Pacman follows the corners path, then stops with food left, and the game only ends when a ghost catches him. It suggested adding `-l mediumCorners` which I did and got a sucessful run |
