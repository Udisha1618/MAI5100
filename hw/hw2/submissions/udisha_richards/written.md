# HW2 Written Answers

**Name:Udisha Richards**
**Student ID: 1013469**
**Late days used on this homework:**

---

## Autograder output

Paste the "Provisional grades" block from `python autograder.py --no-graphics`:

```
```

---

## Part B: Managing the East Demerara Water Conservancy

### B2.1 The optimal policy

Output of `python edwc.py`:

```
```

Explanation for the operators:

### B2.2 Discount

| State | γ = 0.5 | γ = 0.9 | γ = 0.99 |
|---|---|---|---|
| | | | |

Explanation:

### B2.3 Simulation

| Policy | Average reward | Breach rate |
|---|---|---|
| value iteration | | |
| threshold rule | | |
| always hold | | |
| always relief | | |

Explanation:

### B2.4 Learning

| Episodes | States agreeing with value iteration | Average reward | Breach rate |
|---|---|---|---|
| 200 | | | |
| 2,000 | | | |
| 20,000 | | | |

Explanation:

### B2.5 Model critique

---

## Part C: Written Problems

### C1. A rice farmer's MDP

1. Value iteration:

   | k | V_k(F) | V_k(G) | V_k(R) |
   |---|---|---|---|
   | 0 | 0 | 0 | 0 |
   | 1 | | | |
   | 2 | | | |
   | 3 | | | |

2. Policy from V_3 (with Q-values):
3. Exact policy evaluation of π_0:
4. Policy improvement:

### C2. Learning to fish off the Essequibo coast

1. Direct evaluation:
2. TD learning:

   | After episode | V(Shore) | V(Bank) | V(Deep) |
   |---|---|---|---|
   | 1 | | | |
   | 2 | | | |
   | 3 | | | |
   | 4 | | | |

3. Q-values after episode 4, and greedy actions at Bank and Deep:
4. Why the greedy action at Deep is surprising:

### C3. Approximate Q-learning

1.
2.
3.
4.

### C4. Exploration

1.
2.
3.

---

## Generative AI Log

| Tool | What I asked | How I used the answer |
|---|---|---|
| Claude | Help understanding and coding Q1 (Value Iteration), with explanations | Received codes with blanks to fill for all three functions which I filled and used the explanations and a practice calculation to understand how it works. | 

| Claude | Help with Q2 (Policies): what discount, noise and living reward do | Chose and tested values for the five behaviours with explanations and hints, then filled in `analysis.py` and ran the autograder. |

| Claude | Help with Q3 (Q-Learning) using fill-in-the-blanks | Answered blanks for the four functions, with hints and corrections where I was wrong, then added the code and passed the autograder (5/5). |




