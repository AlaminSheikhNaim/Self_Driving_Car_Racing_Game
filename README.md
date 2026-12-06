# Self-Driving Car Racing (CSE440 Artificial Intelligence)

A 2D racing simulator with AI drivers built from course techniques: search (BFS, DFS, UCS, A*), supervised learning (KNN, regression, neural networks), and reinforcement learning (MDPs, value / policy iteration, Monte Carlo, Q-learning). All drivers see the same sensors and choose from the same 6 actions, so they can be compared fairly.

**Research question:** how do search-based, supervised, and reinforcement-learning approaches compare for learning to drive a racing track, and which generalize to unseen tracks?

## Status

| Phase | Description | Status |
|---|---|---|
| 1 | Simulator: tracks, car, distance sensors, reward, rule-based baseline | Next |
| 2 | Search planners (BFS, DFS, UCS, A*) and a waypoint-following expert | Planned |
| 3 | Imitation learning: KNN, linear regression, softmax / MLP (gradient descent), DAgger | Planned |
| 4 | Model-based RL: k-means states, estimated MDP, value and policy iteration | Planned |
| 5 | Model-free RL: Monte Carlo control and Q-learning | Planned |
| 6 | Function approximation: linear Q-learning trained by gradient descent | Planned |
| 7 | Experiments: all drivers on all tracks, generalization, ablations | Planned |
| 8 | Playable game (pygame): human vs AI | Planned |
| 9 | Report and slides | Planned |

## Files

```
PROJECT_PLAN.md
requirements.txt
```

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate    # Git Bash on Windows: source .venv/Scripts/activate
pip install -r requirements.txt
```

Each `run_phaseN.py` is run from the project folder and writes tables (`.md`) and figures (`.png`) to `outputs/`.

## Roadmap

See `PROJECT_PLAN.md` for details and the optional extension modules (HMM / Bayesian network, two-car duel with expectiminimax, CSP race strategy, CNF safety rules).

## Notes

Developed with assistance from Claude (Anthropic) for code generation and experiment design.
