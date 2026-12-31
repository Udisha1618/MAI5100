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
Value iteration (discount 0.90, 200 iterations): policy (value)
level | dry            | wet           
    5 | relief (-9.7)  | relief (-15.0)
    4 | relief (-6.8)  | relief (-10.6)
    3 | sluice (-3.3)  | sluice (-8.1) 
    2 | hold (-0.9)    | sluice (-4.5) 
    1 | hold (-0.5)    | hold (-2.4)   
    0 | hold (-5.1)    | hold (-2.7) 

```

Explanation for the operators:
Overall, the more water in the conservancy, the more the operator should release. In both seasons, hold at levels 0 and 1, use the sluices at level 3 and open the relief channels at levels 4 and 5. The only difference is level 2, where you hold in the dry season but use the sluices in the wet season.

At level 2 in the wet season, the operator should use the sluices because more water is likely to arrive from rain and releasing some now makes room for it and lowers the risk of the level becoming dangerously high. In the dry season inflow is less likely, so it is better to keep the water for irrigation and supply.

Relief is worth its cost at levels 4 and 5 because it reduces the risk of a breach (−100), which is far worse than the −6 cost. At low levels there is little or no breach risk, so relief would cost money and leave too little water for irrigation and supply.

### B2.2 Discount

| State | γ = 0.5 | γ = 0.9 | γ = 0.99 |
|---|---|---|---|
| ('dry', 0) | hold | hold | hold |
| ('dry', 1) | hold | hold | hold |
| ('dry', 2) | hold | hold | hold |
| ('dry', 3) | sluice | sluice | sluice |
| ('dry', 4) | relief | relief | relief |
| ('dry', 5) | relief | relief | relief |
| ('wet', 0) | hold | hold | hold |
| ('wet', 1) | hold | hold | hold |
| ('wet', 2) | **hold** | sluice | sluice |
| ('wet', 3) | sluice | sluice | **relief** |
| ('wet', 4) | relief | relief | relief |
| ('wet', 5) | relief | relief | relief |

Explanation:

Compared with γ = 0.9, only two states change action, both in the wet season. With γ = 0.5, level 2 changes from sluice to hold because the operator cares less about future danger and will not pay to release now. With γ = 0.99, level 3 changes from sluice to relief, because a future breach matters more, so it is worth paying extra to lower the level early.

A discount of 0.99 best matches a government agency because it is responsible for the dam all the time, so a breach a few months from now should matter almost as much as one now.

### B2.3 Simulation

| Policy | Average reward | Breach rate |
|---|---|---|
| Value iteration | -9.13 | 0.0% |
| Threshold rule | -11.56 | 0.0% |
| Always hold | -98.74 | 100.0% |
| Always relief | -189.66 | 0.0% |

Explanation:

Value iteration does better than the threshold rule because it considers the season. At level 2 in the wet season, it uses the sluices to make room for it to likely, while the threshold rule holds.

"Always hold" breaches in every season because no water is ever released, so inflows keep raising the level until it passes the maximum.

"Always relief" never breaches but scores worst. The water level drops, especially in the dry season when inflow is less likely, leaving too little water. Paying for relief every week (26 × −6 = −156) is also very costly.

### B2.4 Learning

| Episodes | States agreeing with value iteration | Average reward | Breach rate |
|---|---|---|---|
| 200 | 11 of 12 | -8.70 | 0.0% |
| 2,000 | 11 of 12 | -11.56 | 0.0% |
| 20,000 | 11 of 12 | -8.70 | 0.0% |

Explanation:
Q-learning chose relief instead of sluice at ('wet', 3) after 200 and 20,000 episodes and hold instead of sluice at ('wet', 2) after 2,000 episodes.

The mistakes are at wet levels 2 and 3 where the policy changes how much water it releases. I expect the two best actions there have similar values, so small errors in the estimates can swap which looks better. A score of -8.70 does not mean Q-learning is better than value iteration because the simulation measures undiscounted reward over 26 weeks, while value iteration maximises discounted reward.

Real operators cannot let the dam breach in order to learn. Model-free Q-learning learns from experience which includes bad outcomes as well, so it is risky to train on the real dam. It is safer to use value iteration on a model or to train Q-learning in a simulation first. This depends on the model being accurate.

### B2.5 Model critique
The model leaves out two things: the capacity of the Mahaica River (including the effect of tides) and water demand from farms.

To include river capacity, I would change the state to (season, level, river), where river is 'high' (a week of spring tides, with less room for relief water) or 'low'. For the transitions, the river condition would stay the same next week with probability 0.5 and change with probability 0.5 (made-up values), independently of the season and water level. For the rewards, using relief when river is 'high' would get an extra penalty of -10, because it is more likely to flood farms and villages downstream. All other rewards would stay the same.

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

| Claude | Help with Q7 (modelling the EDWC) using worked examples and fill-in-the-blanks | Filled blanks with hints and corrections; Claude supplied the function structure and some answers. Added the code and passed the autograder |

| Claude | Feedback on my B2.1 explanation of the policy | Used its polished wording and suggested structure which are all based on my answers. |

| Claude | Help with B2.2 (discount): comparing outputs and explaining the changes | Identified the changes and gave my reason |

| Claude | Help with B2.3 (simulation): comparing the four policies | Gave my reasons with guiding questions and used Claude's polished paragraphs. |

| Claude | Help understanding and coding Q4 (epsilon-greedy) with explanations | Recieved code with fill in the blanks which i filled and then it passed the autograder (2/2). |

| Claude | Help with B2.4 (learning): interpreting the Q-learning runs | Claude summarised my outputs and corrected my explanations, added minor details |

| Claude | Help with B2.5 (model critique) | Chose the two things that were left out and answered guiding questions. Claude suggested refinements and example values and made corrections to the critique that I wrote. |


