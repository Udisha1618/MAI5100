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
| ug_tiny | plain backtracking | | | | | |
| ug_tiny | MRV | | | | | |
| ug_tiny | MRV + LCV | | | | | |
| ug_tiny | MRV + forward checking | | | | | |
| ug_tiny | MRV + MAC | | | | | |
| ug_tiny | min-conflicts | | | | | |
| ug_small | ... | | | | | |
| ug_medium | ... | | | | | |

### C2.2 Analysis

### C2.3 Formulation critique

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





