**Formula of Oak D and Robot Arm (Oak as reference)**
robot_arm_x = oak_d_reference_x - (oak_d_x - robot_arm_reference_x)
robot_arm_y = oak_d_reference_y - (oak_d_y - robot_arm_reference_y)

Tasks
- Create a service client with custom interface to move the robot arm

Activate venv
`source ~/sofi_ws/sofi_env/bin/activate`

## REMINDERS
**ALWAYS SOURCE**
source install/setup.bash

**ALWAYS INCLUDE INIT FILE IN SUBMODULES**

**ALWAYS DO ROSDEP**
```
sudo rosedep init
rosdep update
```
