# ROS 2 Action 

## Python
### Create an Action Definition

**Create a Custom Interface**
Create a package for interfaces (if you haven't) inside src
```
ros2 pkg create robot_interfaces
```

```
rm -rf include/ src/
```

```
mkdir msg srv action
```

For example
CountUntil.action
```
# Goal
int64 target_number
float64 period
---
# Result
int64 reached_number
---
# Feedback
int64 current_number
```

Add these line in package.xml
```
<test_depend>ament_lint_auto</test_depend>
<test_depend>ament_lint_common</test_depend>

# ADD THESE LINE
<buildtool_depend>rosidl_default_generators</buildtool_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_package</member_of_group>
```

Then remove the build testing block and add these lines
```
# find dependencies
find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
"action/ActionName.action"
)

ament_export_dependencies(rosidl_default_runtime)
```

### Create a package (for your Action Server-Client)
Create a package inside src
```
ros2 pkg create actions_py --build-type ament_python --dependencies rclpy robot_interfaces
```

### Create Action Server
Create your script inside ros2_ws/src/actions_py/actions_py/ 
```
touch count_until_server.py
```

Make it executable
```
chmod +x count_until_server.py
```

Then write the python OOP template in server script 
Sample server script
```
#!/usr/bin/env python3
import time
import rclpy
from rclpy.node import Node
from rclpy.action import ActionServer
from rclpy.action.server import ServerGoalHandle
from robot_interfaces.action import CountUntil

class CountUntilServerNode(Node):
	def __init__(self):
		super().__init__("count_until_server")
		self.count_until_server_ = ActionServer(
		self,
		CountUntil,
		"count_until",
		execute_callback=self.execute_callback)
	
	def execute_callback(self, goal_handle: ServerGoalHandle):
		# Get request from goal
		target_number = goal_handle.request.target_number
		period = goal_handle.request.period
		
		# Execute the action
		self.get_logger().info("Executing the goal")
		counter = 0
		for i in range(target_number):
			counter += 1
			self.get_logger().info(str(counter))
			time.sleep(period)
		
		# Once done, set goal final state
		goal_handle.succeed()
		  
		# and send the result
			result = CountUntil.Result()
			result.reached_number
			return result

def main(args=None):
	rclpy.init(args=args)
	node = CountUntilServerNode()
	rclpy.spin(node)
	rclpy.shutdown()

if __name__ == "__main__":
	main()
```


# ros2_control

ros2_controllers [github](https://github.com/ros-controls/ros2_controllers/tree/master)

Create a separate xacro file to declare the ros2_control tags (Add a ros2_control tag in URDF)
Sample:
```
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

	<ros2_control name="MobileBaseHardwareInterface" type="system">
		<hardware>
			<plugin>mock_components/GenericSystem</plugin>
			<param name="calculate_dynamics">true</param>
		<hardware>
		<joint name="base_right_wheel_joint">
			<command_interface name="velocity" />
			<state_interface name="position" />
			<state_interface name="velocity" />
		</joint>
		<joint name="base_left_wheel_joint">
			<command_interface name="velocity" />
			<state_interface name="position" />
			<state_interface name="velocity" />
		</joint>
	</ros2_control>

</robot>
```

Create a controller configs inside robot_bringup
- this can contain different ros2_controllers such as Joint State Broadcaster and Diff Drive Controller

Run via Terminal
Initialized robot
```
ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$(xacro /home/sofia/ros2_ws/src/robot_description/urdf/robot_car.urdf.xacro)"
```

Run controller manager
```
ros2 run controller_manager ros2_control_node --ros-args --params-file /home/sofia/ros2_ws/src/robot_bringup/config/my_robot_controllers.yaml 
```

Run each controller
```
ros2 run controller_manager spawner joint_state_publisher
```

Launch the rviz gui
```
ros2 run rviz2 rviz2 -d /home/sofia/ros2_ws/src/robot_description/rviz/car_urdf_config.rviz
```

Teleop using keyboard
```
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/diff_drive_controller/cmd_vel -p stamped:=true
```


**Launch File for ros2_control**
create a .launch.xml file
then add the executables in package.xml (exec_depend)


**ros2_control Commands**

To see the list of controllers
```
ros2 control list_controllers
```

To see the list of controller types
```
ros2 control list_controller_types
```

To see the list of hardware interfaces
```
ros2 control list_hardware_interfaces
```

To see the list of hardware components
```
ros2 control list_hardware_components
```


## Create a C++ Hardware Driver

Create a robot_hardware c++ package
```
ros2 pkg create robot_hardware --build-type ament_cmake --dependencies rclcpp
```

Sample robot_hardware directory tree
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

## For testing the driver
Install the ros dynamixel sdk
```
sudo apt install ros-jazzy-dynamixel-sdk*
```

Create a robot_hardware c++ package (for dynamixel xl330)
```
ros2 pkg create dxl_test --build-type ament_cmake --dependencies rclcpp dynamixel_sdk
```

Sample driver package directory tree
```
src
├── robot_hardware
│   ├── include
│   │   └── robot_hardware
│   │       └── xl330_driver.hpp
│   └── src
|   |   └── test_motors.cpp
│   ├── CMakeLists.txt
│   ├── package.xml

```

For creating custom motor driver (hpp file), check the documentation of your hardware driver (i.e. dynamixel xl330; it also has an SDK which you can used for your driver.hpp) 

Add the driver.hpp in includePath in c_cpp_properties.json so that you can include it in other scripts

Create a test_motors.cpp inside src of driver package

To check for device name, you can check the list of all terminal (TTY) devices and try disconnecting and connecting the device
