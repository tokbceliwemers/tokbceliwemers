#### Featured project: [Poddavki](https://github.com/tokbceliwemers/poddavki)

C++20 engine and self-play RL framework for Russian giveaway draughts, with pre-trained models and a playable GUI:

[![Poddavki GUI](https://raw.githubusercontent.com/tokbceliwemers/poddavki/main/docs/gui-screenshot.png)](https://github.com/tokbceliwemers/poddavki)

- Fast native engine (~22M nodes/s perft) + OpenMP vectorized environment driven from Python via ctypes
- SE-ResNet policy/value network trained by continuous self-play (**684M+ environment steps** for the crowned champion)
- Hall-of-Fame evaluation: candidates must beat the reigning champion, the oldest ancestor checkpoint, and a C++ minimax bot to be crowned
- Full regression suite (C++ rules/perft, VecEnv, Python API, CUDA training pipeline) and a Pygame GUI — [`python play_gui.py`](https://github.com/tokbceliwemers/poddavki) plays against the trained model out of the box

#### Also here

- [**erdos-787-progress**](https://github.com/tokbceliwemers/erdos-787-progress) - partial results and Pure Lean 4 formalizations on Erdős Problem 787 (exact thresholds, witnesses, lattice-ball bounds)
  [![Asymptotic Landscape](https://github.com/tokbceliwemers/erdos-787-progress/blob/main/figures/asymptotic_landscape_audit.png)](https://github.com/tokbceliwemers/erdos-787-progress)
- [**dota2-ppo-research**](https://github.com/tokbceliwemers/dota2-ppo-research) - local Dota 2 PPO research: replay bootstrap, calibrated headless pretraining, exact local-lobby lane evaluation
- [**gta-v-mod-manager**](https://github.com/tokbceliwemers/gta-v-mod-manager) - mod manager that helps you download mods from [**gta5-mods.com**](https://www.gta5-mods.com/) and install it for Enhanced and Legacy versions of the game
- [![overview](https://github.com/tokbceliwemers/gta-v-mod-manager/blob/main/Overview.png)](https://github.com/tokbceliwemers/gta-v-mod-manager/blob/main/Overview.png)

  I just have ideas
