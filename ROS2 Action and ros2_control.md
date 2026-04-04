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
