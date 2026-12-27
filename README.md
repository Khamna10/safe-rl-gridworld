# Safe RL in a Gridworld: Reward vs Safety Trade-off

A small learning project comparing a normal reinforcement learning agent with a safety-constrained (Lagrangian) agent. It is inspired by research on safe reinforcement learning, including work from Prof. Balaraman Ravindran's group at IIT Madras. It is a **simplified, tabular toy version**, not PPO and not a reproduction of any paper.

## The environment
A 6x6 grid. The agent starts at the top-left and must reach the goal at the top-right.
- Each step gives reward -1; reaching the goal gives +20.
- A wall of **hazard cells** (column 3, rows 0 to 4) blocks the direct route. Entering a hazard cell costs 1 safety point.
- The shortest route (5 steps) goes through a hazard cell. A safe route exists but is much longer (about 15 steps, going around the bottom).

## What I did
- **Normal agent:** tabular Q-learning that maximises reward only.
- **Safe agent:** the same Q-learning, but each hazard step is penalised by a weight lambda. After every 20 training episodes, lambda is increased if the greedy policy still enters hazards (budget = 0 hazard steps). This is a simple Lagrangian / dual-ascent approach.
- Trained for 6,000 episodes, repeated over 5 random seeds, and plotted the average greedy-policy behaviour during training.

## Results
<img width="1486" height="390" alt="resultsrl" src="https://github.com/user-attachments/assets/08401424-5a14-4d7b-b754-0fe5142d97af" />


- The normal agent always took the hazard shortcut: 1 hazard step per episode and a return of about 15.
- The safe agent started the same way, then after roughly 1,200 episodes switched to the safe route: 0 hazard steps, with a return of about 5.
- Lambda rose steadily to about 13.5 and then levelled off once the agent stopped entering hazards.
- So in this environment, enforcing safety cost about 10 points of return. That is the reward versus safety trade-off.

## Limitations
- A tiny, deterministic gridworld with one layout, one safety budget (0), and 5 seeds.
- Tabular Q-learning only, so no neural networks or policy-gradient methods such as PPO.
- Lambda settings (learning rate 0.2, update every 20 episodes) were not tuned.
- The lambda plateau of about 13.5 is read from the chart and depends on my reward values.

## How to run
Open the notebook in Google Colab and run all cells. It needs only numpy and matplotlib. Runtime is about a minute.
