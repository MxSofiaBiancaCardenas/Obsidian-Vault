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
- 