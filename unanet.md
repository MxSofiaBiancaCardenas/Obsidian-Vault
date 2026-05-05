**Boot VSCODE**
```
code --force-user-env --force-device-scale-factor=1
```

April 1
- learn moveit on udemy: my_robot_hardware package overview; Use the hardware interface in the URDF; Switch b/w real robot & mock component; What to do next; Bonus lecture
- learn ros2_control on udemy: create a c++ hardware driver (intro); Motor driver; Include the driver in a ROS node; Test the driver

April 2
- reviewed trossen's documentation for its lerobot integration (trossen ai configuration, teleoperation, record episodes, visualize, training and evaluating a policy)
- reviewed trossen's repository for its lerobot integration
- learn c++ on udemy: Section overview; Overview of codelite interface

April 6
- helped in unboxing the trossen robot arms
- helped in setting up the hardware setup of trossen robot arms
- helped in setting up and configuring the software setup of trossen robot arms

April 7
- continued setting up and configuring the software setup of trossen robot arms
- helped in running the trossen demo scripts
- helped in setting up the lerobot plugins(lerobot installation, trossen ai configuration, teleoperation, record episiodes, visualize, replaying and episode)

April 8
- helped in reorganizing the hardware setup of trossen robot arms and downdraft
- backed up my local files to one drive as the laptop assigned to me will be changed to another one with GPU
- explored trossen's lerobot integration (teleoperation)

April 10
- attended a meeting for mailroom discussion and updates
- continued exploring trossen's lerobot integration (teleoperation, record episodes, visualize, replaying an episode)
- pushed the recorded sample dataset to huggingface
- started setting up the lerobot training inside runpod

April 13
- explored trossen's lerobot integration (training)
- continued setting up the lerobot training inside runpod
- explored if val/loss is supported by lerobot
- helped in reorganizing the hardware setup of the one pair of leader and follower
- recorded sample dataset (20 episodes)
- started training the recorded dataset inside runpod

April 14
- did an inference of the trained model from the dataset recorded on April 13 
- helped in reorganizing the hardware setup of one pair of leader and follower arms - recorded new dataset (50 episodes) 
- helped in fixing the ethernet (LAN) connection of the PC, wherein it can still read the robot arms 
- merged the 20-episode dataset and the 30-episode dataset in huggingface 
- trained the robot using the merged dataset 
- executed an inference for the model trained on the merged dataset

April 15
- recorded another 50-episode teleoperation dataset 
- trained an ML model using the recorded dataset 
- performed a model inference using the trained model 
- created an API for the ML model using Flask

April 16
- revised the model_api script for the API of the trained ML model
- added inference/logs on the model API script
- revised the API script such that the model inference operation will also stop whenever there is a CTRL+C on the API terminal

April 17
- revised the flask api scripts for the trained ML model of trossen arms such that it is clean and organized
- setup the new laptop assigned to me
- install ros2
- learn C++ on udemy: Using the command-line interface

April 20
- Continued setting up ROS2 workspace in the newly allocated company laptop
- Created a ROS2 Action package for the trained trossen arm AI model
- Reviewed how to create a ROS2 Action Server
- Troubleshoot the LAN connection of the Trossen Robot Arms

April 21
- Setup the Trossen’s ROS2 Integration
- Created a ROS2 Action Server python script for the Trossen Arm AI integrated with Flask API
- Created a ROS2 Action Client python script for the Trossen Arm AI integrated with Flask API
- Continued troubleshooting the LAN connection of the Trossen Robot Arms

April 22
- Setup the newly allocated laptop
- Install and setup ROS2 Jazzy
- Troubleshoot the Action Server and Client python scripts for the Trossen Arm AI integrated with Flask API
- Modify the model_inference script from flask_inference workspace

April 23
- revise the action server and client python script for Trossen Arm AI integrated with Flask API
- revise the model inference api scripts

April 24
- revise the action server and client python script for Trossen Arm AI integrated with Flask API
- revise the model inference api scripts

April 27
- Continued setting up the docker in the current assigned laptop
- Dockerize the flask_inference workspace
- Test the dockerize flask_inference in the actual hardware setup

April 28
- Troubleshoot the the dockerize flask_inference workspace
- Helped in reorganizing the hardware setup
- Helped in brainstorming for the camera mounting
- Helped in changing the coordinates of the suction cup end effector in move it

April 29
- Helped in revising the coordinates of the right arm in hardware setup and ros simulation
- Started creating the action package for the suction and pressure sensor

April 30
- Continued creating the action package for the suction and pressure sensor
- Understand the arduino code of the motor and pressure sensor for suction
- Helped in brainstorming for the sequence of the whole downdraft process

May 4
- Continued creating the action package for the suction and pressure sensor
- Added another camera on the hardware setup
- Helped in revising the sequence of the downdraft
- Helped in revising the pipeline of the ROS workspace

May 5
- Completed creating action package for the suction and pressure sensor of mail spreader
- Helped in setting up the hardware for recording/training
- Helped in clarifying the pipeline for the sequence and ros node connections
