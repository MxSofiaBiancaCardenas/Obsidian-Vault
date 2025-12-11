
# NEED MONG ARALIN
- MuJoCo XML [docs](https://mujoco.readthedocs.io/en/stable/XMLreference.html)
	- MJCF - MuJoCo Configuration Format 


## Virtual Reality
- will make use of Digital Twin ????

## Imitation Learning
- learn by mimicking human demonstration
- Behavioral Cloning
	- Simplest and most basic method of imitation learning.
	- It takes the transitions of trajectories taken by some expert and use them as training samples to train a new policy
- DAgger Algorithm
	- An extension of Behavioral Cloning
	- The learner generates the trajectories but the expert corrects the actions
- Generative Adversarial Imitation Learning (GAIL)
	- The learner is trained using a traditional reinforcement learning algorithm such as PPO and is rewarded for trajectories that make the discriminator think that it was an expert trajectory.
- Adversarial Inverse Reinforcement Learning
	- trains a policy against a discriminator that aims to distinguish the expert demonstrations from the learned policy
	- Recovers a reward function that is more generalizable to changes in environment dynamics



### From Sir Kenneth
**1. Reinforcement Learning (RL)**  
**Description:** The robot learns by interacting with its environment and receiving rewards or penalties based on its actions. RL is widely used for tasks like grasping, path planning, and dynamic manipulation.  
**Citation:** [https://journals.sagepub.com/doi/10.1177/0278364920987859](https://journals.sagepub.com/doi/10.1177/0278364920987859 "https://journals.sagepub.com/doi/10.1177/0278364920987859")

**2. Imitation Learning (IL)**  
**Description:** The robot learns from demonstrations provided by humans or other robots. IL is efficient for tasks requiring high precision and adaptability, such as surgical robotics or industrial automation.  
**Citation:** [https://www.nvidia.com/en-us/glossary/imitation-learning/](https://www.nvidia.com/en-us/glossary/imitation-learning/ "https://www.nvidia.com/en-us/glossary/imitation-learning/")

**3. NVIDIA-Based Solutions**  
**Description:** NVIDIA offers platforms like Isaac Sim and Isaac Lab, which provide GPU-accelerated, high-fidelity simulations for training robot arms. These tools support both RL and IL, enabling scalable and physically accurate robotic training.  
**Citation:** [https://developer.nvidia.com/blog/fast-track-robot-learning-in-simulation-using-nvidia-isaac-lab/](https://developer.nvidia.com/blog/fast-track-robot-learning-in-simulation-using-nvidia-isaac-lab/ "https://developer.nvidia.com/blog/fast-track-robot-learning-in-simulation-using-nvidia-isaac-lab/")

**4. Apple Vision Pro**  
**Description:** Apple Vision Pro is used for teleoperation and data collection in robot training. It captures human movements and actions in a simulated environment, which can then be used to train robots via imitation learning.  
**Citation:** [https://developer.nvidia.com/blog/building-a-synthetic-motion-generation-pipeline-for-humanoid-robo…](https://developer.nvidia.com/blog/building-a-synthetic-motion-generation-pipeline-for-humanoid-robot-learning/ "https://developer.nvidia.com/blog/building-a-synthetic-motion-generation-pipeline-for-humanoid-robot-learning/")

**5. Supervised Learning (SL)**  
**Description:** The robot is trained using labeled data, where the input-output mapping is clear. This method is useful for specific tasks like object recognition or trajectory planning.

**6. Transfer Learning**  
**Description:** A general term for using pre-trained models (e.g., large neural networks) and fine-tuning them for specific robotic tasks. This accelerates learning and improves efficiency.  
**Citation:** [https://pmc.ncbi.nlm.nih.gov/articles/PMC7916895/](https://pmc.ncbi.nlm.nih.gov/articles/PMC7916895/ "https://pmc.ncbi.nlm.nih.gov/articles/pmc7916895/")

**7. Human-in-the-loop Training**  
**Description:** Integrates human corrections and demonstrations into the training process. This method improves task success rates and adaptability in real-world scenarios.  
**Citation:** [https://www.science.org/doi/10.1126/scirobotics.ads5033](https://www.science.org/doi/10.1126/scirobotics.ads5033 "https://www.science.org/doi/10.1126/scirobotics.ads5033")

**8. Heterogeneous Pre-Training (HPT)**  
**Description:** Combines **heterogeneous data** from multiple sources (e.g., simulations, real robots) into a single system. This aligns data from varied domains to improve generalization and performance.

**Citation:** [https://news.mit.edu/2024/training-general-purpose-robots-faster-better-1028](https://news.mit.edu/2024/training-general-purpose-robots-faster-better-1028 "https://news.mit.edu/2024/training-general-purpose-robots-faster-better-1028")











# Conduct a research about the following topics:
- Reinforcement Learning (RL) Platforms and means 
- Imitation Learning (IL) Platforms and means (e.g. Follower-Leader setup, Apple Vision Pro)
- A comparison of simulations softwares (e.g. Isaac Sim vs Mujoco)
- A comparison between RL and IL
- Dataset format in RL and IL
    - I plan to gather raw data and save it to cloud
    - Search on our cloud storage options (e.g. Azure Blob Storage)
- Search what Cloud GPU we can use that has 96GB VRAM (e.g. HuggingFace, Google)




# My notes:

# Simulation Platforms (that Trossen supports)
## NVIDIA Products/Services (Isaac Sim & Lab)
- Isaac Sim 
	- robotics simulator
	- provides API for C++ and Python
	- handles the assets (where your design your assets), physics simulation, and rendering. Also serves as a physics simulation environment and generates physics states and the visual output of the environment
	- compared to other simulators (MuJoCo, Bullet, NVIDIA's Flex) which are only used to simulate the dynamics of rigid and deformable bodies with basic rendering capabilities for visualization of the simulation, Isaac Sim (and other simulators: AirSim, DoorGym, ManiSkill, ThreeDWorld) includes APIs, allowing the reading and writing to physics and rendering engines. Additionally, it also support ROS and hardware-in-the-loop simulation
	
- Isaac Lab 
	- not a simulator but a framework for building robot learning applications on top of Isaac Sim (that uses Python files to handle the state of the simulation)
	- supports IL and RL
		- Reinforcement Learning:
			- Isaac Lab Eureka
				- a repository where you can prompt an LLM to generate(?) and tune reward functions automatically
				- supports OpenAI and Azure OpenAI APIs
			- adheres to Gymnasium API
			- provides built-in support for various RL python libraries (SKRL, RSL-RL, RL-Games, Stable-Baseline3, and Ray)
				- RL-Games can also be used in Mujuco?
		- Imitation Learning:
			- Isaac Lab supports  IL through integration with RoboMimic (framework for robot learning by demonstration-IL)
			- demonstration data can be collected through human teleoperation or synthetically generated using Isaac Lab Mimic
			- supports teleoperation IL and augmented imitation learning

- so for robot learning using NVIDIA's Isaac, Isaac Sim and Isaac Lab are required to be used hand on hand as stated in this robot learning [pipeline]([Data Flow Between Isaac Sim and Isaac Lab — Getting Started With Isaac Lab](https://docs.nvidia.com/learning/physical-ai/getting-started-with-isaac-lab/latest/an-introduction-to-robot-learning-and-isaac-lab/02-nvidia-robotics-simulators-and-environments/04-isaac-lab-and-isaac-sim.html)) provided by NVIDIA ????
- Both Isaac Sim and Lab are not compatible with non-NVIDIA graphic cards
	- Isaac Sim (and Lab) specifications requirements: https://docs.isaacsim.omniverse.nvidia.com/5.1.0/installation/requirements.html
	- Isaac Sim container is only supported on Linux
	- GPUs without RT Cores (A100, H100) are not supported
- [tutorials series](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/robot_setup_tutorials/index.html#isaac-sim-robot-setup-tutorials) for setting up isaac sim and lab 

- Newton Physics Engine
	- 


## MuJoCo (Google)
- C/C++ library with a C API but it also provides Python bindings allowing developers to work in Python environments
- compatible with Windows, Linux, and macOS, which requires a processor with AVX instructions (modern CPUs)
- for single environment
- Documentation: https://mujoco.readthedocs.io/en/latest/overview.html
- Github: https://github.com/google-deepmind/mujoco
- Sample robot arm teleoperation using MuJoCo: https://www.youtube.com/shorts/6BnkSep1KtM
- **MuJoCo XLA** (commonly knowns as MJX)
	- for parallel environments
	- basically a rewritten MuJoCo for JAX framework, allowing it to run large batches of simulations on GPUs, TPUs, and other XLA supported devices
	- it can run on all platforms supported by JAX (NVIDIA and AMD GPUs, Apple Silicon, and Google TPUs)
	- tutorial notebook that uses MJX for RL training: https://colab.research.google.com/github/google-deepmind/mujoco/blob/main/mjx/tutorial.ipynb
- **MuJoCo Warp** (MJWarp)
	- a MuJoCo written in Warp for execution on NVIDIA GPUs (a GPU-optimized version of MuJoCo)
	- still in beta phase (does not support all versions of MuJoCo, Warp, CUDA, Nvidia drivers, etc.)
- **MuJoCo Playground**
	- a framework for robot learning 
- **Benchmarks**:
	- **LocoMuJoCo**
		- MJ has **LocoMuJoCo** which is a Python-based imitation learning benchmark designed for IL
		- supports MuJoCo Classic (single environment) and MuJoCo XLA (parallel environments)
		- incorporates real noisy motion capture data, ground truth expert data, and ground truth sub-optimal data, enabling evaluation across various difficulty levels (https://www.marktechpost.com/2023/11/14/meet-locomujoco-a-novel-machine-learning-benchmark-designed-to-facilitate-rigorous-evaluation-and-comparison-of-imitation-learning-algorithms/)
		- compatible with Gymnasium and Mushroom-RL libraries
		- in 2023, this benchmark hasn't yet able to provide effective metrics to measure the quality or the performance of the cloned/imitated behavior/task (https://www.marktechpost.com/2023/11/14/meet-locomujoco-a-novel-machine-learning-benchmark-designed-to-facilitate-rigorous-evaluation-and-comparison-of-imitation-learning-algorithms/)
		- LocoMuJoCo can also be used for plain reinforcement learning (based on this documentation: [Reinforcement Learning — LocoMuJoCo v0.1.0 documentation](https://loco-mujoco.readthedocs.io/en/v0.2.0/source/tutorials/reinforcement_learning.html))
			- currently only supports Markovian reward functions (i.e., functions only depending on the current state transition)
	- **Robosuite**
		- a simulation framework aiming to facilitate research of RL and IL for robotics
		- Documentation: https://robosuite.ai/docs/overview.html
		- Github: https://github.com/ARISE-Initiative/robosuite


## Gazebo
- 3D robot simulation program
- provides physics simulation, rendering, and sensor modelling
- System Requirements:
	- A dedicated [GPU](https://en.wikipedia.org/wiki/Graphics_processing_unit),
	    - Nvidia cards tend to work well in Ubuntu
	- A CPU that is at least an Intel I5, or equivalent,
	- At least 500MB of free disk space
	- Ubuntu Trusty or later installed
- Documentation: https://gazebosim.org/docs/latest/getstarted/
- Github: https://github.com/gazebosim
- A github repository that conducted a basic Reinforcement Learning with ROS and Gazebo: https://github.com/gazebosim
	- uses OpenAI Gym for the learning process
	- ROS - for the connection between the Gym and simulator (Gazebo)
	- Gazebo - runs the virtual robot and environment


**Simulation Platforms Comparison**

| Isaac Sim & Lab                                                                                                                                                                                                                                                       | MuJoCo                                                                                                                                                                                                                                                                                                                                                                                                                                              | Gazebo                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| - used exclusively on NVIDIA products<br>- not that [stable](https://www.reddit.com/r/reinforcementlearning/comments/1n574bk/difficulty_choosing_between_isaacsim_and_mujoco/)<br>- requires high-end GPU<br>- has better physics than gazebo<br>- realistic graphics | - has documentation on [Trossen](https://docs.trossenrobotics.com/trossen_arm/main/tutorials/trossen_arm_mujoco.html) and [github]([TrossenRobotics/trossen_arm_mujoco: MuJoCo resources for the Trossen Arms](https://github.com/TrossenRobotics/trossen_arm_mujoco))<br>- easier to use and lightweight<br>- supports non-NVIDIA's GPUs and can run on CPUs but requires processors with AVX instructions (this is for MuJoCo-single environment) | - has documentation on [Trossen](https://docs.trossenrobotics.com/interbotix_xslocobots_docs/ros1_packages/gazebo_simulation_configuration.html) (for their X-Series Interbotix LoCoBot)<br>- lightweight<br>- less advanced as compared to Isaac Sim and MuJoCo<br>- Runs on every platform<br>- limited graphical realism<br>- limited sensors<br>- bad reputation [reddit](https://www.reddit.com/r/ROS/comments/1jqn8wb/rant_gazebo_new_is_a_terrible_piece_of_software/) |


|           | Pros                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Cons                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Isaac Sim | - well-documented<br>- provides better physics simulation<br>- has realistic graphics compared to the other simulation software programs<br>- provides better graphical/realistic rendering<br>- future integration with Trossen<br>- supports imitation learning and augmented imitation learning<br>- compared to basic simulators (MuJoCo, Bullet, & Flex), it allows reading and writing of simulation data through its APIs; also support ROS and hardware-in-the-loop simulation<br>- excels in terms of usability and provides a unified framework for scenario creation, simulation, and RL | - requires high-end GPUs (used exclusively on NVIDIA products)<br>- not that stable if used on GPUs lower than its minimum system requirements<br>- currently does not have documentation on Trossen<br>- more complex to setup compared to other lightweight simulators<br>- slower rendering period compared MuJoCo & PyBullet [source](https://forums.developer.nvidia.com/t/isaac-sim-very-slow-compared-to-mujoco-or-pybullet-both-physics-and-rendering/237453/5)<br>- still undergoing development |
| MuJoCo    | - well-documented<br>- currently integration with Trossen (has documentation on [Trossen](https://docs.trossenrobotics.com/trossen_arm/main/tutorials/trossen_arm_mujoco.html) and [github]([TrossenRobotics/trossen_arm_mujoco: MuJoCo resources for the Trossen Arms](https://github.com/TrossenRobotics/trossen_arm_mujoco)))<br>- can run on CPUs as long as it has AVX instructions<br>- widely used by researchers and companies (has a lot of resources)                                                                                                                                     | - has basic graphics (as it focuses on simulating robot physics)<br>- unable to handle big rigid-body scenes; performance degrades for complex scenes [source](https://www.808robots.com/projects/teleoperation)<br>- no direct gym environment integration(provides physics engine only)                                                                                                                                                                                                                 |
| Gazebo    | - lightweight<br>- currently integration with Trossen; has documentation on [Trossen](https://docs.trossenrobotics.com/interbotix_xslocobots_docs/ros1_packages/gazebo_simulation_configuration.html) (for their X-Series Interbotix LoCoBot)<br>- runs on every platform<br>- most suitable for sim to real applications                                                                                                                                                                                                                                                                           | - limited graphical realism<br>- less advanced as compared to Isaac Sim and MuJoCo<br>- bad community reputation<br>- no direct gym wrapper (but offers APIs which can be used with OpenAI Gym)                                                                                                                                                                                                                                                                                                           |




Further Community Notes:

"As a piece of advice, what people did back then was to train in IsaacGym and then test the policy in Gazebo. I experienced Gazebo as pretty trashy. The idea though was that if the policy survives Gazebo, the odds are better it will work in the real-world. Was actually the case. Everything that failed in Gazebo was so overfitted to IsaacSim that it wasn't worth the time to try it on the real robot." - https://www.reddit.com/r/reinforcementlearning/comments/1n574bk/difficulty_choosing_between_isaacsim_and_mujoco/
(Isaac Gym, now Isaac Sim/Lab)



# Learning Techniques and Workflows
## Reinforcement Learning

Population-Based Training - specific application of RL



## Imitation Learning



| Imitation Learning                   | Reinforcement Learning     |
| ------------------------------------ | -------------------------- |
| - learn directly from demonstrations | - trail and error approach |





# Dataset Format
## For Lerobot Imitation Learning
|Field|Meaning|
|---|---|
|**action**|Desired robot movement (training label)|
|**observation.state**|Actual robot joint positions|
|**observation.images.up**|Top camera video metadata|
|**observation.images.side**|Side camera metadata|
|**timestamp**|Time of the frame|
|**frame_index**|Index into the MP4 video|
|**episode_index**|Which demonstration this row belongs to|
|**index**|Global dataset row ID|
|**task_index**|Which task this episode is for|
|**data_path**|Parquet file path|
|**video_path**|MP4 file path used for images|


# Cloud GPU Options


# Plan

1. AI
    1. Initial: IL
        1. Trossen (follower-leader setup)
        2. Familiarize documentation
        3. Explore [Oculus](https://droid-dataset.github.io/droid/docs/example-workflows) meta quest 2
            1. DROID Dataset was collected using this method
    2. Future: RL
2. Simulation Software
    1. Mujoco
        1. Explore setup
        2. What is Jax
    2. Future: Isaac Sim
3. Dataset Format
    1. Lerobot
    2. [Rosbag](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html) Record
        1. Records data that are published on topics and services in your ROS 2 system
    3. Droid - TFRecord
    4. HDF5 - Trossen
4. Cloud Storage
    1. Azure Blob Storage
5. Cloud GPU
    1. Runpod API
    2. Lambda API



## Trossen Mujoco 
### Dataset Structure (HDF5)
- data.hdf5 and video is per episode

Structure
- Images per cameras
- Joint positions (qpos)
- Joint velocities (qvel)
- Action - the instruction/command sent to the robot

### Function
get_reward() is for evaluating and filtering out the datasets in which it only keeps the episodes where the reward is 4 = successful transfer


JAX 
- a library for array computation, like numpy
- provides a NumPy-inspired interface for convenience

Mujoco XLA (MJX)
- MJX uses JAX framework to run multiple simulations simultaneous on GPU
- not suitable for single scene simulation (10x slower than mujoco)

Mujoco Mocap [Tutorial](https://github.com/mochan-b/mujoco_mocap_tutorial)
- GLFW Keyboard Key tokens [GLFW](https://www.glfw.org/docs/3.3/group__keys.html)

Impedance - how a robot "pushes back" when something pushes it

Trossen Robotics built a simulation of their robotic arm using MuJoCo physics engine, and they're using DeepMind's **dm_control** software framework as the layer that wraps and controls MuJoCo. Think of it like this: MuJoCo is the engine, and dm_control is the steering wheel and dashboard.

For training the trossen ai arm using mujoco for recording simulation data as HDF5
- collect simulation data in Mujoco then save it as hdf5 data
- train ACT policy with hdf5 data - [aloha stationary training](https://docs.trossenrobotics.com/aloha_docs/2.0/training.html#train-and-evaluate) 
- deploy it to the real hardware
