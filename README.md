# SwiftRL Demos

Playable iOS/macOS demo apps showcasing [SwiftRL](https://github.com/SwiftAutograd/SwiftRL) — on-device reinforcement learning in pure Swift.

Each demo trains an RL agent **live on your device**. No pre-trained models, no server — watch the agent learn from scratch in real-time.

## Status

Demos are in development alongside SwiftRL. The autograd foundation ([SwiftGrad](https://github.com/SwiftAutograd/SwiftGrad)) is complete.

## Planned Demos

### Snake

An RL agent learns to play Snake on a grid. Watch it evolve from random movement to purposeful food-hunting.

| Detail | Value |
|---|---|
| **Algorithm** | DQN (Deep Q-Network) |
| **State** | 11 features (danger direction, food direction, body proximity) |
| **Actions** | 3 (turn left, turn right, go straight) |
| **Network** | 11 → 32 → 3 (~240 parameters) |
| **Training** | ~500 episodes to competent play |
| **Platform** | iOS, macOS |

**What you see:** The snake moving on a grid, a real-time reward graph, episode counter, and a speed slider to watch training fast or slow.

---

### 2048

An RL agent discovers tile-merging strategies through trial and error.

| Detail | Value |
|---|---|
| **Algorithm** | Policy Gradient (REINFORCE) |
| **State** | 8-10 hand-crafted features (max tile, empty cells, monotonicity, smoothness) |
| **Actions** | 4 (up, down, left, right) |
| **Network** | 10 → 32 → 4 (~450 parameters) |
| **Training** | ~1000 games to reach 512+ tile consistently |
| **Platform** | iOS, macOS |

**What you see:** The classic 2048 board with sliding tiles, AI's move highlighted, score progression graph, and best tile achieved tracker.

---

### Connect Four

Two RL agents play against each other, both improving through self-play. Then you play against the trained AI.

| Detail | Value |
|---|---|
| **Algorithm** | TD Learning + Self-Play |
| **State** | 84 inputs (6x7 board, two binary planes) |
| **Actions** | 7 (one per column) |
| **Network** | 84 → 32 → 7 (~730 parameters) |
| **Training** | ~5000 self-play games |
| **Platform** | iOS, macOS |

**What you see:** The Connect Four board with dropping discs, self-play games running rapidly, then a "Play Against AI" mode where you challenge the trained agent.

---

### Blackjack

The simplest demo — an RL agent learns optimal blackjack strategy in seconds.

| Detail | Value |
|---|---|
| **Algorithm** | Monte Carlo Policy Evaluation |
| **State** | 3 inputs (player sum, dealer showing, usable ace) |
| **Actions** | 2 (hit, stand) |
| **Network** | 3 → 16 → 2 (~82 parameters) |
| **Training** | ~10,000 hands in < 30 seconds |
| **Platform** | iOS, macOS |

**What you see:** Cards dealt visually, the agent's decision highlighted, a strategy heatmap that fills in as it learns (converging to the known optimal basic strategy), and win rate tracking.

## App Structure

```
SwiftRLDemos/
├── SwiftRLDemos.xcodeproj
├── Shared/
│   ├── SwiftGrad/         — Autograd engine (SPM dependency)
│   └── SwiftRL/           — RL algorithms (SPM dependency)
├── Snake/
│   ├── SnakeEnvironment.swift
│   ├── SnakeView.swift
│   └── SnakeTrainer.swift
├── Game2048/
│   ├── Game2048Environment.swift
│   ├── Game2048View.swift
│   └── Game2048Trainer.swift
├── ConnectFour/
│   ├── ConnectFourEnvironment.swift
│   ├── ConnectFourView.swift
│   └── ConnectFourTrainer.swift
└── Blackjack/
    ├── BlackjackEnvironment.swift
    ├── BlackjackView.swift
    └── BlackjackTrainer.swift
```

## Requirements

- iOS 17+ / macOS 14+
- Xcode 16+
- Swift 6.0+
- No external dependencies

## How Each Demo Works

Every demo follows the same pattern:

1. **Environment** — Pure Swift implementation of the game rules, conforming to SwiftRL's `Environment` protocol
2. **Trainer** — Configures the RL algorithm, manages the training loop, publishes progress via `@Observable`
3. **View** — SwiftUI view that visualizes the game state, training progress, and lets you interact with the trained agent

The training happens on a background thread. The UI updates in real-time. No pre-computation, no saved weights — everything trains from scratch each time you tap "Train."

## Part of the SwiftAutograd Organization

| Repository | Description | Status |
|---|---|---|
| [SwiftGrad](https://github.com/SwiftAutograd/SwiftGrad) | Autograd engine | Working |
| [SwiftRL](https://github.com/SwiftAutograd/SwiftRL) | Reinforcement learning | In development |
| **[SwiftRLDemos](https://github.com/SwiftAutograd/SwiftRLDemos)** | Demo apps (you are here) | Planned |

## License

MIT — see [LICENSE](LICENSE).
