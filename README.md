# Reinforcement Learning

This repo contains a set of RL algorithms implemented from first principles. These notebooks help to understand the inner workings of modern RL libraries such as Stable Baselines. Detailed analysis and comparisons are provided along with the code.

For a better experience with notebooks, it is recommended to view the repository at https://nbviewer.org/github/nveshaan/reinforcement_learning/tree/main/

## Tabular RL

- [ ] Multi-armed Bandits
- [ ] Value Iteration
- [ ] Policy Iteration
- [x] Monte Carlo
- [x] SARSA
- [x] Q-Learning

## Deep RL

### Model-free

*Value Function*

- [ ] DQN: Deep Q-Learning
- [ ] CQL: Conservative Q-Learning
- [ ] IQL: Implicit Q-Learning

*Actor-Critic*

- [ ] DDPG: Deep Deterministic Policy Gradient
- [ ] SAC: Soft Actor-Critic
- [ ] TRPO: Trust Region Policy Optimization
- [ ] PPO: Proximal Policy Optimization

*Policy Gradients*

- [ ] Vanilla Policy Gradient
- [ ] Natural Policy Gradient

### Model-based

- [ ] MBPO: Model-Based Policy Optimization
- [ ] Dreamer: learning behaviors in a latent world model
- [ ] MuZero: planning with a learned model

## Post-training RL

RL and preference optimization for fine-tuning pretrained generative models. Each method is implemented once; the same code applies to scientific domains by swapping the reward oracle (proteins and molecules via property or docking scores, crystals via ML surrogates for DFT, mathematics via proof or answer checkers, robotics via task reward).

### Language Models

- [ ] RLHF with PPO: Reinforcement Learning from Human Feedback
- [ ] GRPO: Group Relative Policy Optimization (also covers RLVR when the reward is a verifier)
- [ ] DPO: Direct Preference Optimization
- [ ] Expert Iteration: sample, verify, and fine-tune on successes

### Diffusion and Flow Models

- [ ] DDPO: Denoising Diffusion Policy Optimization
- [ ] DGPO: Direct Group Preference Optimization
