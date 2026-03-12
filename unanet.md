Feb 2
- learn docker on udemy: Pod-to-pod communication with IP address & env variables; Using DNS for pod-to-pod communication; Which approach is the best; Challenge solution; Adding a containerized frontend; Deploying the frontend with kubernetes; Using a reverse froxy for the frontend; Summary (Kubernetes networking); Module intro (Kubernetes deployment); Deployment options & steps; AWS EKS vs AWS ECS; Preparing the starting project; Diving into AWS; Creating & configuring the kubernetes cluster with EKS; Adding worker nodes; Applying our kubernetes config

Feb 3
- fixed the group node for the created cluster in AWS EKS
- fixed the connection of mongodb with the nodejs running inside AWS
- learn docker on udemy: Applying our kubernetes config; Getting started with volumes; Adding EFS as a volume; Creating a persistent volumes for EFS; Using the EFS volume; Challenge; Challenge solution
- completed the docker course in udemy

Feb 4
- setup runpod 
- tried deploying a pod 
- tried transferring files (csv, mp4, etc.) and folders into runpod using runpodctl 
- tried running turtlesim inside runpod

Feb 5
- continued exploring runpod 
- tried running a small LLM model inside runpod 
- tried transferring files and directory into runpod to local as well as local to runpod using SCP and rsync 
- tried setting up and running Ollama inside runpod

Feb 6
- setup and explored Azure Blob Storage 
- setup the connection between Runpod and Azure Blob Storage 
- tried generating images using ComfyUI inside Runpod and directly transferring the output to Azure Blob Storage 
- explored Trossen's documentation for its ROS2 setup

Feb 9
- learn ros2 on udemy: Intro(Actions); Why & when to use ROS2 actions; How do ROS2 actions work; Create an action definition; Write a minimal python action server; Write a minimal python action client; Accept/reject a goal; Goal state machine explained; Set a goal as succeeded or aborted; Send goal feedback; Cancel a goal; Introspect actions with ros2 action; Multiple goals in parallel; Refuse new goal if current goal is active; Preempt current goal if new goal received; Queue goals

Feb 10
- learn ros2 on udemy: Queue goals 
- learn ros2_control 
- continued exploring Trossen's source code

Feb 11
- completed the ros2_control crash course 
- continued exploring Trossen's documentation for its ROS2 setup 
- successfully moved the mock trossen arm using its controller.py and dual_arm_demo.py 
- built a docker image for turtle project and deploy it in runpod

Feb 12
- explored Trossen's documention for its teleoperation setup and methods (Lerobot and Isaac) 
- explored Trossen's documentation for its openpi and mujuco integration 
- learn recording and replaying rosbag 
- learn uv 
- review dataset format that will be used in the project

Feb 13
- review dataset format that will be used in the project (lerobot) 
- review trossen's ros2_control and moveit script 
- learn ros2 on udemy: Intro(TrasnForm); Visualize arobot TFs in RViz 2; Relationship b/w TFs, TF tree; What problem are we trying to solve with TF; What is URDF; Create and visualize a link; Add some color; Combine 2 links with a joint; Another example of writing urdf; Different types of joints in a URDF; Add a wheel to the robot; Complete the URDF for the robot; Intro(Boradcast Tfs with robot state publisher); How the robot state publisher and urdf works together; Run the robot state publisher with URDF in terminal; Create a robot description package to install the URDF

Feb 16
- learn ros2 on udemy: Write a launch file to start the robot state publisher; Python launch file; Add rviz config in the launch file; Make the URDF compatible with xacro; Create variables with xacro properties; Xacro properties; Create functions with xacro macros; Include a xacro file in another xacro file; Xacro command to generate the urdf; Real meshes
- continued exploring ros2_control
- continued exploring MoveIt
- review rosbag

Feb 17
- continued exploring ros2_control
- continued relearning rosbag
- explored RLDS format
- explored RLDS example and RLDS tutorial
- tried converting sample lerobot dataset to RLDS format
- learned how to download data from azure blob to local

Feb 18
- research about the dataset formats that will be used in cube solution (rosbag, lerobot, RLDS)
- research on how to convert rosbag to lerobot
- research about jetson orin

Feb 19
- continued researching about the dataset formats (lerobot, RLDS)
- explored Any4Lerobot
- create a sample rosbag recorder script (simple and synthetic data recorder)
- explored the repository that converts rosbag to lerobot format
- explored and tried the repository that converts rosbag to rlds
- watched jetson orin setup tutorial video

Feb 20
- continued exploring the robot dataset converter repository (forge)
- researched on how to upload, download, and sync in Azure Blob Storage
- install and setup isaacsim and isaaclab inside runpod (cloud gpu)

Feb 23
- setup trossen_arm_mujuco
- explored and configured the ros2_control in trossen's ros script
- explored trossen's documentation for mujoco
- tried setting up isaac sim and lab inside runpod
- setup lerobot inside runpod
- setup hugging face cli and tried uploading the converted rlds data to hugging face

Feb 24
- setup isaac sim and lab on pc
- continued exploring trossen mujoco (modifying task, changing policy behavior)

Feb 25
- recorded a sample episode of sim_stack_cube in mujoco
- searched for other tools/repositories to convert CAD model to MJCF/URDF
- converted a sample ur5e 3D model in fusion to mujuco supported files (stl and xml) using ACDC4Robot
- continued setting up isaac sim and isaac lab in pc

Feb 26
- continued setting up isaac sim and isaac lab in pc
- continued exploring mujoco
- loaded a sample stl from our downdraft 3d models to mujoco
- generated urdf and mjcf from the f3d and stp file using abcd4robot

Feb 27
- modified the stp file of downdraft using fusion 360
- continued generating urdf from the f3d and stp file using abcd4robot

Mar 2
- continued modifying the downdraft 3d design in fusion360
- revised the generated urdf and mjcf of the downdraft 3d design
- added the trossen arm into the pedestal inside mujoco

Mar 3
- continued modifying the downdraft 3d design in fusion360 (added the 2 lamps)
- revised the generated urdf and mjcf of the downdraft 3d design
- added the camera point of view for recording of episodes (cam_high and cam_D405)
- created a custom task (picking up the red box)
- created scene_joint and scene_mocap for downdraft
- created ee_sim_env, scripted_policy, and sim_env scripts for downdraft

Mar 4
- revised the quaternion and position of the cam_high and cam_d405
- created a new xml file for the followers
- revised the ee_sim_env and scripted_policy scripts for the downdraft

Mar 5
- revised the ee_sim_env_downdraft,py, sim_env_downdraft.py, scripted_policy_downdraft.py, and scene_mocap_downdraft
- set the left arm to stay at home position during the whole episode
- set the right arm to detect the red box

Mar 6
- revised the scene_joint_downdraft.xml and scene_mocap_downdraft.xml
- created a seperated xml for the followers without mocap 
- updated the scripted policy of the downdraft successfully made the right arm to pick up the sample letter-size box in mujoco
- adjusted the sample box size so the gripper can properly pick it up
- started revising record_sim_episodes.py because when the sim_env of dowdraft is used, the right gripper failed to pick up the box

Mar 9
- revised the record_sim_episodes.py and sim_env_downdraft.py to successfully pick up the box
- added another camera view (isometric)
- replaced the vibration chute in the 3d design of downdraft for urdf using fusion360
- added trajectories that command the arm that after picking up the box it will go to the front side of the cutter/spreader

Mar 10
- updated the vibration chute in the 3d design of the downdraft for mujoco using fusion360
- updated the downdraft.xml (added the updated vibration chute)
- revised the scripted_policy_downdraft.py, ee_sim_env_downdraft.py, and sim_env_downdraft.py
- learn python course: type conversion, strings, formatted strings, string methods, arithmetic operations, operator precedence, if statements, logical operators, comparison operators, weigh converter program, while loops

Mar 11
- updated the generate_trajectory function scripted_policy_downdraft.py so that after picking up the box it will go to the mail cutter/spreader
- updated the scripted_policy_downdraft.py, ee_sim_env_downdraft.py, and sim_env_downdraft.py
- learn python course: building a guessing game

Mar 12
- updated the generate_trajectory function scripted_policy_downdraft.py so that after picking up the box it will slide in front of the mail cutter from it's right side to its left side
- updated the scripted_policy_downdraft.py, ee_sim_env_downdraft.py, and sim_env_downdraft.py
- learn python cours: building a guessing game, building a car game