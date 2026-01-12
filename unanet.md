Dec. 1
- generated a set of question and answers regarding the AHA reports using llm
- researched alternative ways or types of training of robot arms
- researched about different types of imitation learning

Dec. 2
- researched about different simulation platforms for robot learning (Isaac Sim and Lab, MuJoCo, Gazebo)
- researched about Imitation and Reinforcement Learning

Dec. 3
- continued researching about MuJoCo
- researched about Gazebo
- researched about Cloud GPU options (target: 96GB VRAM)

Dec. 4
- explored and tried various samples and tutorials of MuJoCo
- researched about the dataset format and structure for Imitation and Reinforcement Learning
- continued researching about Cloud GPU options (target: 96GB VRAM)

Dec. 5
- summarized what we have researched about Reinforcement and Imitation Learning, Simulation Software programs, dataset format in RL and IL, Cloud GPUs)
- created a comparison for simulation software programs
- continued exploring MuJoCo simulator (mujoco_basic, robot_arms, robot_arm_motioncapture)

Dec. 9
- continued exploring MuJoCo simulator (mujoco_basic, robot_arms, trossen's document on mujoco and its dataset structure)
- tried creating a motion capture script for trossen arms using mujoco

Dec. 10
- continued exploring MuJoCo simulator (trossen's document on mujoco, how to do motion capture on mujoco, mujoco mjx)
- revised the motion capture script for trossen arms using mujoco
- researched about JAX framework

Dec. 11
- continued exploring MuJoCo simulator (trossen's documentation on mujoco)
- recorded episodes of sample trossen scene in mujoco using a GPU
- tried the aloha training based on trossen's documentation

Dec . 12
- done training the recorded episodes HDF5 data (followed the Aloha and ACT documentation)
- done evaluating the saved training data from the Aloha documentation
- researched about how the evaluation from ACT works

Dec. 15
- researched how the training works for Trossen AI
- researched about the HDF5 files and ckpt files saved when recording and training of Trossen AI

Dec. 16
- recorded simulation episodes of Trossen arm again using Mujoco but this time without GPU
- explored trossen's documentation on lerobot
- learn docker on udemy: What is docker?; Why docker & containers?; Virtual Machines vs Docker Containers; Docker Setup - Overview, Windows; Overview of Docker Tools; Installing & Configuring an IDE; Getting our hands dirty;
- completed the tutorial for running a sample container in docker

Dec. 17
- completed all the tutorials from docker desktop
- learn docker on udemy: Course outline; Getting the most out of this course; Module intro; Images & containers; Using & running external (pre-built) images; A NodeJS App; Build image with a Dockerfile; Running a container based on image; Images are read-only; Understanding image layer; First summary
- learn ROS on udemy: What is ROS2; Which ROS 2 distribution to use; Install Ubuntu 24.04 on a virtual machine; Installing programming tools need for ROS course; Install ROS 2 Jazzy; Set up environment

Dec. 18
- learn ROS on udemy: Installing programming tools need for ROS course; Install ROS 2 Jazzy; Set up environment; Launch a ROS 2 program; Create a ROS 2 workspace; Create a python package; Create a C++ package; What is a ROS2 node; Write a Python node - minimal code; Write a Python node - with OOP; Write a C++ node - minimal code; Write a C++ node - with OOP, OOP templates for nodes; ROS2 client libraries for different languages

Dec. 19
- Time In: 9:45 am
- learn ROS on udemy: Introspect your nodes with ros2 cli; Rename a node at runtime; Colcon; Rqt and rqt_graph; Discover turtlesim; Activity 1; ROS2 topics; Write a python publisher; Write a python subscriber; Write a C++ publisher

Dec. 22
- learn ROS on udemy: Write a C++ subscriber; Introspect ROS2 topics with command line tools; Remap a topic at runtime; Monitor topics with rqt and rqt_graph; Experiment on topics with turtlesim; Activity 2; Replay topic data with bags
- Explored Lerobot's Documentation
- Researched about different dataset formats that would be possibly used in our project (Lerobot format, Rosbag, HDF5)

Dec. 23
- attended a brief meeting for the finalization of the design for downdraft with trossen robot arms
- learn Docker on udemy: Images & Containers cheat sheet; Managing images & containers; Stopping & restarting containers; Understanding Attached & Detached Containers; Attaching to an already-running container; Entering an interactive mode; Deleting images & containers; Removing stopped containers automatically; Inspecting images; Copying files from & into a container; Naming & tagging containers & images; Assignment 1; Sharing images; Pushing images to dockerhub; Pulling & using shared images; Quiz 2; Module summary
- Researched about Jetson Orin 

Dec. 26
- learn ROS on udemy: What is a ROS2 service; Write a python service server; Write a python service client - no OOP; Write a python service client - with OOP; Write a C++ service server; Write a C++ service client - no OOP; Write a C++ service client - with OOP; Introspect services with the ros2 command line; Remap a service at runtime; Experiment on services with turtlesim; Activity 3
- Explored Runpod and Azure Blob

Dec. 29
- learn Docker on Udemy: Understanding data categories/different kinds of data; Analyzing a real app; Building & understanding the demo app; Understanding the problem; Introducing volumes; A first, unsuccessful try; Named volumes to the rescue; Getting started with bind mounts; Bind mounts - shortcuts; Combining & merging different volumes; Using nodemon in a container; Volumes & bind mounts; Quiz 3; A look at read-only volumes; Managing docker volumes; Using "COPY" vs bind mounts; Using "dockerignore" files; Adding more to the .dockerignore file; Working with environment variables & ".env" files; Environment variables & security; Using build arguments; Module summary
- Continued exploring Mujoco

Jan 2
- set up the wsl for docker(to create bind mounts successfully)
- learn Docker on udemy: Module intro, Container to WWW communication; Container to local host machine communication; Container to container communication; Analyzing the demo app; Creating a container & communicating to the web; Making container to host communication work; Container to container communication
- learn ROS on udemy: What are ROS2 interfaces?; Create & build custom msg
- created a report on the tasks done during the five days of work-from-home setup

Jan 5
- learn ROS on udemy: Use your custom msg in a python node; Use your custom mgs in a C++ node; Create & build your first custom srv; Introspect interfaces with the ros2 command line; Activity 4

Jan 6
- continued the Activity 4 in ROS2 course in udemy
- learn docker in udemy: Elegant container to container communication; How docker resolves IP addresses; Docker network drivers; Module summary (Networking); Module intro(multi-container apps); Target app & setup; Dockering the mongodb service; Dockerizing the node app; Moving the React SPA into a container; Adding docker networks for efficient cross-container communication; Adding data persistence to mongodb with volumes; Volumes, bind mounts & polishing for the nodejs container; Live source code updates for the react container(with bind mounts); Module summary(multi-container apps); Module intro(docker-compose); Docker-compose: what & why; Diving into the compose file configuration; Docker compose up & down; Working with multiple containers; Adding another container; Building images & understanding container; Module summary(docker compose); Module intro (Utility Containers)
- Fixed MongoDB authentication error

Jan 7
- learn ros in udemy: What is a ROS2 parameters; Using parameters in python nodes; Experiment on parameters with turtlesim; YAML parameter file; Activity 5; Parameter callbacks; What is a ROS2 launch file; Create & install a launch file; Python launch files (python vs xml); Remapping in a launch file; Load parameters in a launch file; Add namespace to your nodes; Activity 6
- learn docker in udemy: Why use utility containers; Different ways of running commands in containers; Building a first utility container; Utilizing entrypoint; Using docker compose

Jan 8
- learn docker in udemy: Module summary (utility containers); Module inro (Laravel & PHP setup); Target setup; Adding a ngix; Adding a PHP container; Adding mysql container; Adding a composer utility container; Creating a laravel app via the composer utility; Launching only some docker compose service; Adding more utility containers; Docker compose w & w/o dockerfiles; Bind mounts & COPY
- learn ros in udemy: Turtlesim project
- attended a meeting with the Mailroom Team and Board of Advisers regarding the status of the ARMOR Kit

Jan 9
- learn docker in udemy: Module intro (Deploying Docker Containers); From development to production
- setup ROS2 in another laptop as my laptop was being setup by the IT for dual booting of Linux and Windows
