# HW1 Written Answers

**Name: Udisha Richards**
**Student ID: 1013469**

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
| ug_tiny | plain backtracking | True | 8 | 109 | 0.1 | 9 |
| ug_tiny | MRV | True | 8 | 120 | 0.1 | 5 |
| ug_tiny | MRV + LCV | True | 8 | 7032 | 1.5 | 5 |
| ug_tiny | MRV + forward checking | True | 8 | 374 | 0.5 | 6 |
| ug_tiny | MRV + MAC | True | 8 | 1929 | 0.7 | 6 |
| ug_tiny | min-conflicts | True | 11 | 924 | 0.3 | 5 |
| ug_small | plain backtracking | gave up| 50001 | 12089035 | 2280.0 | - |
| ug_small | MRV  | gave up | 50001| 13705208 | 2377.0| - |
| ug_small | MRV + LCV | gave up | 50001 | 309669686 | 40570.9 | - |
| ug_small | MRV + forward checking | True | 24 | 4398 | 1.0 | 38 |
| ug_small | MRV + MAC | True | 22 | 57899 | 12.6 | 38 |
| ug_small | min-conflicts | True | 57 | 65284 | 10.0 | 78 |
| ug_medium | plain backtracking | gave up | 50001 | 17139881 | 3014.7 |-|
| ug_medium | MRV  | gave up | 50001 | 26951140 | 4560.7 | - |
| ug_medium | MRV + LCV | True | 4702 | 141278945 | 18185.6 | 59 |
| ug_medium | MRV + forward checking | True | 161 | 15902 | 3.6 | 65 |
| ug_medium | MRV + MAC | True | 33 | 218068 | 44.1 | 63 |
| ug_medium | min-conflicts | True | 67 | 136944 | 20.6 | 110 |

### C2.2 Analysis

**What made the biggest difference.** On `ug_small`, the solvers that returned 'true' which are MRV + forward checking, MRV + MAC and min-conflicts all avoided committing to dead ends. Forward checking and MAC clean the other courses' domains right after each assignment so they noticed dead ends immediately as an empty domain instead of many assignments later. Min-conflicts never builds a partial timetable so it cannot get stuck in a doomed branch. Plain backtracking, MRV and MRV + LCV only discover a problem when they reach a course with no legal value and they gave up at 50,001 assignments.

**The constraint graph.** The graph is complete: H2 (no two courses in the same room in the same slot) can rule out any pair of courses so every pair must be neighbours. As a result, forward checking examines every unassigned course's domain after each assignment and not just a few. The degree tie-break in MRV never separates anything, because every unassigned course has the same number of unassigned neighbours so ties fall back to the order of `csp.variables`.

**Assignments versus checks (MAC vs forward checking).** MAC reduced assignments but increased the work per step:

| Instance | Assignments (FC → MAC) | Checks (FC → MAC) | Time (FC → MAC) |
|---|---|---|---|
| ug_small | 24 → 22 | 4,398 → 57,899 | 1.0 → 12.6 ms |
| ug_medium | 161 → 33 | 15,902 → 218,068 | 3.6 → 44.1 ms |

I judged the worth by checks and time, since both solvers finish in milliseconds and by that measure MAC was not worth it on either instance. A drop in assignments on `ug_medium` could matter on larger instances but at this size forward checking is cheaper overall.

**Min-conflicts.** Min-conflicts works well here because many feasible timetables exist, so a random complete assignment is usually close to one and fixing one conflict at a time merges quickly. Its weaknesses are that a `None` result only means it ran out of steps, not that no timetable exists and that its timetables had the most back-to-back exams (78 on `ug_small`, 110 on `ug_medium`). Backtracking is exhaustive so if it returns `None` without hitting the assignment limit, it has shown that no solution exists.

**Value order.** My results depend on the order of values in `buildCSP`. With slots listed first, MRV + forward checking needed 16,343 assignments on `ug_small`. Listing rooms first (smallest capacity first) brought it down to 24 in my final run.

### C2.3 Formulation critique

Two constraints the model leaves out are special accommodations and a limit of one exam per student per day.

**Special accommodations (how I would add it).** I would add a field to the data marking which students need an accessible room and a flag on each room saying whether it is accessible. For each course, if any enrolled student needs an accessible room, `unary(course, (slot, room))` returns `False` for every room that is not accessible. This is a unary constraint, so it only shrinks each course's domain and does not change the neighbours. It is a hard constraint, because a student who cannot enter the room cannot sit the exam.

**One exam per student per day.** This is similar to H1, but compares days instead of slots: two courses that share a student must be on different days, using `data.days[slot]`. It would be a binary constraint, and I would treat it as soft because an instance may not have enough days to guarantee it for every student. It could be scored like `backToBack`.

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
| Claude | What `isConsistentWith` should check, then a simpler explanation when I didn't follow. | Claude gave me the loop skeleton and a map-colouring (crayon) analogy. I answered the analogy by hand, typed the function into `csp.py` myself and tested it. I can explain that it only checks assigned neighbours and returns False on the first clash. |

| Claude | How to adapt `isConsistentWith` to count clashes for `nConflicts`. | Claude gave hints and a fill-in-the-blank template after my first attempt, and corrected a missing `count = 0`, a stray `return False`, a typo, and where `count = count + 1` goes. I wrote the final version myself and tested it. | 

| Claude | How to write `forwardChecking`: what it should do after assigning a variable, how to record removed values so they can be undone and how to handle a dead end. | Claude explained it with the map-colouring example and gave me a skeleton with blanks. I answered the "what's left on Mahaica-Berbice's list" question by hand, filled in the blanks, and fixed the wiggly lines (using `var` and `value`, and `csp` instead of `self`). Claude gave me the dead-end code that restores removed values and returns `None`. I tested it on the Guyana map and can explain each step. |

| Claude | How to write `mrv`: how to pick the next variable and break ties. | Claude gave me a skeleton with blanks and the `(len(domains[v]), -count)` trick. I filled the blanks, Claude corrected `B not assignment` to `B not in assignment` and the undefined name to `count`, and I tested it on the Guyana map. |

| Claude | How to write `lcv`: how to order values so the least constraining one comes first. | Claude gave me a skeleton with three blanks and the `sorted(key=...)` idea. I filled in the blanks (Claude fixed an indentation bug that made it return `None`, and tested it on the Guyana map. |

| Claude | How to write `backtrackingSearch` and what has to be undone when a value fails. | Claude explained the idea step by step and gave me an outline and a skeleton with blanks. I filled the blanks, read through the undo steps, and tested it with the q6 autograder. |

| Claude | How to write `revise` for arc consistency. | Claude explained it with the map example and gave me a skeleton with blanks. I filled them in, Claude corrected my explanation of `found`/`break` (found means a matching value exists), and I tested it on the Guyana map. |

| Claude | How AC-3 works and how to write `ac3`: which pairs go back on the queue after a removal. | Claude explained it with the map example. I then write the code and  Claude corrected `== []` to `== 0` and `!= Xi` to `!= Xj`, and I tested it on the Guyana map. |

| Claude | How `mac` maintains arc consistency and how to undo its removals. | Claude explained it and gave me a skeleton with four blanks. I filled them in, Claude corrected `saved` to `saved[v]` and the empty slot in the pair, and I tested it with the q7 autograder. |

| Claude | How min-conflicts works and how to write `minConflicts`. | Claude explained it with the map example and gave me a skeleton with three blanks. I filled them in, Claude corrected `=` to `==` and `rng.choice(best)` to `rng.choice(ties)`, and I tested it with the q8 autograder. |

| Claude | How to model UG exam timetabling as a CSP: variables, values, neighbours, unary vs binary constraints. | Claude explained the modelling and gave me a skeleton with blank spaces to fill out. I filled them in and Claude corrected `B in A` to `B in data.clashes[A]`, and I tested it. |
| Claude | Why `MRV + forward checking` used 16,343 assignments on `ug_small` (limit 1000). | Claude's first two guesses (restoring domain order) did not help. Claude then suggested an experiment reordering the domain values, I ran it, and found rooms-outer ordering gave 64 assignments. I changed `buildCSP` to order by room size. |

| Claude | To give me a feedback on my draft. | Claude explained the structure gave me guiding questions and sentence frames and pointed out gaps in my drafts (for example, I had left out why the graph is complete and what min-conflicts cannot prove). I wrote the reasoning and chose my own conclusion on MAC. Claude then tidied the wording of my final draft and I checked every number against my results table. |

| Claude | To explain how a formulation critique is written. | I chose the two constraints (special accommodations and one exam per student per day) and my idea of a unary check. Claude pointed out that I needed to say which rooms are accessible and that the constraint is hard and I wrote the critique and claude tidied it. |




