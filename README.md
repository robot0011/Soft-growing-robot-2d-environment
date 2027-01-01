# Soft-growing robot: 2D environment

Undergraduate thesis (skripsi) notebooks: reinforcement learning for a 2D eversion robot, a soft robot that grows towards a target while avoiding obstacles.

Each notebook defines the robot as a custom Gymnasium environment (`EversionRobot`), trains a DQN agent with Stable-Baselines3, evaluates it and renders the result.

| Notebook | Strategy |
|---|---|
| [skripsi-strategi-reward-shaping.ipynb](skripsi-strategi-reward-shaping.ipynb) | Reward shaping |
| [skripsi-strategi-sensor-jarak (1).ipynb](skripsi-strategi-sensor-jarak%20%281%29.ipynb) | Distance sensor |

The notebooks were written for Kaggle. Training logs go to Weights & Biases, with the API key read from a Kaggle secret named `wandb_api`.

See also the [3D version](https://github.com/robot0011/Soft-growing-robot-3d-environment).
