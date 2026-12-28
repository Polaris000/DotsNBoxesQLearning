# Dots & Boxes Q-Learning

Empirical study of tabular Q-Learning agents playing two-player **Dots and Boxes** across **500,000 simulated games** per pairing on a 9-dot (`3 × 3`) grid. Evaluates how learning rate (`α`), discount factor (`γ`), exploration rate (`ε`), and opponent strength govern convergence and win share.

Full analysis and win-share curves are documented in [`Report.pdf`](Report.pdf).

## Key Findings

- **Exploration (`ε`):** High exploration degrades policy quality sharply; `ε ≈ 0.1` performs best, with rapid falloff toward `ε = 0.5`.
- **Self-play vs. heuristic opponents:** Training against another Q-Learning agent (`Q2`) produces the strongest policy, outperforming agents trained against a `Random` opponent (`Q1`), which in turn outperforms training against a deterministic `Simple` baseline (`Q3`).
- **Learning rate & discount (`α`, `γ`):** Effects depend on the matchup; in Q-Learning self-play, lower learning rates slightly improve final win share.
- **Training history symmetry:** Two Q-Learning agents initialized with different amounts of prior experience converge to similar final performance when trained against each other, indicating low sensitivity to experience ordering.

## Problem Formulation

In Dots and Boxes, players alternate drawing horizontal or vertical edges on an `N × N` dot grid, scoring a point whenever they complete a `1 × 1` box. Each board configuration maps to a state in `StateMatrix`, and each available edge maps to an action.

<p align="center">
  <img src="assets/qlearning.PNG" alt="Q-Learning update rule" width="480" />
</p>

<p align="center">
  <img src="assets/dnb.PNG" alt="Dots and Boxes board" width="320" />
</p>

## Experiment Matrix

Three agent implementations were evaluated across 500,000 games per pairing:

- **`QLAgent`** — Tabular Q-Learning agent with serialized Q-table (`StateMatrix` via Java `Serializable`).
- **`Random`** — Selects uniformly among available edges.
- **`Simple`** — Deterministic baseline selecting the lowest-indexed available edge.

| Experiment | Training Matchup | Resulting Agent |
| :---: | --- | :---: |
| 1 | `QLAgent` vs. `Random` | `Q1` |
| 2 | `QLAgent` vs. `QLAgent` | `Q2` |
| 3 | `QLAgent` vs. `Simple` | `Q3` |
| 4 | `Q1` vs. `QLAgent` | `Q4` |
| 5 | `Q2` vs. `Random` | `Q5` |
| 6 | `Q4` vs. `Q5` | `Q6` |
| 7 | `Q3` vs. `Q1` | `Q7` |
| 8 | `Q1` vs. `Q2` | `Q8` |

## Quickstart

Compile and run from inside [`DotsandBoxes/`](DotsandBoxes/):

```bash
cd DotsandBoxes
javac Bootstrapper.java agent/*.java agent/QL/*.java engine/*.java
java Bootstrapper 3
```

`<grid size>` specifies the number of dots along each side of the square board (e.g., `3` for a 9-dot grid).

### Configuring Agents & Hyperparameters

Edit the agent configuration block in [`DotsandBoxes/Bootstrapper.java`](DotsandBoxes/Bootstrapper.java) to choose agent types (`QLAgent`, `Random`, `Simple`), Q-table checkpoint paths, and hyperparameters (`lr`, `discount`, `epsilon`):

```java
// Agent 1
agentParams.add("Random");
filenames.add("./Q1");
lrs.add(0.6f);
discounts.add(0.5f);
epsilons.add(0.1f);

// Agent 2
agentParams.add("QLAgent");
filenames.add("./Q3");
lrs.add(0.6f);
discounts.add(0.5f);
epsilons.add(0.1f);
```

## Repository Structure

```text
.
├── DotsandBoxes/
│   ├── Bootstrapper.java        # Experiment runner, CLI entrypoint, and agent configuration
│   ├── agent/
│   │   ├── Agent.java           # Base agent interface
│   │   ├── QLAgent.java         # Tabular Q-Learning implementation
│   │   ├── RandomPlayer.java    # Uniform random baseline
│   │   ├── Simple.java          # Deterministic index-ordered baseline
│   │   └── QL/StateMatrix.java  # Serializable Q-table state representation
│   └── engine/
│       ├── Game.java            # Simulation loop and win-share tracking
│       ├── Grid.java            # Board state and move legality
│       └── ScoreTable.java      # Scoring and round statistics
├── assets/                      # Architecture and game figures
└── Report.pdf                   # Full experimental report and win-share plots
```

## Contributors

- Aniruddha Karajgi
- Atmadeep Banerjee

## License

[MIT](LICENSE)
