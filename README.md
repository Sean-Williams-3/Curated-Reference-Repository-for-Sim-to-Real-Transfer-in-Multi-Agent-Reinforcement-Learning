# Curated Repository for Sim-to-Real Transfer in MARL

Below is a curated collection of research papers, surveys, and resources offered as supporting materials for a research survey focused on closing the sim-to-real gap: [Simulation-to-Reality (Sim-to-Real) Transfer in Multi-Agent Reinforcement Learning for Embodied Systems](https://github.com/Sean-Williams-3/Curated-Reference-Repository-for-Sim-to-Real-Transfer-in-Multi-Agent-Reinforcement-Learning/blob/main/Sim-to-Real%20Transfer%20in%20Multi-Agent%20Reinforcement%20Learning%20for%20Embodied%20Systems.pdf)

The deployment of Multi-Agent Reinforcement Learning (MARL) systems in the real world is hindered by the sim-to-real gap, where policies trained in simulation experience degraded performance after deployment. From a MARL perspective, this gap arises from three sources. First, `observation mismatch` occurs when the observations agents receive differ from those encountered during training due to discrepancies in the observation function. Second, `dynamics mismatch` occurs because the physical world exhibits transition dynamics that differ from those modeled by the simulator, producing discrepancies in the transition function. Finally, because MARL performance depends on interactions among multiple agents, `coordination mismatch` occurs when coordination patterns learned during training are not preserved after deployment due to differences in communication, sensing, agent availability, or environmental conditions. 

This survey organizes existing sim-to-real transfer methods into a taxonomy based on how each approach addresses the mismatch sources identified in the previous section. Specifically, the literature can be grouped into four broad categories according to the primary mechanism used to reduce the sim-to-real gap. These include: (1) learning policies that are robust to mismatch, (2) adapting the simulated domain to match the real domain, (3) adapting policies to the real domain after deployment, and (4) improving the robustness of multi-agent coordination. Table 1 provides an overview of the taxonomy, representative methodologies, and their relationship to observation, dynamics, and coordination mismatch. Additionally, the following sections provide a curated list of papers organized by this taxonomy and offers a deeper analysis of each category.

<p align="center">
  <img src="https://github.com/Sean-Williams-3/Curated-Reference-Repository-for-Sim-to-Real-Transfer-in-Multi-Agent-Reinforcement-Learning/blob/main/figures/Summary.png" width="700">
</p>

# (1) Learning Policies Robust to Simulated and Real Domain Mismatch

***Domain Randomization***: introduces variability into the simulator’s observation and transition functions, creating policies that are more robust to mismatch between domains. The following papers represent examples of domain randomization:

| Paper | Title | Year | BibTeX Key | Contribution |
|---------|---------|---------|---------|---------|
| Shi et al. | [MARL Sim2Real Transfer: Merging Physical Reality With Digital Virtuality in Metaverse](https://ieeexplore.ieee.org/document/9993797) | 2023 | `shi_marl_2023` | Randomized observation variables within MARL sim-to-real transfer and applied a recurrent neural network using an LSTM layer as part of a MADDPG|
|Candela et al. | [Transferring Multi-Agent Reinforcement Learning Policies for Autonomous Driving using Sim-to-Real](https://ieeexplore.ieee.org/document/9981319) | 2022 | `candela2022transferring` | Combined MAPPO with domain randomization to solve transference in duckietown environment | 
| Zhao et al. | [Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: A Survey](https://ieeexplore.ieee.org/document/9308468) | 2020 | `zhao_sim2real_2020` | A survey of sim-to-real transfer that covers topics of meta-learning, system identification, and domain randomization|
| Tobin et al. | [Domain randomization for transferring deep neural networks from simulation to the real world](https://ieeexplore.ieee.org/document/8202133) | 2017 | `8202133` | Applied domain randomization to a computer vision challenge in robotics | 
| Samak et al. | [A Scalable and Parallelizable Digital Twin Framework for Sustainable Sim2Real Transition of Multi-Agent Reinforcement Learning Systems](https://arxiv.org/html/2403.10996v2) | 2024 | `samak2024scalable` | Utilized the Proximal Policy Optimization (PPO) algorithm with agents sharing information, combined with domain randomization and a digital twin. |
| Peng et al. | [Sim-to-Real Transfer of Robotic Control with Dynamics Randomization](https://ieeexplore.ieee.org/document/8460528) | 2018 | `peng2018sim` | Combined domain randomization to address dynamics mismatch in a single-agent puck-pushing task |

# (2) Adapt Simulated Domain to Match Real Domain

***System Identification***: reduces the sim-to-real gap by building an exact mathematical model of the real domain and incorporating that into the simulation environment. The following papers represent examples of system identification:


| Paper | Title | Year | BibTeX Key | Contribution |
|---------|---------|---------|---------|---------|
| Zhao et al. | [Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: A Survey](https://ieeexplore.ieee.org/document/9308468) | 2020 | `zhao_sim2real_2020` | A survey of sim-to-real transfer that covers topics of meta-learning, system identification, and domain randomization|
| Werner et al. | [Dynamic Multi-Team Racing: Competitive Driving on 1/10-th Scale Vehicles via Learning in Simulation](https://proceedings.mlr.press/v229/werner23a.html) | 2023 | `werner2023dynamic` | Applied System Identification and CTDE via a decoupled SARSA to a MARL team racing problem set |

***Domain Adaptation***: Domain adaptation improves sim-to-real transfer by using real-world data to reduce the discrepancy between simulation and reality through learned feature, image, or representation mappings. The following papers represent examples of domain adaptation:


| Paper | Title | Year | BibTeX Key | Contribution |
|---------|---------|---------|---------|---------|
| Rao et al. | [RL-CycleGAN: Reinforcement Learning Aware Simulation-to-Real](https://www.semanticscholar.org/paper/RL-CycleGAN%3A-Reinforcement-Learning-Aware-Rao-Harris/cfb6f6f7a2563aa017c33452a936a2b96b9f7872) | 2020 | `Rao2020RLCycleGANRL` | Used a representative example of domain adaptation in Cycle-Consistent Generative Adversarial Networks (CycleGANs) to translate simulated images into realistic images and vice versa while evaluating the ability to retain decision-relevant information. |
|Bousmalis et al. |	[Using Simulation and Domain Adaptation to Improve Efficiency of Deep Robotic Grasping](https://ieeexplore.ieee.org/document/8460875)	| 2018	| `bousmalis2018domain`	| Introduced pixel-level domain adaptation using adversarial image translation to align simulated and real observations for robotic grasping.
| Carr et al. | [Domain Adaptation for Reinforcement Learning on the Atari](https://dl.acm.org/doi/10.5555/3306127.3331943) | 2018 | `Carr2018DomainAF` | Applied Domain Adaptation to a domain transfer problem set via a GAN. Although they used transference between two atari games, it was not directly sim-to-real domain transfer, but showed another example of how domain adaptation can improve domain learning.

***Grounding Methods***: seek to reduce simulator bias by directly aligning simulated system behavior with real-world observations. Unlike domain adaptation approaches, which primarily focus on translating observations or learned representations between domains, grounding methods operate on the interaction between domain dynamics, using limited real-world data to improve or ground an imperfect simulator in reality. The following papers represent examples of grounding methods:

| Paper | Title | Year | BibTeX Key | Contribution |
|---------|---------|---------|---------|---------|
| Turnau et al. | [Joint-Local Grounded Action Transformation for Sim-to-Real Transfer in Multi-Agent Traffic Control](https://rlj.cs.umass.edu/2025/papers/RLJ_RLC_2025_256.pdf) | 2025 | `turnau2025jlgat` | Introduces a grounding action transformation to address dynamic mismatch in traffic control solutions.|
| Chebotar et al. | [Closing the Sim-to-Real Loop: Adapting Simulation Randomization with Real World Experience](https://dl.acm.org/doi/10.1109/ICRA.2019.8793789) | 2019 | `chebotar2019closing` | Introduced an iterative approach that updated the distribution associated with simulator parameters based on discrepancies between the simulation and the real world. Although the author does not directly identify this approach as a grounding method, SimOpt is closely related.| 
| Hanna et al. | [Grounded Action Transformation for Sim-to-Real Reinforcement Learning](https://dl.acm.org/doi/abs/10.1007/s10994-021-05982-z) | 2021 | `hanna2021gat` | Introduced Grounded Action Transformation (GAT), which learns action mappings that align simulated and real-world transition dynamics, improving sim-to-real transfer without requiring a fully accurate simulator. |

***Digital Twins***: Digital twin approaches extend simulator adaptation by maintaining a continuously synchronized virtual representation of a physical system. The following papers represent examples of digital twin:
 

| Paper | Title | Year | BibTeX Key | Contribution |
|---------|---------|---------|---------|---------|
| Samak et al. |  [A Scalable and Parallelizable Digital Twin Framework for Sustainable Sim2Real Transition of Multi-Agent Reinforcement Learning Systems](https://arxiv.org/html/2403.10996v2)  | 2024 | `Samak2024scalable` |Utilized the Proximal Policy Optimization (PPO) algorithm with agents sharing information, combined with domain randomization, and a digital twin.
| Samak et al. | [Mixed-Reality Digital Twins: Leveraging the Physical and Virtual Worlds for Hybrid Sim2Real Transition of Multi-Agent Reinforcement Learning Policies](https://ieeexplore.ieee.org/document/11091473)| 2026 | `samak2026mixed` |Expanded prior research to increase emphasis and analysis of the digital twin construct.

# (3) Adapt Policy to Real Domain

***Meta-Reinforcement Learning***: Meta-Reinforcement Learning (Meta-RL) seeks to learn policies that can rapidly adapt to previously unseen environments using only a small amount of experience. Rather than optimizing performance in a single environment, Meta-RL optimizes the learning process itself by learning to learn, enabling agents to adapt efficiently when confronted with new conditions. The following papers represent examples of meta-RL:


| Paper | Title | Year | BibTeX Key | Contribution |
|---------|---------|---------|---------|---------|
| Shi et al. | [MARL Sim2Real Transfer: Merging Physical Reality With Digital Virtuality in Metaverse](https://ieeexplore.ieee.org/document/9993797) | 2023 | `shi_marl_2023` | Randomized observation variables within MARL sim-to-real transfer and applied a recurrent neural network using an LSTM layer as part of a MADDPG|
| Zhao et al. | [Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: A Survey](https://ieeexplore.ieee.org/document/9308468) | 2020 | `zhao_sim2real_2020` | A survey of sim-to-real transfer that covers topics of meta-learning, system identification, and domain randomization|


***Continual Learning***: Continual learning addresses the sim-to-real gap by enabling deployed agents to adapt their policies using real-world experience throughout the algorithm's lifetime, effectively extending the training horizon. The following papers represent examples of continual learning:


| Paper | Title | Year | BibTeX Key | Contribution |
|---------|---------|---------|---------|---------|
|Khetarpal et al. | [Towards Continual Reinforcement Learning: A Review and Perspectives](https://www.jair.org/index.php/jair/article/view/13673/26878) | 2022 | `khetarpal2022jair-continual` | Provides a survey of existing research surrounding continual learning and Meta-RL|
|Schwarz et al.|[Progress & Compress: A Scalable Framework for Continual Learning](https://proceedings.mlr.press/v80/schwarz18a/schwarz18a.pdf)|2018|`schwarz2018progress`|proposed the use of a two-component process whereby a knowledge base was retained, capable of solving previously encountered problems. That is then connected to an active column employed to efficiently learn the current task. After the active column learns the task, it is distilled into the knowledge base while protecting previous skills. |

# (4) Robust Coordination

***Centralized Training with Decentralized Execution (CTDE)***: allowing agents access to centralized information during training while restricting execution to local observations at deployment. The following papers represent examples of CTDE:

| Paper | Title | Year | BibTeX Key | Contribution |
|---------|---------|---------|---------|---------|
|Candela et al. | [Transferring Multi-Agent Reinforcement Learning Policies for Autonomous Driving using Sim-to-Real](https://ieeexplore.ieee.org/document/9981319) | 2022 | `candela2022transferring` | Combined MAPPO with domain randomization to solve transference in duckietown environment |
| Shi et al. | [MARL Sim2Real Transfer: Merging Physical Reality With Digital Virtuality in Metaverse](https://ieeexplore.ieee.org/document/9993797)e | 2023 | `shi_marl_2023` | Randomized observation variables within MARL sim-to-real transfer and applied a recurrent neural network using an LSTM layer as part of a MADDPG|
| Werner et al. | [Dynamic Multi-Team Racing: Competitive Driving on 1/10-th Scale Vehicles via Learning in Simulation](https://proceedings.mlr.press/v229/werner23a.html) | 2023 | `werner2023dynamic` | Applied System Identification and CTDE via a decoupled SARSA to a MARL team racing problem set
| Rashid et al. | [QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning](https://proceedings.mlr.press/v80/rashid18a/rashid18a.pdf) | 2018 | `rashid2018qmix` | Foundational paper that presented QMIX as a an approach to CTDE |
| Lowe et al. | [Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments](https://arxiv.org/abs/1706.02275) | 2017 | `lowe2017maddpg` | Introduces MADDPG as an algorithm to address the non-stationary challenge and provide CTDE | 

***Graph Neural Networks***: Graph Neural Networks (GNNs) provide an alternative approach to coordination by explicitly modeling relationships between agents. Rather than treating agents as independent entities, GNNs represent a multi-agent system as a graph in which agents are nodes and interactions between agents are represented as edges. The following papers represent examples of GNN:

| Paper | Title | Year | BibTeX Key | Contribution |
|---------|---------|---------|---------|---------|
| Wu et al. | [A Comprehensive Survey on Graph Neural Networks](https://ieeexplore.ieee.org/document/9046288) | 2021 | `wu2021comprehensive` | Comprehensive survey of graph neural network architectures and message passing techniques. |
| Jiang et al. | [Graph Convolutional Reinforcement Learning](https://arxiv.org/abs/1810.09202) | 2020 | `jiang2020dgn` | Applies graph convolution to multi-agent coordination. |
| Ding et al. | [Deep Implicit Coordination Graphs](https://www.semanticscholar.org/paper/Deep-Implicit-Coordination-Graphs-for-Multi-agent-Li-Gupta/9cc24deaca99010e7661cab7e32e3d30247a2a80) | 2020 | `ding2020dicg` | Learns latent coordination structures among agents. |
