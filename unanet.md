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

Jan 12
- setup all the software programs needed (vscode, etc.) as my laptop was now returned to me (now with dual booting of linux and windows)
- setup ROS2 again
- learn ros in udemy: Continued the Turtle Project (Created the controller script- with the objective of turtle going to the target position)

Jan 13
- learn ros in udemy: Completed the Turtle Project
- Created a turtle spawner script which includes methods for catching the turtle and removing the catched turtle as well as catching the closest spawned turtle
- Created a yaml and launch file for the turtle project

Jan 14
- installed and setup Docker Desktop
- Installed Edge
- explored trossen-ros documentation
- researched on how to dockerize ros sample project script

Jan 15 absent

Jan 16
-  continued researching and experimenting on how to dockerize the ros turtle project
-  created a dockerfile for the turtle project

Jan 19
- setup git and github
- setup docker engine
- successfully dockerized the turtle project (dockerfile only)
- created a dockerfile for old_ocr (build an image and container)
- created a docker compose file for old_ocr

Jan 20
- continued dockerizing old_ocr
- added a function that checks if database contains data already if not insert the data from csv files
- learn docker on udemy: Deployment process & providers; Getting started with an example; Bind mounts in production; Intro to AWS & EC2

Jan 21
- learn docker on udemy: Connecting to an EC2 instance; Installing docker on VM; Pushing our local image to cloud; Running & publishing the app on EC2; Managing & updating the container/images; Disadvantages of current approach; From manual deployment to managed services; Deploying with AWS ECS; More on AWS; Updating managed containers; Preparing a multi-container app; Configuring nodejs backend container; Deploying a second container & load balancer; Using a load balancer for a stable domain
- setup AWS EC2
- setup a cluster and task in AWS ECS

Jan 22
- learn docker on udemy: Using EFS volumes with ECS; Our current architecture; Important consideration for databases & containers; Moving to MongoDB Atlas
- continued exploring the AWS ECS (learning how to correctly create a cluster, task, service, instance, target group, security group)
- added a volume(EFS) for the created task in AWS ECS
- setup Mongo Atlas

Jan 23
- learn docker on udemy: Using Mongo Atlas in production; Updated & targeted architecture; Understanding a common problem; Creating a build-only container; Intro to multi-stage build; Building a multi-stage image; Deploying a standalone frontend app; Development vs production; Understanding multi-stage building targets; Beyond AWS; Module summary (Deploying docker container); Module intro (Docker & Container Summary); Images & containers; Key commands; Data, volumes, & networking, Docker compose; Local vs remote; Deployment; Module intro (Kubernetes); More problems with manual deployment; Why kubernetes; Architecture & core concepts; Kubernetes will not manage infrastracture; Closer look at the worker nodes; Closer look to master node; Important terms & concepts; Module intro (Kubernetes in action); Kubernetes does not manage infrastracture; Required setup & installation steps; Kubernetes setup; Understanding kubernetes objects; Deployment object
- setup minikube and kubectl

Jan 26
- learn docker on udemy:  Deployment (using imperative approach); Behind the scenes of kubectl; Service object; Exposing a deployment with a service; Restarting containers; Scaling in action; Updating deployments; Deployment rollbacks & history; Imperative vs declarative approach; Creating a deployment config file(declarative approach);  Adding pod & container specs; Working with labels & selectors; Creating a service declaratively: Updating & deleting resources; Multiple vs single config files; More on labels & selectors; Liveness probe; Closer look to config options; Summary(Kubernetes core concepts); Module intro(Managing data & volumes with kubernetes); Starting project; Kubernetes & volumes; Creating a new deployment & service; Getting started with kubernetes volumes; emptyDir type; hostPath type; CSI type; Volumes to persistent volumes
- learn about Moving to Containers with AWS ECS on AWS Skill Builder
- learn blockly

Jan 27
- learned how to operate the robot arm using blockly
- created a simple pick and place loop in blockly
- created a ros2 service and client script for the generated pick and place script from blockly

Jan 28
- completed the ros2 service and client script for the generated pick and place script from blockly
- operated the robot arm using the created ros2 service and client script
- learn docker on udemy: Defining persistent volume; Creating a persistent volume claim; Using a claim in a pod; Volumes vs persistent volumes; Using environment variables
- did a researched for humanoid robots and how ai is used to train them
- did a researched how we can align our AI/software development to the current state of robot art

Jan 29
- did a research on humanoid robots. focusing on the data needed to train their AI model and the types of training/robot learning method they used
- learn docker on udemy: Environment variables & configmaps; Summary (Data & volumes with kubernetes); Intro (Kubernetes networking); Starting project; Creating first deployment; Another look at services 
- completed the Human Trafficking Awareness Training

Jan 30
- learn docker on udemy: Multiple containers in one pod; Pod-internal communication; Creating multiple deployments
- completed the training for Conflict of Interest Awareness
- completed the training for Foreign Corrupt Practices Act Awareness
- completed the training for Controlled Unclassified Information Awareness
- completed the training for Insider Threat Awareness

Feb 2
- learn docker on udemy: Pod-to-pod communication with IP address & env variables; Using DNS for pod-to-pod communication; Which approach is the best; Challenge solution; Adding a containerized frontend; Deploying the frontend with kubernetes; Using a reverse froxy for the frontend; Summary (Kubernetes networking); Module intro (Kubernetes deployment); Deployment options & steps; AWS EKS vs AWS ECS; Preparing the starting project; Diving into AWS; Creating & configuring the kubernetes cluster with EKS; Adding worker nodes; Applying our kubernetes config

Feb 3
- fixed the group node for the created cluster in AWS EKS
- fixed the connection of mongodb with the nodejs running inside AWS
- learn docker on udemy: Applying our kubernetes config; Getting started with volumes; Adding EFS as a volume; Creating a persistent volumes for EFS; Using the EFS volume; Challenge; Challenge solution
- completed the docker course in udemy