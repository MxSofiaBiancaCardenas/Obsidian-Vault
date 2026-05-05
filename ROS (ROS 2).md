
ROS
- provides a way of separating you code into reusable blocks, along with set of communication tools to easily communicate between all your subprograms
- provides several tools and plug&play libraries

# ROS 2 Tools
#### Python
Creating a Python file
```
touch <filename>.py
```
Creating a Python package
```
sofi@sofi-vm:~/ros2_ws/src$ ros2 pkg create <package_name> --build-type ament_python --dependencies rclpy
```
- must be in source folder under the workspace folder 

Building the created Python package
```
sofi@sofi-vm:~/ros2_ws$ colcon build

# or building only one package
sofi@sofi-vm:~/ros2_ws$ colcon build --packages-select <package_name>
```
- must be in workspace folder

Creating a C++ package
```
sofi@sofi-vm:~/ros2_ws/src$ ros 2 pkg create <package_name> --build-type ament_cmake --dependencies rclcpp
```
- must be in source folder under the workspace folder 

Building the created packages
```
sofi@sofi-vm:~/ros2_ws$ colcon build
```
- must be in workspace folder

Package - an independent unit inside your application
Nodes 
- subprograms in your application and is responsible for only one thing; they are inside the packages
- are combined into a graph
- communicate with each other through topics, services, and parameters
- no two nodes must have the same name

Build - Source - Run
```
~/worskpace$ colcon build --packages-select my_py_pkg

~/worskpace$ source install/setup.bash

~/worskpace$ ros2 run <file name> <exe file name>
~/worskpace$ ros2 run my_py_pkg py_node # sample 
```

#### C++
Creating a cpp file
```
touch <filename>.cpp
```

then same process of build-source-run with python


# Create Workspace
```
mkdir <name_ws>
cd <name_ws>
mkdir src

~/<name_ws>$ colcon build
cd install
~/<name_ws>/install$ source setup.bash
gedit .bashrc
```

then add in the last line
```
source ~/<name_ws>/install/setup.bash
```
### OOP Templates for Nodes
Python
```
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node

class MyCustomNode(Node): # MODIFY NAME
	def __init__(self):
		super().__init__("node_name") # MODIFY NAME

def main(args=None):
	rclpy.init(args=args)
	node = MyCustomNode() # MODIFY NAME
	rclpy.spin(node)
	rclpy.shutdown()

if __name__ == "__main__":
	main()
```

C++
```
#include "rclcpp/rclcpp.hpp"

class MyCustomNode : public rclcpp::Node // MODIFY NAME
{
public:
	MyCustomNode() : Node("node_name") // MODIFY NAME
	{
	}

private:
};

int main(int argc, char **argv)
{
	rclcpp::init(argc, argv);
	auto node = std::make_shared<MyCustomNode>(); // MODIFY NAME
	rclcpp::spin(node);
	rclcpp::shutdown();
	return 0;
}
```

rcl (ROS Client Library)
- ROS 2 library; pure C library that contains all the core functionalities
- serves as the bridge (with the ROS 2 middleware)
- Libraries for different languages
	- rclcpp - C++
	- rclpy - Python
	- rclnodejs - Node.js
	- rcljava - Java

Renaming a node at runtime
```
ros2 run <package_name> <node_name> --ros-args -r __node:=<new_name>

# or

ros2 run <package_name> <node_name> --ros-args -remap __node:=<new_name>

# Example
ros2 run my_py_pkg py_node --ros-args -r __node:=abc
```

Making a executable file
`chmod +x <exe_file>`

"to use --symlink-install, make sure the python files in this package are executable"

`--symlink-install` is a `colcon` build command option, that creates symbolic links (shortcuts) from the `install` directory back to your source code, allowing changes in source files (like Python scripts or config files) to take effect immediately without needing a full rebuild, speeding up iteration and improving IDE navigation, though it works best for non-compiled resource

Turtlesim - 2D simulation package

# Topics
- used for data streams
- noun
- is a named bus over which nodes exchange messages
- Data stream is unidirectional; nodes can publish on the topic and some nodes can subscribe to the topic
- Publishers and Subscribers are anonymous
- A topic has a name but also it has a message type, and all the publishers and subscriber on this topic must use the message type associated with the topic
- can be written in Python, C++, ... directly inside ROS nodes
- a node can have many publishers/subscribers for many different topics
- defined by *Name* (ex. `/number_count`), and an *Interface based on Message definition* (ex. `exampler_interfaces/msg/Int64`) which is the data structure of the information that you send

### To implement topics in your ROS 2 application:
- First create a node (or start from an existing one), then inside your node you can create any number of publishers/subscribers.
- A publisher and subscriber must publish/subscribe to the same topic name, and use the same data type. Those are the 2 conditions for successful topic communication.
- Then, once you’ve added some publishers/subscribers in your nodes, just launch your nodes, and the communication starts! You can debug them using the “ros2” command line tool, as well as rqt.

### Introspect ROS2 Topics with Command Line Tools
- List all the topic list that are active
	- `ros2 topic list`
- To show the topic info (Type, Publisher count, Subscription count)
	- `ros2 topic info /<topicname>`
- To print the arguments
	- `ros2 topic echo /robot_news`
- To see the details or what's in the interface
	- `ros2 interface show`
- To know the frequency at which the messages are published on the topic
	- `ros2 topic hz /<topicname>`
- To see the bandwidth/how much data is actually sent
	- `ros2 topic bw /robot_news`
- To publish a topic
```
ros2 topic pub -r <#> /<topicname> <type> "{data: <text>'}"
```
- "#" how many times per seconds
Example
```
ros2 topic pub -r 5 /robot_news example_interfaces/msg/String "{data: 'Hello from the terminal'}"
```

Remapping a Topic at Runtime
Publisher
```
ros2 run <packagename> <exe_name> --ros-args -r __node:<nodename> -r <topicname>:=<newname>
```
Ex.
```
ros2 run my_py_pkg robot_news_station --ros-args -r __node:my_station -r robot_news:=abc
```

Subscriber

```
ros2 run <packagename> <exe_name> --ros-args -r <topicname>:=<newname>
```
Ex.
```
ros2 run my_py_pkg smartphone --ros-args -r robot_news:=abc
```

Creating a publisher directly from the terminal
```
ros2 topic pub -r <#> /topic> <interface> "{linear: {x: 1.0}, angular: {z: 1.0}}"
```
- "#" how many times per seconds
Ex.
```
ros2 topic pub -r 2 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1,0}, angular: {z: 1,0}}"
```

Recording a ROS data to a bag
```
ros2 bag record /<topicname>
```
- mcap file and yaml file

Recording and providing a name
```
ros2 bag record -o test /<topicname>
```

To know the info of the recorded bag
```
ros2 bag info <foldername>
```

To play the recorded bag again
```
ros2 bag play <foldername>
```

Recording multiple topics
```
ros2 bag record /topicname /topic name
```

Recording all topics
```
ros2 bag record -o <foldername> -a
```

# Services
- used for client/server interaction
- verb
- Service is a client/server system
- either synchronous or asynchronous
- **Request-Response** one message type for Request, one message type for Response
- can be written in Python, C++, ... directly inside ROS nodes
- a service server can only exist once, but can have many clients
- defined by *Name* (ex. `/reset_number_count`), and an *Interface based on Service definition* (ex. `example_interfaces/srv/SetBool`) which contains one message definition for the request and on message definition for the response

```
ros2 service call /<topicname> <path> "{a: #, b: #}"

# Example
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 3, b: 7}"
```


### Introspect Services with Command Line
- To see the list of nodes
	- `ros2 node list`
- To see the node info
	- `ros2 node info /<nodename>`
- To see the list of services
	- `ros2 service list`
- To see the type of the service 
	- `ros2 service type /<servicename>`
- To see the interface of the service type
	- `ros2 interface show <service_type>`

To service call
```
ros2 service call /<service_name> <service_type> "{a: #, b: #}"

# Example
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 5, b: 7}"
```
- `rqt` can also be used to service call (and the python and cpp script)


### Remapping a Service
- If you renamed a service in the server side you need to rename it too in the client side
Example
```
# From server side
ros2 run my_py_pkg add_two_ints_server --ros-args -r add_two_ints:=abc

# From client side
ros2 run my_py_pkg add_two_ints_client_no_oop --ros-args -r add_two_ints:=abc
```


# Interfaces
- use primitive types to create a message definition
- you can create a message definition using other message definitions
- are the actual content that you send over the topic or over the service

## Create Interface package
```
$ cd ~/ros2_ws/src/
$ ros2 pkg create robot_interfaces

$ cd ~/ros2_ws/src/my_robot_interfaces/
$ rm -rf include/
$ rm -rf src/
$ mkdir msg
$ mkdir srv
```

## Creating an Interface
### Creating message
- Create a message folder (must be in the package path)
```
# Example
ros2_ws/src/robot_interfaces$ mkdir msg
```

- Create a message
	- Start with and separate words with an uppercase, no dashes, and no underscores
```
# Example
ros2_ws/src/robot_interfaces$ touch HardwareStatus.msg
```

- Configure the package for you custom message
1. Modify the package.xml 
```
<buildtool_depend>ament_cmake</buildtool_depend>

# Add these 3 lines
<buildtool_depend>rosidl_default_generators</buildtool_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>

<test_depend>ament_lint_auto</test_depend>
```
2. Modify the CMakeLists.txt
```
find_package(ament_cmake REQUIRED)
# add the following lines
find_package(rosidl_default_generators REQUIRED)
rosidl_generate_interfaces(${PROJECT_NAME}
"your custom interfaces will be here"
"one per line"
"no comma for separating lines"
)

ament_export_dependencies(rosidl_default_runtime)
```

- Then build the package using colcon build
```
ros2_ws$ colcon build --packages-select robot_interfaces
```

- To verify
```
~$ ros2 interface show robot_interfaces/msg/HardwareStatus
```

### Creating Service
- Create a service folder (must be in the package path)
```
# Example
ros2_ws/src/robot_interfaces$ mkdir srv
```

- Create a service
	- Start with and separate words with an uppercase, no dashes, and no underscores
```
# Example
ros2_ws/src/robot_interfaces/srv$ touch ComputeRectangleArea.srv
```

Sample custom srv interface
```
# Request
bool move_robot
bool go_home
---
# Response
bool success
```
- you can have a Request and no Response

- Then build the package using colcon build
```
ros2_ws$ colcon build --packages-select robot_interfaces
```

For both msg and srv, after setting up the package
- Add a new file in the right folder: msg/ or srv/
- Add one line into CMakeLists.txt
- Compile with “colcon build”
- Source the ROS2 workspace (in terminator) `source .bashrc`


## Introspect Services with Command Line
- To show interface
	- `#Example: ros2 interface show example_interfaces/msg/Int64`
- To see the list of interfaces
	- `ros2 interface list`
- To see the interface of one package
	- `ros2 interface package <package_name`


# Parameters
- provides settings for the nodes and you set its values at runtime
- a parameter is specific to a node
- Parameter Types: Boolean, Int, Double, String, Lists,...

## Setting up parameters
1. Declaring the parameters in the source code
	- Declare the parameters `declare_parameters()`
		- Ex. `self.declare_parameter("number", 2)`
	- Then get the parameters declared
		- Ex. `self.number_ = self.get_parameter("number").value`
2. You can also set the values in terminal (if not, the node will use the default values written in the source code)
	- Ex. `ros2 run my_py_pkg number_publisher --ros-args -p number:=3 -p timer_period:=0.5`
	- Must respect the data type set in the source code
	- To print the value of one parameter
		- Ex. `ros2 param get /robot_news_station robot_name`
3. If you didn't have access to the source code, you can modify the parameters in the terminal, for example
	- run the the package/node first
		- `ros2 run turtlesim turtlesim_node`
	- get the parameter list in another terminal window 
		- `ros2 param list`
	- then stop the running node the restart it again but with --ros-args
		- `ros2 run turtlesim turtlesim_node --ros-args -p background_b:=85`
4. Setting up the parameters by creating a yaml file
	- create yaml directory: `mkdir yaml_params`
	- create yaml file and edit it using gedit
		- `touch number_params.yaml`
		- `gedit number_params.yaml`
	- inside the yaml file, write the node and then set the parameters like this (also get the parameter list of the running node)		
```
/number_publisher:
  ros__parameters:
    number: 5
    timer_period: 0.7
```
>	- then run it `ros2 run my_py_pkg number_publisher --ros-args --params-file ~/yaml_params/number_params.yaml`
>	- you can also set more than 1 parameters in one node
```
/number_publisher1:
  ros__parameters:
    number: 5
    timer_period: 0.7
    
/number_publisher2:
  ros__parameters:
    number: 3
    timer_period: 1.0
```
> 	- the run it `ros2 run my_py_pkg number_publisher --ros-args -r __node:=number_publisher1 --params-file ~/yaml_params/number_params.yaml`

## Parameter Callback
- Set a parameter callback if you want to modify the values after running the node
- Add `add_post_set_parameters_callback` and `parameters_callback` variable in the source code
```
# Example
# Add in __init__ variable
self.add_post_set_parameters_callback(self.parameters_callback)

# Create parameter callback variable
def parameters_callback(self, params: list[Parameter]):
	for param in params:
		if param.name == "number":
		self.number_ = param.value
```
> 	- then set the parameter you want to post-change in the terminal
> 		- `ros2 param set /number_publisher number 4`
> 		- `ros2 param get /number_publisher number` - to print the changed parameter

# Launch Files
- Launch file allows us to start the entire application with one single file, one command line, in one terminal. You can add any number of nodes and configure them

## Creating launch file
- You can create the launch files in any of your packages but for organization you can create its own separate package
	- `~/ros2_ws/src$ ros2 pkg create robot_bringup`
	- `~/ros2_ws/src$ cd robot_bringup/` then remove include and src
	- `~/ros2_ws/src/robot_bringup$ mkdir launch`
	- then edit the CMakeLists.txt
		- remove the BUILD_TESTING part
>		- add this
>		`install(DIRECTORY
			 `launch
			 `DESTINATION share/${PROJECT_NAME}/
			 `)`
	-  then create a launch.xml file
	Example:
```
<launch>
	<node pkg="my_py_pkg" exec="number_publisher" />
	<node pkg="my_cpp_pkg" exec="smartphone" />
</launch>
```
>    - then add the packages in package.xml
```
#Example
<buildtool_depend>ament_cmake</buildtool_depend>

# add these sample packages
<exec_depend>my_py_pkg</exec_depend> 
<exec_depend>my_cpp_pkg</exec_depend>
```
## Running the launch file
- build the launch package
	- `~/ros2_ws$ colcon build --packages-select robot_bringup`
	- `~/ros2_ws$ source install/setup.bash`
- then launch it
	- `$ ros2 launch robot_bringup number_app.launch.xml`

## Python Launch File
- you can write launch file in python too but writing it in xml file is easier and requires less codes
Example:
```
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
	ld = LaunchDescription()
	
	number_publisher = Node(
		package="my_py_pkg",
		executable="number_publisher"
	)

	smartphone = Node(
		package="my_cpp_pkg",
		executable="smartphone,
	)

	ld.add_action(number_publisher)
	ld.add_action(smartphone)

	return ld
```
- you can use python launch file if advanced features/functionalities are only available in python
- you can also import a python launch file inside an xml file
- create a .launch.xml file and inside that write something like this
```
<launch>
	<include file="$(find-pkg-share robot_bringup)/launch/number_app.launch.py" />
</launch>
```
- then colcon build it then try to launch it using `ros2 launch <package> <launch.xmlfile>`

## Remapping in a Launch File
- remapping a package (create a .launch.xml file, then write something like this)
Example:
```
<launch>
	<node pkg="my_py_pkg" exec="number_publisher" name="number_publisher_renamed" />
	<node pkg="my_cpp_pkg" exec="smartphone" name="smartphone_renamed"/>
</launch>
```

- remapping a topic
Example:
```
<launch>
	<node pkg="my_py_pkg" exec="number_publisher" name="number_publisher_renamed">
		<remap from="/number" to="/number_renamed" />
	</node>
	<node pkg="my_cpp_pkg" exec="smartphone" name="smartphone_renamed">
		<remap from="/robot_news" to="/robot_news_renamed" />
	</node>
</launch>
```

## Loading parameters in launch file
```
<launch>
	<node pkg="my_py_pkg" exec="number_publisher" name="number_publisher_renamed">
		<remap from="/number" to="/number_renamed" />
		<param name="number" value="5" />
		<param name="timer_period" value="1.5" />
	</node>
	<node pkg="my_cpp_pkg" exec="smartphone" name="smartphone_renamed">
		<remap from="/robot_news" to="/robot_news_renamed" />
	</node> 
</launch> 
```

**Loading a parameter yaml file in launch file**
```
<launch>
	<node pkg="my_py_pkg" exec="number_publisher" name="number_publisher_renamed">
		<remap from="/number" to="/number_renamed" />
		<param from="$(find-pkg-share robot_bringup)/config/number_app.yaml" />
	</node>
	<node pkg="my_cpp_pkg" exec="smartphone" name="smartphone_renamed">
		<remap from="/robot_news" to="/robot_news_renamed" />
	</node>
</launch>
```

## Adding a namespace to nodes
- In terminal
```
# Example
ros2 run my_cpp_pkg number_publisher --ros-args -r __ns:/test
```

- in launch file
```
<launch>
	<node pkg="my_py_pkg" exec="number_publisher" name="number_publisher_renamed" namespace="/abc">
		<remap from="number" to="number_renamed" />
		<param from="$(find-pkg-share robot_bringup)/config/number_app.yaml" />
	</node>
	<node pkg="my_cpp_pkg" exec="smartphone" name="smartphone_renamed" namespace="/abc">
		<remap from="robot_news" to="robot_news_renamed" />
	</node>
</launch>
```

## Summary
Setup for launch files:
- Create a new package <robot_name>_bringup (best practice).
- Create a launch/ folder at the root of the package.
- Configure CMakeLists.txt to install files from this launch/ folder.
- Create any number of files you want inside the launch/ folder, ending with .launch.py.
    
Run a launch file:
- After you’ve written your file, use “colcon build” to install the file.
- Don’t forget to source your environment
- Start the launch file with `ros2 launch <package> <name_of_the_file>`

# Turtle Project

for target position use Pythagorean theorem a^2 + b^2 = c^2

Move Turtlesim robot to Goal location [article](https://automaticaddison.com/how-to-move-the-turtlesim-robot-to-goal-locations-ros/#:~:text=Real%2DWorld%20Applications,References)
Go to Goal [tutorial](https://wiki.ros.org/turtlesim/Tutorials/Go%20to%20Goal)\
Catch Them All [github](https://github.com/moekatra/catch_them_all_turtlesim)

position = linear = distance of hypotenuse
orientation = angular = difference of the target theta and self.theta

**To determine the parameters for callbacks**
For Service Callbacks:
- always `(self, request, response)` - fixed by ROS2

For Client Callbacks:
- at least `(self, future)`
- can be `(self, future, param1, param2)` if using partial from functools



# Reminders
- Always update package.xml and CMakeLists.txt for all packages