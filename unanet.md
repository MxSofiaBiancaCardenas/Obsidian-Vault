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
- updated the generate_trajectory function in scripted_policy_downdraft.py so that after picking up the box it will slide in front of the mail cutter from it's right side to its left side
- updated the scripted_policy_downdraft.py, ee_sim_env_downdraft.py, and sim_env_downdraft.py
- learn python course: building a guessing game, building a car game

Mar 13
- updated the generate_trajectory function in scripted_policy_downdraft.py so that after the box went from the cutter's right side to left side, the gripper will then placed it on the mail spreader(top of the mail housing)
- updated the scripted_policy_downdraft.py, ee_sim_env_downdraft.py, and sim_env_downdraft.py
- learn python course: building a car game, for loops, nested loops, lists, 2d lists, list methods, tuples

Mar 16
- updated the scripted_policy_downdraft.py, ee_sim_env_downdraft.py, and sim_env_downdraft.py
- updated the generate_trajectory function in scripted_policy_downdraft.py so that after the box was placed on top of the mail spreader, the left gripper will now detect it and pick it up
- debug scripted_policy to determine the box pos when it is on top of the mail spreader
- learn moveit on udemy: setup and installation

Mar 17
- helped in reorganizing the components in the downdraft
- updated the downdraft.xml, follower.xml, follower_mocap.downdraft, scene_joint_downdraft.xml, scene_mocap_downdraft.xml
- integrated the suction cup assembly to the right follower

Mar 18
- added the lights and camera in the latest downdraft 3d model using fusion360
- integrated the suction cup in right follower arm (in xml)
- changed the orientation of the gripper of right follower arm
- changed the home position of the follower arms

Mar 19
- helped in researching about how artly ai did their robot training and collection of data
- revised the scene_joint_downdraft.xml, scene_mocap_downdraft.xml, follower.xml, follower_mocap.xml, downdraft.xml so that the changed home position of the follower arms will show
- revised the ee_sim_env.py, sim_env.py, constants.py, and scripted_policy.py

Mar 20 (half day)
- learn moveit on udemy: setup and installation; Create a description package; Create and setup the URDF; Recap of the process to add links together; Activity 1

Mar 23
- learn moveit on udemy: Activity 1; Improve the URDF with xacro; Create a launch file to display the robot; Activity 2; Run the moveit setup assistant; Files overview; Start the moveit demo launch file; Create a URDF for a gripper
- changed the mail spreader with the updated design
- updated the downdraft.xml (integrated the new mail spreader design)

Mar 24
- learn moveit on udemy: Connect the gripper to the arm; Activity 3; Create & set up the bringup package; Start everything from the terminal; Activity 4; Make the arm move with moveit C++ api; Joint & pose goal(c++); Cartesian path

Mar 25
- learn moveit on udemy: Cartesian path; Integrate c++ API inside an OOP node(setup); Integrate c++ API inside an OOP node(methods); Add a topic subscriber;  Activity 5; Make the arm move using moveit python api

Mar 26
- learn moveit on udemy: Make the arm move using moveit python api; Integrate the python api inside an OOP node; Add topic subscribers; Connect moveit to hardware; ros2_control recap
- learn ros2_control on udemy: Intro; Why ros2_control, Hardware we will use; hardware used; installation & setup; How ros2_control works; Starting code; Add a ros2_control tag in URDF; Add a controller config

Mar 27 
- learn ros2_control on udemy: Add a controller config (joint state broadcaster & diff drive controller); Start everything from the terminal; Launch file for ros2_control; ros2_control command line, debugging, & recap
- learn c++ on udemy: Why learn c++; Modern c++ & c++ standard; How does all this work

Mar 31 (half-day)
- completed the onboarding checklist
- learn c++ on udemy: Installation & setup; Installing codelite; Configuring codelite; Creating a default codelite project template; Using the command line interface; Using web-based c++ compiler; using the included source code course resources; Curriculum overview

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

April 11
- explored trossen's lerobot integration (training)
- continued setting up the lerobot training inside runpod
- explored if val/loss is supported by lerobot
- helped in reorganizing the hardware setup of the one pair of leader and follower
- recorded sample dataset (20 episodes)
- started training the recorded dataset inside runpod