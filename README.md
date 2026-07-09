# HalfCheetah RL Benchmark

This folder contains the code, configurations, and results for benchmarking four Reinforcement Learning algorithms — **SAC, TD3, DDPG, and PPO** — on the **HalfCheetah-v4** environment using Gymnasium and Stable-Baselines3.

---

## Project Structure

```
.
├── setup.ipynb               # Environment & path setup
├── hparam_tuning.ipynb       # Bayesian Optimization (Hyperopt)
├── train_and_log.ipynb       # Main training loop
├── eval_plot.ipynb           # Plotting & analysis
└── render_env.ipynb          # Agent visualization
├── configs/                  # Best hyperparameters (YAML)
│   ├── sac_best.yaml         # Best: ~12.7k return
│   ├── ddpg_best.yaml        # Runner-up: ~10.1k return
│   ├── td3_best.yaml
│   └── ppo_best.yaml
├── logs/                     # TensorBoard logs & monitor CSVs
├── models/                   # Saved model checkpoints
├── plots/                    # Generated figures & summary tables
├── requirements.txt          # Dependencies
└── README.md
```

---

## Installation

Install dependencies:

```bash
pip install -r requirements.txt
```

**Recommended:** Use a Python **3.10+** virtual environment.

**Note:** This project requires:

* `gymnasium[mujoco]`
* `stable-baselines3`
* `hyperopt`

---

##  Usage Guide

### 1. (Optional) Hyperparameter Search

Run:

```
hparam_tuning.ipynb
```

* Uses **TPE-based Bayesian Optimization** via Hyperopt
* Saves best hyperparameters into `configs/`
* Can take a lot of hours

---

### 2. Train Agents

Run:

```
train_and_log.ipynb
```

This notebook:

* Loads configs from `configs/`
* Trains **TD3, SAC DDPG, PPO** for **1M timesteps**
* Runs **3 seeds per algorithm** for statistical reliability
* Saves:

  * Models → `models/`
  * Logs → `logs/`

---

### 3. Evaluate & Visualize

* **Generate plots & summary tables:**

```
eval_plot.ipynb
```

Outputs:

* `plots/learning_curves.png`

* `plots/results_summary.csv`

* **Render trained agents:**

```
render_env.ipynb
```

---

##  Results

Average performance after **1M timesteps** (For 3 seeds):

| Algorithm | Mean Return | Std Dev |
| --------- | ----------- | ------- |
| **SAC**   | 12,770      | ±725    |
| **DDPG**  | 10,171      | ±660    |
| **TD3**   | 5,241       | ±1,541  |
| **PPO**   | 2,525       | ±1,472  |

Full results: `plots/results_summary.csv`

---
