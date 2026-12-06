# Learning to Race: Search, Supervised, and Reinforcement-Learning Drivers

**Course:** CSE440 – Artificial Intelligence
**Project:** Self-driving car racing game

## 1. Idea in one paragraph

We build a 2D top-down racing simulator and then build several AI "drivers" for it, each using a technique from the course. Every driver sees the same thing (distance sensors + speed) and picks from the same 6 actions, so they can be compared fairly: lap success rate, lap time, and how well they handle a track they never trained on. The final product is (a) the simulator/game, (b) the drivers, (c) a comparison with plots, and (d) a short report and demo.

**Research question:** *How do search-based, supervised, and reinforcement-learning approaches compare when learning to drive a racing track, and which generalize to unseen tracks?*

## 2. Mapping to course topics

| Course topic | Where it is used in the project |
|---|---|
| BFS / DFS | Path planning on the track occupancy grid: BFS finds the shortest path (an approximate racing line); DFS is the contrast (finds *a* path, not a short one). |
| UCS, A\* | Planners with cost = travel distance/time; A\* with a straight-line heuristic. Compare nodes expanded and path cost against BFS/DFS. |
| MDP | The formal model of the racing environment (states, actions, transitions, rewards, discount); basis for value/policy iteration and all RL phases. |
| Linear regression, classification | Imitation drivers: regression predicts a steering value from sensors; logistic/softmax classification predicts the discrete action. |
| Neural network, optimization, regularization | MLP imitation driver; compare SGD, momentum, Adam; L2 and early stopping to control overfitting. |
| Unsupervised learning | k-means clusters sensor readings into a small number of states for tabular Q-learning; PCA/clusters to visualize driving situations. |
| Extension modules (see 4b) | HMM, Bayesian network, expectiminimax, alpha-beta pruning, minimax theorem, CSP, backtracking, CNF. |
| KNN | Behaviour cloning: the planner/expert drives, we store (sensor state → action), a KNN driver imitates it. |
| Gradient descent | (1) Softmax-regression / small neural-net imitation driver trained by GD. (2) Approximate Q-learning with a linear Q-function trained by semi-gradient descent. |
| Machine learning (supervised) | Train/validation split, accuracy of imitation, overfitting vs `k`. |
| Model-based RL | Estimate transition + reward model from experience on a discretized state space, then value iteration / policy iteration. |
| Monte Carlo (model-free) | First-visit MC control with epsilon-greedy exploration. |
| Q-learning | Tabular Q-learning on the discretized state; compare with SARSA (optional). |
| Exploration vs exploitation | Epsilon schedules, ablation. |

## 3. Common setup (so comparisons are fair)

- **Track:** closed centerline with constant width; occupancy grid precomputed (also used for BFS/DFS).
- **Car:** kinematic model. Speed in [2, 14] m/s. Higher speed means a wider turning circle, so the driver must brake before corners.
- **Actions (6):** steer {left, straight, right} x throttle {accelerate, brake}.
- **Observation (8 numbers):** 5 ray distances (-60, -30, 0, +30, +60 deg), speed, lateral offset from centerline, heading error.
  Sensor-only drivers use just the first 6 (rays + speed). Offset/heading are for analysis and for building the expert.
- **Reward:** +progress along the track, small time penalty, big crash penalty, lap bonus.
- **Episode ends:** crash (leaving the road), lap completed, driving backwards, or time limit.
- **Metrics:** lap success rate, mean progress (fraction of a lap), mean lap time (successful laps), crash rate, training samples/episodes to first lap.

## 4. Phases

Progress per phase is tracked in `README.md`.

| # | Phase | Output |
|---|---|---|
| 1 | Simulator: tracks, car, sensors, reward, rule-based baseline | `env.py`, `tracks.py`, baseline demo images |
| 2 | Search planner: BFS, DFS, UCS and A\* on the grid, waypoint-following controller (the "expert") | `planning.py`, comparison of path length + nodes expanded |
| 3 | Supervised drivers: KNN imitation, then gradient-descent softmax/MLP imitation; dataset collection; DAgger-style fix for compounding errors (optional) | `imitation.py`, accuracy + driving results vs `k` |
| 4 | Model-based RL: discretize state, estimate model, value iteration | `tabular.py` (k-means states, MDP estimate, VI/PI) |
| 5 | Model-free RL: Monte Carlo control, tabular Q-learning (+ SARSA optional) | `mc_control.py`, `qlearning.py`, learning curves |
| 6 | Function approximation: linear Q-learning with gradient descent over continuous features | `approx_q.py` |
| 7 | Experiments: all drivers on all tracks, train-on-A / test-on-B, ablations (discretization, epsilon, alpha, gamma, k) | tables + plots |
| 8 | Playable game: human vs AI, replay of AI runs (needs pygame on your machine) | `play.py` |
| 9 | Report + slides | report outline in section 6 |

## 4b. Extension modules (pick based on time)

Phases 1-7 are the core. The extra topics fit as optional modules; some fit naturally, others are a stretch, so choose a few rather than all.

| Module | Topics covered | What it does | Fit |
|---|---|---|---|
| A. Noisy sensing | HMM, Bayesian network | Add noise to the sensors. An HMM filter estimates where the car is along the track (hidden state = centerline segment). A small Bayesian network estimates crash risk from speed, curvature and offset. | Natural |
| B. Two-car duel | Expectiminimax, alpha-beta pruning, von Neumann minimax theorem | An opponent car plus random slip events (chance nodes). Expectiminimax with alpha-beta pruning picks overtaking/blocking moves; a small zero-sum matrix game (attack left/right vs defend left/right) is solved with the minimax theorem. | Natural, makes it a real "racing game" |
| C. Race strategy | CSP, backtracking, pruning | Choose tyre compound and pit lap for each stint under constraints (compound rules, pit window, fuel) using backtracking with forward checking / arc consistency. | Reasonable |
| D. Safety rules | CNF, propositional logic | Encode safety rules ("obstacle ahead AND fast implies brake") as CNF and check/resolve them with DPLL or resolution as a safety supervisor on top of a driver. | Stretch, smallest |

**Suggested scope:** core phases 1-7, plus module B and one of A or C. Add D only if time remains.

## 5. Suggested timeline (adjust to your deadline)

- **Week 1:** phases 1-2 (simulator, baseline, BFS/DFS planner)
- **Week 2:** phases 3-4 (KNN + GD imitation, model-based)
- **Week 3:** phases 5-6 (MC, Q-learning, approximate Q)
- **Week 4:** phases 7-9 (experiments, game UI, report, slides)

## 6. Report outline

1. Introduction and research question
2. Environment (track, car, sensors, actions, reward)
3. Methods: one subsection per driver, with the course concept it demonstrates
4. Experimental setup (tracks, seeds, metrics)
5. Results: comparison table, learning curves, generalization
6. Discussion: why tabular methods struggle with continuous sensors, imitation vs RL, failure cases
7. Limitations and future work
8. Conclusion

## 7. Risks and how we handle them

- **State space explosion for tabular methods:** discretize sensors coarsely (e.g. 3-4 bins per ray) and report the effect of bin count as an ablation.
- **RL training is slow in Python:** the simulator uses a precomputed grid lookup so one step is cheap; train with random start positions for coverage.
- **Imitation drivers drift off the expert's distribution:** collect extra data from recoveries or use a DAgger-style loop.
- **Results look unimpressive:** that is fine for a course project if the comparison and the analysis are honest and well explained.
