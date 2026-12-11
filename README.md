### Hi, I'm skaya

I build fast reinforcement-learning environments and self-play training systems — native engines, vectorized rollouts, evaluation gauntlets, and the tooling that makes experiments trustworthy. Interested in RL engineering, post-training infrastructure, and evals at scale.

#### Featured project: [Poddavki](https://github.com/tokbceliwemers/poddavki)

C++20 engine and self-play RL framework for Russian giveaway draughts, with pre-trained models and a playable GUI:

[![Poddavki GUI](https://raw.githubusercontent.com/tokbceliwemers/poddavki/main/docs/gui-screenshot.png)](https://github.com/tokbceliwemers/poddavki)

- Fast native engine (~22M nodes/s perft) + OpenMP vectorized environment driven from Python via ctypes
- SE-ResNet policy/value network trained by continuous self-play (**684M+ environment steps** for the crowned champion)
- Hall-of-Fame evaluation: candidates must beat the reigning champion, the oldest ancestor checkpoint, and a C++ minimax bot to be crowned
- Full regression suite (C++ rules/perft, VecEnv, Python API, CUDA training pipeline) and a Pygame GUI — [`python play_gui.py`](https://github.com/tokbceliwemers/poddavki) plays against the trained model out of the box

#### Also here

- [**erdos-787-progress**](https://github.com/tokbceliwemers/erdos-787-progress) — partial results and Pure Lean 4 formalizations on Erdős Problem 787 (exact thresholds, witnesses, lattice-ball bounds)
- [**dota2-ppo-research**](https://github.com/tokbceliwemers/dota2-ppo-research) — local Dota 2 PPO research: replay bootstrap, calibrated headless pretraining, exact local-lobby lane evaluation
- [**pequalnp-proofs**](https://github.com/tokbceliwemers/pequalnp-proofs) — Lean 4 proofs from the public AI attempt at P vs NP

#### Toolbox

C++20 · Python · PyTorch · vectorized environments · MCTS / alpha-beta search · PPO & self-play training · evaluation harnesses & statistical gauntlets · Lean 4
