# Reinforcement Learning

This repo contains a set of RL algorithms implemented from first principles. These notebooks help to understand the inner workings of modern RL libraries such as Stable Baselines. Detailed analysis and comparisons are provided along with the code.

For a better experience with notebooks, it is recommended to view the repository at https://nbviewer.org/github/nveshaan/reinforcement_learning/tree/main/

## Tabular RL

### Bandits

- [ ] Multi-armed Bandits (ε-greedy, UCB, Thompson sampling, contextual bandits)

### Dynamic Programming

- [ ] Value Iteration
- [ ] Policy Iteration

### Model-free Learning

- [x] Monte Carlo
- [x] SARSA (Expected SARSA, n-step TD, TD(λ))
- [x] Q-Learning

### Model-based Learning

- [ ] Dyna-Q: learning and planning from a learned model

## Deep RL

### On-Policy Optimization

#### Policy Gradients

- [ ] Vanilla Policy Gradient (REINFORCE)
- [ ] A2C with GAE: advantage actor-critic and generalized advantage estimation

#### Trust-region Methods

- [ ] Natural Policy Gradient
- [ ] TRPO: Trust Region Policy Optimization
- [ ] PPO: Proximal Policy Optimization

### Off-Policy Optimization

#### Value Function

- [ ] DQN: Deep Q-Learning (Double, Dueling, Prioritized Replay, Rainbow, distributional RL)

#### Actor-Critic

- [ ] DDPG: Deep Deterministic Policy Gradient (TD3)
- [ ] SAC: Soft Actor-Critic

### World Modeling

#### Learned Dynamics

- [ ] MBPO: Model-Based Policy Optimization
- [ ] Dreamer: learning behaviors in a latent world model

#### Search and Planning

- [ ] AlphaZero: Monte Carlo Tree Search with a learned policy and value network
- [ ] MuZero: planning with a learned model

### Learning from Data

#### Offline RL

- [ ] CQL: Conservative Q-Learning
- [ ] IQL: Implicit Q-Learning
- [ ] Decision Transformer: RL as return-conditioned sequence modeling

#### Imitation Learning

- [ ] Behavior Cloning and DAgger
- [ ] GAIL: Generative Adversarial Imitation Learning (inverse RL)

### Open Challenges

#### Exploration and Sparse Rewards

- [ ] RND: Random Network Distillation (intrinsic motivation)
- [ ] HER: Hindsight Experience Replay (goal-conditioned RL)

#### Multi-agent RL

- [ ] QMIX
- [ ] MAPPO
- [ ] MADDPG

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
