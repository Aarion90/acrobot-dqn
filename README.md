<p align="center"><img src="images/header.svg" alt="Deep Q-Network (Double DQN) for Acrobot-v1" width="100%"></p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![Gymnasium](https://img.shields.io/badge/Gymnasium-0081A5?style=for-the-badge&logo=openaigym&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge) [![nbviewer](https://img.shields.io/badge/view-notebook-E66581?style=for-the-badge&logo=jupyter&logoColor=white)](https://nbviewer.org/github/Aarion90/acrobot-dqn/blob/main/notebooks/acrobot_dqn.ipynb)

</p>

<h3 align="center">Deep Q-Network (Double DQN) for Acrobot-v1</h3>

A reinforcement-learning agent, written from scratch in PyTorch, that learns to swing up a two-link robot arm using only reward feedback.

<table align="center"><tr>
<td align="center" width="25%"><h2>🏆<br>100%</h2><sub>success on 50 unseen episodes</sub></td>
<td align="center" width="25%"><h2>⚡<br>~81</h2><sub>steps to the goal</sub></td>
<td align="center" width="25%"><h2>🎲<br>−500</h2><sub>random policy score</sub></td>
<td align="center" width="25%"><h2>⏱️<br>1.3 min</h2><sub>training on a laptop CPU</sub></td>
</tr></table>

<p align="center"><img src="images/acrobot_dqn.gif" alt="Trained agent" width="460"></p>
**Environment:** [Gymnasium Acrobot-v1](https://gymnasium.farama.org/environments/classic_control/acrobot/): 6-dimensional state, 3 actions, −1 reward per step, at most 500 steps per episode.

**Topics:** Markov decision processes · Q-learning · DQN with experience replay · target network with soft (Polyak) updates · Double DQN target · ε-greedy exploration · Huber loss & gradient clipping · model selection on a separate validation set · evaluation on unseen seeds.

## 📊 Results

| Policy | Mean reward on 50 unseen episodes | Success rate (goal before 500 steps) |
|---|---|---|
| Random | -500 | 0% |
| Double DQN (this repo) | **-80.6 ± 17.6** | **100%** |

The agent reaches the goal in about 81 steps on average. Training took 1.3 minutes on a laptop CPU (400 episodes, 44,330 environment steps).

<p align="center"><img src="images/learning_curve.png" alt="Learning curve" width="85%"></p>
## 🧠 What I learned
- **The ε-greedy training curve can be misleading.** In a first version, training scores looked solved (about −100), but the purely greedy policy always chose the same action and never reached the goal. In this version the greedy policy collapsed to −500 at 5 of 39 validation checkpoints. Evaluating the greedy policy on separate validation seeds and keeping the best weights fixed the problem.
- The replay buffer, a slowly updated target network (τ = 0.005) and the Double DQN target keep learning stable.
- Time-limit truncation is not a real terminal state, so it is not used to cut off bootstrapping.

## ⚙️ Hyperparameters
γ = 0.99 · Adam lr = 0.0005 · batch 64 · replay buffer 50,000 · ε from 1.0 to 0.02 over 20,000 steps · network 6 → 128 → 128 → 3 (ReLU).

## 🗂️ Repository structure
```
notebooks/acrobot_dqn.ipynb   full implementation and analysis (executed, with outputs)
images/                       learning curve and GIF of the trained agent
results/acrobot_dqn.pt        trained weights (best validation checkpoint)
results/metrics.json          metrics and configuration
```

## ▶️ Run it

```bash
git clone https://github.com/Aarion90/acrobot-dqn.git
cd acrobot-dqn
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/acrobot_dqn.ipynb
```

<p align="center"><img src="images/footer.svg" width="100%"></p>

<p align="center"><sub>Built while attending the <b>AI Engineering Bootcamp at Big Blue Data Academy</b> — an independent practice project on a public dataset.<br>
Made by <b>Angelos Stavrakoglou</b> · <a href="https://www.linkedin.com/in/angelos-stavrakoglou-768286411">LinkedIn</a> · <a href="https://github.com/Aarion90">more projects</a> · MIT License</sub></p>
