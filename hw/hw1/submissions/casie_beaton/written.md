# HW1 Written Answers

**Name:**
**Student ID:**

---

## Autograder output

Paste the "Provisional grades" block from `python autograder.py --no-graphics`:

```
```

---

## Part C: UG Exam Timetabling

### C2.1 Results table

| Instance | Solver | Solved | Assignments | Checks | ms | Back-to-back |
|---|---|---|---|---|---|---|
| ug_tiny | plain backtracking |True|8 |183 |0.1 |5 |
| ug_tiny | MRV |True |8 |180 |0.2 |5 |
| ug_tiny | MRV + LCV |True |8 |7092 |3.3 |5 |
| ug_tiny | MRV + forward checking |True |8 |375 |0.9 |5 |
| ug_tiny | MRV + MAC |True |8 |2292 |4.7 |5 |
| ug_tiny | min-conflicts |True |13 |840 |5.3 |9 |
| ug_small |plain backtracking |True |20 |1833 |0.5 |45 |
| ug_small |MRV | True |806 |223420 |122.5 |69 |
| ug_small |MRV + LCV |gave up |50001 |394454828 |167618.0 |- |
| ug_small |MRV + forward checking |True |20 |4350 |2.6 |37 |
| ug_small |MRV + MAC |True |20 |65496 |84.7 |37 |
| ug_small |min-conflicts |True |35 |16492 |13.5 |80 |
| ug_medium |plain backtracking |True |28 |3983 |1.0 |98 |
| ug_medium |MRV  |True |28 |4965 |3.0 |55 |
| ug_medium |MRV + LCV |True |303 |5540340 |2665.2 |119 |
| ug_medium |MRV + forward checking |True |28 |11465 |7.1 |82 |
| ug_medium |MRV + MAC  |True |28 |252791 |247.8 |82 |
| ug_medium |min-conflicts   |True |344 |650052 |293.6 |66 |



### C2.2 Analysis
Biggest difference: forward checking made the biggest difference. Any two courses can clash over a room so the constraint graph is complete and MRV degree tie break is always tied. Ordering the courses by their real clashes such as a shared student or lecturer fixed this, cutting MRV + forward checking on ug_small assignments to 20. Forward checking works well because each assignment removes values from many neighbours (MRV alone needed 806)

LCV: not worth it because it checks every value of every unassigned neighbour (5.5 million checks on ug_medium, against 4965 for MRV) but removes nothing from the domains so it still gave up on ug_small.

Fewer assignments but more checks: on the hard Sudoku MAC used fewer assignments than forward checking (1,096 against 2,107) but four times the checks. So it was not worth it. On the timetables it only matched forward checking assignments and used 15-22 times the checks on ug_small and ug_medium.

Min-conflicts: works well because it starts with a full timetable and repairs one clash at a time, so an early bad choice can't trap it. But if it fails it can't tell you whether a solution exists. Backtracking can because it searches every possibility.


### C2.3 Formulation critique
1- Combined exams across campuses (hard constraint): one course examined in the same slot at Turkeyen and Berbice campuses needs a room on each campus
2- At most one exam per student per day (soft constraint): as a hard constraint courses that share a student would need different days. But ug_medium has 12 courses that all share students with each other and only 6 days, so no timetable would exist if it were a hard constraint.

### Bonus: improveTimetable (optional)

Method, and back-to-back count before and after on `ug_medium`:

---

## Part D: Written Problems

### D1. Arc consistency by hand

1. Constraint graph:
2. AC-3 trace (queue and domain reductions, in order):
3. What AC-3 alone tells you:
4. Why two colours are impossible:

### D2. Backtracking with forward checking (R&N 6.8, adapted)

| Step | Assignment | Domains after forward checking | Backtrack? |
|---|---|---|---|
| 1 | A1 = | | |

Final colouring:

### D3. Local search

1.
2.

### D4. Game trees

1. Root value, action, and leaves not evaluated:
2. Expectimax root value and action; why Pacman might prefer expectimax:
3. Non-zero-sum games:

---

## Generative AI Log

| Tool | What I asked | How I used the answer |
|---|---|---|
| Claude Code (Claude Opus 5.5), 2026-12-14 | Asked it to analyze the homework repository and create a `CLAUDE.md` guide (setup; no homework question was asked). | It read the handout, starter code and test files, ran the autograder on the unmodified starter code (0/48), and wrote a guide to the commands, code structure and course rules. The guide is kept outside the repository. It also pointed out the deadline, the missing fork and commits, and that the autograder loads `csp.py` twice. No solution code or written answers were produced. |
| Claude Code (Claude Opus 5.5), 2026-12-14 | Asked it to keep this Generative AI log, recording how it is used and in what contexts. | It wrote the entries in this table. |
| Claude Code (Claude Opus 5.5), 2026-12-14 | Asked it to check and vet my Part B code (q6, q7, q8 in `csp.py`), which was already implemented. | It reviewed the code, ran the autograder (q6 6/6, q7 5/5, q8 4/4) and compared the solver with brute force on 4,000 random CSPs, finding no mismatches. It suggested handling empty domains in `ac3` and `minConflicts`, speeding up `minConflicts`, and fixing comment typos.|
| Claude Code (Claude Opus 5.5), 2026-12-15 | Part C, q9: my `buildCSP` in `timetable.py` was getting 0 from the autograder, and MRV gave up while other solvers succeeded. Asked for help finding out why. | It found that the model was correct, but the order of values in the domains made the search exceed the autograder's assignment limit. It suggested the fix (list the `(slot, room)` values room by room instead of slot by slot), gave me the exact replacement line for `domains`, and tested it on a separate copy and on shuffled instances. It also explained why MRV without inference gives up and why min-conflicts gets stuck on `ug_medium`. I replaced line 87 in timetable.py but this still scored zero for question 9|
| GPT 6, 2026-12-15 | Part C, q9: my `buildCSP` in `timetable.py` was getting 0 from the autograder, and MRV gave up while other solvers succeeded. Asked for help finding out why. | Said the fix was to list the courses in buildCSP by how many others they really clash with (shared student or lecturer), most first, instead of in file order. I did this and it worked because the room rule links every course to every other, so MRV's degree tie-break is always tied and falls back to list order, which now places the hardest courses first while there are still slots free for them. |
| Claude Code (Claude Opus 5.5), 2026-12-15 | Asked it to check and vet my updated `buildCSP` in `timetable.py` (the GPT 6 suggestion above) and `written.md`. | It reviewed the code, ran the autograder (q9 8/8) and the three Part C experiments, and tested the course ordering on 40 shuffled versions each of `ug_small` and `ug_medium`, where it did better than Claude's earlier room-by-room suggestion. It confirmed the explanation of the tied degree heuristic, pointed out that min-conflicts can still get stuck on `ug_medium`, and listed what is unfinished in `written.md`. |
| Claude Code (Claude Opus 5.5), 2026-12-17 | Part C: asked why MRV + LCV gives up on `ug_small` but solves `ug_tiny` and `ug_medium`, while q9 still gets full marks from autograder. | It traced the search and explained the cause: without inference the domains never shrink, so LCV scores ignore which slots are already used; on `ug_small` the 9th assignment makes the problem unsolvable and the search never gets back to it within 50,000 assignments. It also noted that q9 has no LCV test.|
| Claude Code (Claude Opus 5.5), 2026-12-17 | Submission: I had cloned the course repository instead of forking it. Asked how to get my work into a repository on my own GitHub account. | It checked the state of my local repository and gave me the steps and git commands for forking, changing the remotes, committing and pushing. I followed these steps connect to my existing repo form from HW0|
