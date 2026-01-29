# Optimus Robot (Tesla)
- Operators can provide verbal instructions due to its natural language processing capability
## Hardware
- Capable of lifting 500kg loads (demonstrated lifting a concert grand piano)
- Housing a 2.3 kWh battery in the torso for optimal weight distribution (The battery's capacity is estimated to last a full day’s work on a single charge)
- Provides 28 degrees of freedom in the body and 11 dof per hand for complex articulation
- Integrates advanced sensors throughout, including custom tactile sensors with metallic tendons in the fingertips, autopilot-grade cameras for visual perception, and comprehensive force and torque sensing across all joints and feet
- Custom actuators: comprises three types of rotary actuators and three types of linear actuators, each optimized for specific movement requirements. The actuators utilize a planetary roller system, essentially a ballscrew leadscrew design, combined with brushless core motor technology for maximum efficiency and longevity. Individual actuators demonstrate remarkable strength, with maximum force capability of 500kg over 2-inch travel
- Has tactile sensors throughout its structure enabling environment interaction
- Has multiple autopilot-grade cameras providing visual perception of the environment
- Force feedback sensing in the robot’s 2-axis feet ensures stable balance and terrain adaptation. Torque sensing throughout all joints enables precise control and safety limiting during operation.
## Software
- runs on Tesla's System-on-Chip
- employs camera-based perception without LiDAR, using end-to-end neural networks for everything from visual processing to motion planning
- runs adapted FSD neural networks optimized for bipedal navigation and manipulation tasks
- runs adapted FSD neural networks optimized for bipedal navigation and manipulation tasks
- Tesla developed a library of natural motion references by mapping human movements, ensuring the robot’s actions appear natural and efficient
- Generation 3: near-human walking speeds of 10-12 km/h, 99.7% facial recognition accuracy, 40% better battery life, and 97.3% navigation accuracy in complex environments
### Learning
- Fleet learning (every unit contributes in the performance of the entire network of units)
- Uses environmental mapping and memory systems, contextual understanding capabilities, and real-time adaptation algorithms that reinforcement learning operates over and learns from
## Where it is used
- Designed to handle repetitive or hazardous tasks, with current applications focused on:
- sorting battery cells 
- moving materials within factories 
- performing basic, supervised, or simulated manufacturing work (primarily within Tesla facilities)

## Raw data for AI Training (or specify what the dataset format is e.g. Lerobot)
- 

## Type of AI
- Early training uses Imitation Learning (via motion capture)
	- Operators wear motion tracking suits and head-mounted cameras (VR headsets)
- but aims to move to "Vision-Based System Training with Synthetic Content" (Simulated Content - synthetic training data)
	- Reinforcement Learning in simulated environments (Hybrid approach)

## Price
- less than the cost of a new car (~$20K–30K) once it reached a full-scale production




# Figure (01, 02, 03) 
- currently in pilot deployments
- Figure 03 (Height: 5'8, Weight: 61Kg, Payload: 20Kg, Runtime: 5hr, Speed: 1.2m/s)
- plans to mass-produce 100,000 humanoids by 2027
- Figure 01 (Arms: 7 dof, Waist: 3 dof, Legs/Ankle/Foot: 6 dof, Head: 0 dof, Hand: 6 dof; four fingers)

## Where it is used
- partners with BMW and was pilot tested in their factories (completed various assembly tasks)

## Raw data for AI Training (or specify what the dataset format is e.g. Lerobot)
- multi-robot and multi-operator dataset of teleoperated behaviors


## Type of AI
- Reinforcement Learning for its locomotion (walking)
- Uses Isaac Sim for training and testing using synthetic data
- Uses its own Vision Language Action (Helix) for language interpretation and visual input and make real-time action decisions
	- This is trained with teleoperation data

## Price
- no official price but speculated to be around $50,000 per unit
- estimated to be about $20,000 once in production stage



# Reachy Mini 2
- 3 dof for neck and wrist, 2 dof in shoulders and elbows
- 18 DoF (Arms: 7 DoF x 2 — made of parallel joints 2 DoF x 2 & 3 DoF x 1); Neck: 3 DoF; omnidirectional base)
- one arm can lift up to 3kg
- Height: 166 cm, Speed: 3km/h, Weight: 50kg. Width: 60cm
- RGB cameras for vision. RGB-D camera for depth perception, Lidar for navigation, and Hall sensors and IMU on each wheel of the mobile base. Two lavalier professional microphones fitted in robot's antennas; custom-built with a high-quality amplifier
## Where it is used

## Raw data for AI Training (or specify what the dataset format is e.g. Lerobot)
- recorded trajectory [data](https://docs.pollen-robotics.com/developing-with-reachy-2/basics/7-record-replay-trajectories/)

## Type of AI
Imitation Learning (Teleoperation)
- Compatible with Meta Quest 2 and 3

## Price
- No official pricing for reachy 2
- For reference, reachy mini lite = $299 (usb connected; external compute), reachy mini = $499 (wireless; on-board compute)
- $78,000



# Inspire Dexterous Hand
$6,900


# Apple Vision
train and control robots [pdf](https://younghyopark.me/data/using_vision_pro_to_control_and_train_robots.pdf) and [repository](https://github.com/Improbable-AI/VisionProTeleop?tab=readme-ov-file#recording--cloud-storage)

Recording
- Video file (H.264/H.265 encoded)
- Tracking data (JSON format with all hand/head poses)
- Metadata (timestamps, calibration info, session details)
- Simulation data (if using MuJoCo/IsaacLab streaming)

# Unitree
## Dataset
- lerobot format [sample](https://huggingface.co/datasets/unitreerobotics/G1_DualRobot_Clean_Table)

## Training
- train using Isaac Sim (digital twin of the robot observes human movements through motion/video data and reinforcement learning. The learned behaviors are then transferred to the physical robot via Sim to Real)
- Learning methods include imitation learning and reinforcement learning with Unitree's UnifoLM (Unified Large Model) framework