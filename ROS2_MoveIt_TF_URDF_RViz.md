Don't forget to `source install/setup.bash`
# URDF

To display a urdf model
```
ros2 launch urdf_tutorial display.launch.py model:=/home/sofia/ros2_ws/src/robot_description/urdf/arm.urdf
```

To display using xacro
```
ros2 launch urdf_tutorial display.launch.py model:=/home/sofia/ros2_ws/src/robot_description/urdf/robot.urdf.xacro
```

Notes:
- In moving/adjusting the positions of joint and link, move first the joint before moving the link 
- The position of the origin of the joint is relative to the length of the parent link

To display using launch file
```
~/ros2_ws$ ros2 launch robot_description display.launch.xml
```

Rviz Config file
- can save a config file directly from the rviz gui
- this is used to avoid always configuring when launching a model

Moveit Setup Assistant
```
ros2 launch moveit_setup_assistant setup_assistant.launch.py
```
Notes:
- the generated joint limits are in integer -> need to make it in float

Launch demo
```
ros2 launch robot_moveit_config demo.launch.py
```

Notes on joint:
- For the connection between two (base) link in separate xacro files, their joint is also declared on the main model urdf.xacro file

To print TF tree
```
ros2 run tf2_tools view_frames
```


Bringup Package
- create a bringup package which contains config and launch directories

Robot State Publisher
```
ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$(xacro /home/sofia/ros2_ws/src/robot_description/urdf/robot.urdf.xacro)"
```

Controller Manager
```
ros2 run controller_manager ros2_control_node --ros-args --params-file ~/ros2_ws/src/robot_bringup/config/ros2_controllers.yaml
```

Spawner
```
ros2 run controller_manager spawner joint_state_broadcaster
```

```
ros2 run controller_manager spawner arm_controller
```

```
ros2 run controller_manager spawner gripper_controller
```

To launch in moveit
```
ros2 launch robot_moveit_config move_group.launch.py
```

Launch the rviz gui
```
ros2 run rviz2 rviz2 -d ~/ros2_ws/src/robot_description/rviz/urdf_config.rviz
```

To launch the robot model using a bringup package
```
ros2 launch robot_bringup robot.launch.xml
```

# MoveIt C++ API
- allows us to interact with moveit directly, without using the topics/services/actions

**Create a Commander Package**
- inside source folder
```
ros2 pkg create robot_command_cpp --build-type ament_cmake --dependencies rclcpp
```

**Joint Goal** - when we precise the angle for each of the joint in radian
**Pose Goal** 
- when we precise a pose
- you can set a target coordinates for the tool_link then the moveit will do an inverse kinematics to achieve that pose

Notes:
- in creating a move group interface, you must provide a node

**Commander Template without OOP**
```
#include <rclcpp/rclcpp.hpp>
#include <moveit/move_group_interface/move_group_interface.hpp>

int main(int argc, char **argv)
{
	rclcpp::init(argc, argv);
	auto node = std::make_shared<rclcpp::Node>("test_moveit");
	rclcpp::executors::SingleThreadedExecutor executor;
	executor.add_node(node);
	auto spinner = std::thread([&executor]() { executor.spin(); });

	// Move Group Interfaces
	auto arm = moveit::planning_interface::MoveGroupInterface(node, "arm"); // declare the created planning groups
	arm.setMaxVelocityScalingFactor(1.0);
	arm.setMaxAccelerationScalingFactor(1.0);
	
	auto gripper = moveit::planning_interface::MoveGroupInterface(node, "gripper");
	
	// // Named goal
	// arm.setStartStateToCurrentState();
	// arm.setNamedTarget("pose_1");
	
	// // Plan
	// moveit::planning_interface::MoveGroupInterface::Plan plan1;
	// // {arm.plan{plan1}}
	// bool success1 = (arm.plan(plan1) == moveit::core::MoveItErrorCode::SUCCESS); // with boolean to verify whether the plan is successfully created
	
	// if (success1) {
		// arm.execute(plan1);
	// }
	// arm.setStartStateToCurrentState();
	// arm.setNamedTarget("home");
	
	// // Plan
	// moveit::planning_interface::MoveGroupInterface::Plan plan2;
	// bool success2 = (arm.plan(plan2) == moveit::core::MoveItErrorCode::SUCCESS);
	
	// if (success2) {
		// arm.execute(plan2);
	// }
	
	// --------------------------------------------------------------------------------------------
	
	// // Joint Goal
	// std::vector<double> joints ={ 1.5, 0.5, 0.0, 1.5, 0.0, -0.7 };
	
	// arm.setStartStateToCurrentState();
	// arm.setJointValueTarget(joints);
	
	// // Plan
	// moveit::planning_interface::MoveGroupInterface::Plan plan1;
	// // {arm.plan{plan1}}
	// bool success1 = (arm.plan(plan1) == moveit::core::MoveItErrorCode::SUCCESS); // with boolean to verify whether the plan is successfully created
	
	// if (success1) {
		// arm.execute(plan1);
	// }
	
	
	// --------------------------------------------------------------------------------------------
	
	// Pose Goal  
	
	// for roll, pitch, & yaw (euler angle to quaternion)
	tf2::Quaternion q;
	q.setRPY(3.14, 0.0, 0.0);
	q = q.normalize();
	
	geometry_msgs::msg::PoseStamped target_pose;
	target_pose.header.frame_id = "base_link";
	target_pose.pose.position.x = 0.0;
	target_pose.pose.position.y = -0.7;
	target_pose.pose.position.z = 0.4;
	target_pose.pose.orientation.x = q.getX();
	target_pose.pose.orientation.y = q.getY();
	target_pose.pose.orientation.z = q.getZ();
	target_pose.pose.orientation.w = q.getW();
	
	arm.setStartStateToCurrentState();
	arm.setPoseTarget(target_pose);
	
	moveit::planning_interface::MoveGroupInterface::Plan plan1;
	// {arm.plan{plan1}}
	bool success1 = (arm.plan(plan1) == moveit::core::MoveItErrorCode::SUCCESS);
	
	if (success1) {
		arm.execute(plan1);
	}
	
	// Cartesian Path
	std::vector<geometry_msgs::msg::Pose> waypoints;
	geometry_msgs::msg::Pose pose1 = arm.getCurrentPose().pose;
	pose1.position.z += -0.2;
	waypoints.push_back(pose1);
	geometry_msgs::msg::Pose pose2 = pose1;
	pose2.position.y += 0.2;
	waypoints.push_back(pose2);
	geometry_msgs::msg::Pose pose3 = pose2;
	pose3.position.y += -0.2;
	pose3.position.z += 0.2;
	waypoints.push_back(pose3);
	
	moveit_msgs::msg::RobotTrajectory trajectory;
	
	double fraction = arm.computeCartesianPath(waypoints, 0.01, trajectory);
	
	if (fraction == 1) {
		arm.execute(trajectory);
	}
	
	rclcpp::shutdown();
	spinner.join();
	return 0;
}
```


**Commander Template with OOP**
```
#include <rclcpp/rclcpp.hpp>
#include <moveit/move_group_interface/move_group_interface.hpp>
#include <example_interfaces/msg/bool.hpp>

  
using MoveGroupInterface = moveit::planning_interface::MoveGroupInterface;
using Bool = example_interfaces::msg::Bool;
using namespace std::placeholders;

  
class Commander
{
public:
	Commander(std::shared_ptr<rclcpp::Node> node)
	{
		node_ = node;
		// Move Group Interfaces
		arm_ = std::make_shared<MoveGroupInterface>(node_, "arm");
		arm_->setMaxVelocityScalingFactor(1.0);
		arm_->setMaxAccelerationScalingFactor(1.0);
		gripper_ = std::make_shared<MoveGroupInterface>(node_, "gripper");
	
		open_gripper_sub_ = node_->create_subscription<Bool>(
			"open_gripper", 10, std::bind(&Commander::openGripperCallback, this, _1));
	}

  
	// Methods
	// Named goal
	void goToNamedTarget(const std::string &name)
	{
		arm_->setStartStateToCurrentState();
		arm_->setNamedTarget(name);
		planAndExecute(arm_);
	}

	// Joint Goal
	void goToJointTarget(const std::vector<double> &joints)
	{
		arm_->setStartStateToCurrentState();
		arm_->setJointValueTarget(joints);
		planAndExecute(arm_);
	}

	// Pose Goal
	void goTo`PoseTarget(double x, double y, double z,
						double ro`ll, double pitch, double yaw, bool cartesian_path=false)
	{
		tf2::Quaternion q;
		q.setRPY(roll, pitch, yaw);
		q = q.normalize();
		
		geometry_msgs::msg::PoseStamped target_pose;
		target_pose.header.frame_id = "base_link";
		target_pose.pose.position.x = x;
		target_pose.pose.position.y = y;
		target_pose.pose.position.z = z;
		target_pose.pose.orientation.x = q.getX();
		target_pose.pose.orientation.y = q.getY();
		target_pose.pose.orientation.z = q.getZ();
		target_pose.pose.orientation.w = q.getW();
		
		arm_->setStartStateToCurrentState();
		
		// Cartesian Path
		if (!cartesian_path) {
			arm_->setPoseTarget(target_pose);
			planAndExecute(arm_);
		}
		else {
			std::vector<geometry_msgs::msg::Pose> waypoints;
			waypoints.push_back(target_pose.pose);
			moveit_msgs::msg::RobotTrajectory trajectory;
		
			double fraction = arm_->computeCartesianPath(waypoints, 0.01, trajectory);
		
		if (fraction == 1) {
			arm_->execute(trajectory);
			}
		}
	}


	// Gripper
	void openGripper()
	{
		gripper_->setStartStateToCurrentState();
		gripper_->setNamedTarget("gripper_open");
		planAndExecute(gripper_);
	}
	
	void closeGripper()
	{
		gripper_->setStartStateToCurrentState();
		gripper_->setNamedTarget("gripper_closed");
		planAndExecute(gripper_);
	}

  
private:
	// Plan
	void planAndExecute(const std::shared_ptr<MoveGroupInterface> &interface)
	{
		MoveGroupInterface::Plan plan;
		bool success = (interface->plan(plan) == moveit::core::MoveItErrorCode::SUCCESS);
		
		if (success) {
			interface->execute(plan);
		}
	}
	
	void openGripperCallback(const Bool &msg)
	{
		if (msg.data) {
			openGripper();
		}
		else {
			closeGripper();
		}
	}

	std::shared_ptr<rclcpp::Node> node_;
	std::shared_ptr<MoveGroupInterface> arm_;
	std::shared_ptr<MoveGroupInterface> gripper_;
	
	rclcpp::Subscription<Bool>::SharedPtr open_gripper_sub_;
};


int main(int argc, char **argv)
{
	rclcpp::init(argc, argv);
	auto node = std::make_shared<rclcpp::Node>("commander");
	auto commander = Commander(node);
	rclcpp::spin(node);
	rclcpp::shutdown();
	return 0;
}
```

Run the commander
```
ros2 run robot_command_cpp commander
```


Publish joint data through terminal
```
ros2 topic pub -1 /joint_command example_interfaces/msg/Float64MultiArray "{data: [0.5, 0.5, 0.5, 0.5, 0.5, 0.5]}"
```

Include this in includePath in c_cpp_properties.json
```
/home/sofia/ros2_ws/install/robot_interfaces/include/**
```

Publish pose data through terminal
```
ros2 topic pub -1 /pose_command robot_interfaces/msg/PoseCommand "{x: 0.7, y: 0.0, z: 0.4, roll: 3.14, pitch: 0.0, yaw: 0.0, cartesian_path: false}"
```


# MoveIt Python API

Install ros jazzy moveit py
```
sudo apt install ros-jazzy-moveit-py
```

**Create a Commander Package**
- inside source folder
```
ros2 pkg create robot_command_py --build-type ament_python --dependencies rclpy
```
- create an init file

**Commander without OOP**
After the ROBOT_CONFIG for python api add this
```
def main(args=None):
	rclpy.init(args=args)
	robot = MoveItPy(node_name="moveit_py", config_dict=ROBOT_CONFIG)
	arm: PlanningComponent = robot.get_planning_component("arm")
	gripper: PlanningComponent = robot.get_planning_component("gripper")

# -------------------------- NAME GOAL -----------------------------------

	# # Name Target
	# arm.set_start_state_to_current_state()
	# arm.set_goal_state(configuration_name="pose_1")
	# plan_result = arm.plan()
	# if plan_result:
	# robot.execute(plan_result.trajectory, controllers=[])

# -------------------------- JOINT GOAL -----------------------------------

	# robot_state = RobotState(robot.get_robot_model())
	# joint_values = {
		# "joint1": 0.5,
		# "joint2": 0.5,
		# "joint3": 0.5,
		# "joint4": 0.5,
		# "joint5": 0.5,
		# "joint6": 0.5,
		# }
      
	# robot_state.joint_positions = joint_values
	# arm.set_start_state_to_current_state()
	# arm.set_goal_state(robot_state=robot_state)
	# plan_result = arm.plan()
	# if plan_result:
	# robot.execute(plan_result.trajectory, controllers=[])

# -------------------------- POSE GOAL -----------------------------------

	q_x, q_y, q_z, q_w = tf_transformations.quaternion_from_euler(3.14, 0.0, 0.0)
	pose_goal = PoseStamped()
	pose_goal.header.frame_id = "base_link"
	pose_goal.pose.position.x = 0.0
	pose_goal.pose.position.y = -0.7
	pose_goal.pose.position.z = 0.4
	pose_goal.pose.orientation.x = q_x
	pose_goal.pose.orientation.y = q_y
	pose_goal.pose.orientation.z = q_z
	pose_goal.pose.orientation.w = q_w

	arm.set_start_state_to_current_state()
	arm.set_goal_state(pose_stamped_msg=pose_goal, pose_link="tool_link")
	plan_result = arm.plan()
	if plan_result:
		robot.execute(plan_result.trajectory, controllers=[])
	
	rclpy.shutdown
```


**Commander with OOP**
Make the commander script executable
```
~/ros2_ws/src/robot_commander_py/robot_commander_py$ chmod +x commander_termplate.py 
```



Run the commander
```
ros2 run robot_command_py commander
```

Notes:
- Don't forget to add an entry point in setup.py

Publishing a sample gripper data
```
ros2 topic pub -1 /open_gripper example_interfaces/msg/Bool "data: true"
```

Publishing a sample joint data
```
ros2 topic pub -1 /joint_command example_interfaces/msg/Float64MultiArray "data: [0.5, 0.5, 0.5, 0.5, 0.5, 0.5]"
```

Publishing a sample pose data
```
ros2 topic pub -1 /pose_command robot_interfaces/msg/PoseCommand "{x: 0.7, y: 0.1, z: 0.3, roll: 3.14, pitch: 0.0, yaw: 0.0}"
```


# Connect MoveIt to Hardware
Create a custom robot_hardware c++ package
```
ros2 pkg create robot_hardware --build-type ament_cmake --dependencies rclcpp
```

This package contains
```
src
├── robot_hardware
│   ├── include
│   │   └── robot_hardware
|   |       ├── arm_hardware_interface.hpp
│   │       └── xl330_driver.hpp
│   └── src
|   |   └── arm_hardware_interface.cpp
│   ├── CMakeLists.txt
│   ├── package.xml

```

Then use the hardware interface created in the URDF:
Modify the robot.ros2_control.xacro (add an if/unless tag to switch between mock and real)
```
<ros2_control name="Arm" type="system">
	<hardware>
		<xacro:if value="$(arg use_mock_component)">
			<!-- By default, set up controllers for simulation. This won't work on real hardware -->
			<plugin>mock_components/GenericSystem</plugin>
		</xacro:if>
		<xacro:unless value="$(arg use_mock_component)">
			<plugin>arm_hardware/ArmHardwareInterface</plugin>
			<param name="joint1_motor_id">10</param>
			<param name="joint2_motor_id">20</param>
			<param name="dynamixel_port">/dev/ttyACM0</param>
		</xacro:unless>
	</hardware>
```

