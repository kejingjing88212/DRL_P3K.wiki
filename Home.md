#Welcome to the DRL_P3K wiki!
# **实验目的**：使用深度强化学习控制移动机器人在复杂环境中避障、收集物品到指定点。所用到的算法包括DQN、Deuling-DDQN、A3C、DDPG、NAF.
# **训练**：机器人从Kinect获取State，通过reward训练出合适的Action。
# **遇到的问题**：
## 在Atari或Mujoco环境下训练网络时，可以读取一帧State然后暂停模拟器，训练一次网络后再启动模拟器执行Action。而在ROS/Gazebo或者真实环境下不可能暂停，控制器和传感器时刻都在变化，所以对实时性要求非常高，也就是说当你读取一帧State，训练一次网络后还未执行Action，此时的State已经发生了变化，这就不满足强化学习的马尔可夫性了。
## 在Atari或Mujoco里可以对环境变化的模拟进行加速。而ROS/Gazebo或者真实环境下不可能做到，这就造成了收集样本的速度非常慢，想训练好一个网络势必会比在Atari或Mujoco花费更多的时间。
## 解决方法：多移动机器人异步训练。即多个移动机器人（collector threads）负责收集样本，一个training thread负责训练网络。可以参考：相同思想的论文 *Deep Reinforcement Learning for Robotic Manipulation with Asynchronous Off-Policy Updates *

***这里是部分代码***


