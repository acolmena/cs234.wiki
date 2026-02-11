# Main Resources
[OpenAI's Blog on CoinRun](https://openai.com/index/quantifying-generalization-in-reinforcement-learning/)
* agents struggle to transfer experience to new environments 
* RL agents tend to overfit (overly adapt to specifics of their environment instead of learning generalizable skills)
> * what have been some strategies recently that have worked to make the agent learn more generalizable skills?
> * why do the agents overfit in this way? 
* Previous work has focused on testing an agent's generalization capability by testing them on different levels of procedurally-generated environments
* CoinRun levels are also procedurally generated
* level terminates when "agent dies, the coin is collected, or after 1000 time steps."

### Their methods
* trained 9 agents
* 8 of them trained on 100 to 16,000 levels (see the same levels thousands to millions of times)
* Agent #9 trained on unrestricted set of levels & never sees the same level twice (trained on about 2 million different levels)

* Architecture: 
> * [common⁠(opens in a new window)](https://www.nature.com/articles/nature14236) 3-layer [convolutional architecture⁠(opens in a new window)](https://en.wikipedia.org/wiki/Convolutional_neural_network). They called this the Nature-CNN
> * [Proximal Policy Optimization⁠(opens in a new window)](https://arxiv.org/abs/1707.06347) ([PPO⁠(opens in a new window)]
* [IMPALA⁠(opens in a new window)](https://arxiv.org/abs/1802.01561)-CNN agents generalized much better with any training set

### Improving Generalization Performance
* 