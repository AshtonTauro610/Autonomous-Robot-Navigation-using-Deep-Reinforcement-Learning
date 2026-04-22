# Autonomous-Robot-Navigation-using-Deep-Reinforcement-Learning
Developed an autonomous robot navigation system using deep reinforcement learning in the Unity Engine, enabling an agent to learn driving behaviour in a 3D racetrack environment without predefined rules or paths.

Built an end-to-end RL pipeline integrating Unity ML-Agents, C#, and Python, where the agent learns through interaction using ray-based perception (simulated LiDAR) and continuous control (steering & throttle). Implemented and compared advanced reinforcement learning algorithms including Proximal Policy Optimization (PPO) and Soft Actor-Critic (SAC) for training intelligent navigation policies.

Key contributions:

Designed a physics-based simulation environment with multiple racetrack layouts and obstacles
Implemented perception using raycasting sensors and environment-aware state representation
Engineered reward functions for progress tracking, alignment, and collision penalties
Trained RL agents using PPO (primary) and SAC (baseline), achieving stable navigation and efficient convergence
Built scalable training using parallel environments and evaluated performance across different track scenarios

Key results:

PPO demonstrated faster convergence and more stable navigation compared to SAC
Agent successfully learned obstacle avoidance, lane following, and smooth trajectory control
Achieved robust performance across varied environments without hardcoded logic

Tools & Technologies: Unity ML-Agents, C#, Python, PyTorch/TensorFlow, PPO, SAC, Reinforcement Learning, Simulation, AI
