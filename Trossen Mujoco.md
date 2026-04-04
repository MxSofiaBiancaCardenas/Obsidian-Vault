Mujuco API [Types](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html)

# Modifying task
- edit ee_sim_env.py and sim_env.py

ee_sim_env.py and sim_env.py
- `initialize_episode(self, physics)`: Sets up the initial environment state, including robot and object positions.
- `get_env_state(self, physics)`: Defines the data to be recorded as observations from the environment.
- `get_reward(self, physics)`: Implements the reward function to determine task success criteria.

A MuJoCo free joint always stores:
`[x, y, z, qw, qx, qy, qz] → 7 values`
`physics.named.data.qpos[-7:] = BOX_POSE[0]`
the 7 values refers to the position/coordinates of a box, if there are two boxes then it will be 14

`get_env_state()` method retrieves the environment state, which includes the joint positions of the red box.

- Each robot arm has **6 arm joints + 2 gripper joints = 8 joints per arm**.
- Two arms → **16 joints total**.
- So the first 16 entries in `qpos` are the robot.

the `get_env_state` and `get_reward` is the same for `ee_sim_env.py and sim_env.py`

`get_env_state()` and `get_reward()` methods are the same in both files, but we have to implement them in both files because they are used in different contexts
ee_sim_env.py is used for running scripted policy, sim_env.py is used for running the joint controlled simulation


# Changing policy behavior (scripted policy)
To define new behavior for the robotic arms, modify scripted_policy.py. Update the trajectory generation logic in `PickAndTransferPolicy.generate_trajectory()` or create a new class of your own.

Each movement step in the trajectory is defined by:
- `t`: The time step at which the movement occurs.
- `xyz`: The target position of the end effector in 3D space.
- `quat`: The target orientation of the end effector, represented as a quaternion.
- `gripper`: The target gripper finger position (0 to 0.044, where 0 is closed and 0.044 is fully open).

```
# Get original pose and rotate it -45 degrees around the X-axis
gripper_pick_quat = Quaternion(init_mocap_pose_right[3:])
gripper_pick_quat = gripper_pick_quat * Quaternion(
	axis=[1.0, 0.0, 0.0], degrees=-45
)
```
`mocap_pose_right` stores `[x, y, z, qw, qx, qy, qz]` — position then quaternion. So `[3:]` skips the first 3 (position) and grabs everything from index 3 onward, which is the **quaternion (rotation)** of the right gripper. Then it rotates that quaternion by -45 degrees around the Y axis to adjust the gripper's approach angle for picking.


need to edit xml too (scene_joint and scene_mocap)


# CAD to URDF/MJCF
1. [Onshape to URDF](https://neurobionics.github.io/onshape-robotics-toolkit/tutorials/export/)
2. [Fusion to MJCF](https://yasunori.jp/en/2024/07/13/mujoco-model-yourself.html) - tutorial for manuall writing an xml file 
3. [Fusion to URDF for ROS2](https://github.com/runtimerobotics/fusion360-urdf-ros2)
4. [Fusion to URDF](https://github.com/syuntoku14/fusion2urdf) original fork of (3), for ROS1
5. [Fusion to MJCF](https://github.com/ACDC4Robot/Fusion360) - can convert to URDF, MJCF, SDF; references (4)

## URDF to MJCF



quaternion calculator: https://www.andre-gaschler.com/rotationconverter/


mujoco viewer
```
python -m mujoco.viewer
```
```
MUJOCO_GL=glx python -m mujoco.viewer
```


```
<body name="follower_left_base_link" pos="0.405 -0.9 0.97" euler="0 0 77" gravcomp="1">

<body name="follower_right_base_link" pos="0.75 -0.9 0.97" euler="0 0 77" gravcomp="1">
```


euler = rpy  (radians)


make the cube in shape and size with the letter


record
```
python trossen_arm_mujoco/scripts/record_sim_episodes.py \
	--task_name sim_transfer_cube \
	--data_dir sim_transfer_cube \
	--num_episodes 1 \
	--onscreen_render
```
```
python trossen_arm_mujoco/scripts/record_sim_episodes.py \
	--task_name sim_transfer_cube \
	--data_dir sim_transfer_cube \
	--num_episodes 2 \
	--onscreen_render \
	--cam_names cam_high,cam_left_wrist,cam_right_wrist,cam_d405
```

convert into mp4
```
python trossen_arm_mujoco/scripts/visualize_eps.py \
    --data_dir sim_transfer_cube \
    --output_dir videos \
    --fps 50
```



Right mocap pos: [-0.019982 -0.212613  0.202586]
Left mocap pos: [-0.019982  0.212613  0.202586]

to determine the values for meet_xyz 
```
# Fixed meeting point in space

meet_xyz = np.array([0.75, 0.0, 0.3])
```

Generate trajectory for box_xyz=array([ 1.    , -0.4375,  1.01  ])
Right EE start: [ 0.75       -0.74530442  1.20182823]
Left EE start:  [ 0.405      -0.74530442  1.20182823]

- **x=0.75** → same x as the right EE start position
- **y=-0.55** → midpoint between the right arm's y (-0.745) and the cube's y (-0.4375)
- **z=1.20** → roughly matching the right EE start height (1.202)

Gripper Pick Quat: [ 0.65328148 -0.27059805 -0.27059805  0.65328148]


mocap resting pose (left pos, left quat)
```
Left: ( 0.405  -0.7543  1.1335) (-0.70710678  0.          0.         -0.70710678)
Right: (0.75   -0.7543  1.1335) (0.70710678 0.         0.         0.70710678)
```

updated mocap resting pose
```
mocap_left  pos : [0.405 0.13203755 1.37955832]
mocap_left  quat: [-7.07106781e-01 5.55111512e-17 -5.55111512e-17 -7.07106781e-01]
mocap_right pos : [0.75 0.13203755 1.37955832]
mocap_right quat: [7.07106781e-01 -5.55111512e-17 5.55111512e-17 7.07106781e-01]
```

```
link_6 left  pos after FK: [ 0.405  -0.0363  1.1335]
link_6 right pos after FK: [ 0.75   -0.0363  1.1335]
```

```
# left arm

np.copyto(physics.data.mocap_pos[0], [0.405, 0.13203755, 1.37955832])
np.copyto(physics.data.mocap_quat[0], [-0.70710678, 0, 0, -0.70710678])

# right arm
np.copyto(physics.data.mocap_pos[1], [0.75, 0.13203755, 1.37955832])
np.copyto(physics.data.mocap_quat[1], [0.70710678, 0, 0, 0.70710678])
```

**PIPELINE:**
ee_sim_env_downdraft
- downdraft -> follower_mocap -> scene_mocap_downdraft 
sim_env_downdraft
- downdraft -> follower -> scene_joint_downdraft


mujoco expect half-sizes
envelope size = 240 mm × 105 mm
in mujoco
size = 0.120 mm x .0525 mm


follower grip max = 0.044

move down gripper joint 3
```
gripper_pick_quat = Quaternion(init_mocap_pose_right[3:]) * Quaternion(axis=[0.0, 1.0, 0.0], degrees=90)
```


```
joint_traj = [ts.observation["qpos"] for ts in episode]

# === FIX: Replace gripper qpos with commanded gripper actions ===
# Collect the commanded gripper values from the policy
policy2 = policy_cls(inject_noise)
env2 = make_sim_env(TransferCubeEETask, "stationary_ai/scene_mocap.xml", args.task_name, cam_list=cam_list)
ts2 = env2.reset()
commanded_grippers = []
for step in range(episode_len):
    action = policy2(ts2)
    # action layout from ee_sim_env: [xyz(3), quat(4), gripper(1)] x2 = 16
    # gripper is at index 7 (left) and 15 (right)
    commanded_grippers.append((action[7], action[15]))
    ts2 = env2.step(action)
del env2, policy2

# Now overwrite gripper qpos in joint_traj
# qpos layout: [left_arm(6), left_grip_right(1), left_grip_left(1), right_arm(6), right_grip_right(1), right_grip_left(1)]
for t in range(len(joint_traj)):
    left_grip, right_grip = commanded_grippers[t]
    joint_traj[t][6]  = left_grip   # left gripper right_carriage
    joint_traj[t][7]  = left_grip   # left gripper left_carriage
    joint_traj[t][14] = right_grip  # right gripper right_carriage
    joint_traj[t][15] = right_grip  # right gripper left_carriage
```

But honestly, the **simplest and most reliable fix** is: the `ee_sim_env` already works — just make sure the `episode_final_reward` check passes before replaying. If the ee_sim_env episode **failed** (box not picked up), the `joint_traj` will have bad gripper data and the replay will also fail and push the box.

**Check your success rate first:**
```
Episode X Successful   → replay will likely work
Episode X Failed       → skip this episode, don't replay it
```



**The question is: what is `qpos[7]` during descent in `ee_sim_env`?**

In `ee_sim_env` with mocap, the gripper is commanded open (`0.044`) but the **observed `qpos`** of the gripper joints may already be partially closed due to contact with the box during descent — because the mocap body physically intersects. When that partially-closed value gets replayed in `sim_env` where the fingers are real rigid bodies, the fingers close prematurely mid-descent and push the box.

**The fix is in your recording script** — after collecting `joint_traj`, overwrite the gripper columns with the **commanded** gripper values from the policy, not the observed ones:

python

```python
joint_traj = [ts.observation["qpos"] for ts in episode]

# Overwrite gripper qpos with commanded values to avoid
# premature closing during sim_env replay
policy_cmd = policy_cls(inject_noise)
env_cmd = make_sim_env(
    TransferCubeEETask,
    "stationary_ai/scene_mocap.xml",
    args.task_name,
    cam_list=cam_list,
)
ts_cmd = env_cmd.reset()
for t in range(len(joint_traj)):
    action_cmd = policy_cmd(ts_cmd)
    ts_cmd = env_cmd.step(action_cmd)
    # action_cmd[-1] is right gripper, action_cmd[7] is left gripper
    # Overwrite both carriage joints for each gripper
    joint_traj[t][6]  = action_cmd[7]   # left gripper
    joint_traj[t][7]  = action_cmd[7]
    joint_traj[t][14] = action_cmd[15]  # right gripper
    joint_traj[t][15] = action_cmd[15]
del env_cmd, policy_cmd
```

Add this block right after:

python

```python
joint_traj = [ts.observation["qpos"] for ts in episode]
subtask_info = episode[0].observation["env_state"].copy()
```

This is actually what the docstring comment **"Replace the gripper joint positions with the commanded joint position"** was referring to — it's just that Trossen left the implementation out.

```
Table_Assy_Mail_Spreader_Housing:
  world pos: [0.56407655 0.37541509 0.9165    ]
  X extent (front face normal): [ 7.23310301e-14  1.00000000e+00 -2.59237076e-14]
  Y extent: [-3.10862447e-15  2.59237076e-14  1.00000000e+00]
  Z extent (up): [ 1.00000000e+00 -7.23310301e-14  3.16413562e-15]
Table_Assy_M0_Top_Plate:
  world pos: [0.56407655 0.37541509 0.991     ]
  X extent (front face normal): [-7.23310301e-14 -1.00000000e+00  2.59237076e-14]
  Y extent: [-3.10862447e-15  2.59237076e-14  1.00000000e+00]
  Z extent (up): [-1.00000000e+00  7.23310301e-14 -3.16413562e-15]
Table_Assy_Side_Plates_Left:
  world pos: [0.5755   0.3473   0.901499]
  X extent (front face normal): [-1.44328993e-15 -1.00000000e+00  2.67008637e-14]
  Y extent: [ 4.70734562e-14 -2.67563749e-14 -1.00000000e+00]
  Z extent (up): [ 1.00000000e+00 -1.38777878e-15  4.70734562e-14]
Table_Assy_Rear_Panel:
  world pos: [0.577     0.5185995 1.151499 ]
  X extent (front face normal): [ 3.60822483e-15 -2.66249485e-14 -1.00000000e+00]
  Y extent: [ 6.74473525e-14 -1.00000000e+00  2.66249485e-14]
  Z extent (up): [-1.00000000e+00 -6.74473525e-14 -3.60822483e-15]
Table_Assy_Chute_01:
  world pos: [0.9765     0.26647563 0.9015    ]
  X extent (front face normal): [ 1.00000000e+00 -3.47135032e-15  4.53880832e-16]
  Y extent: [-4.53880832e-16  2.78110868e-14  1.00000000e+00]
  Z extent (up): [-3.47135032e-15 -1.00000000e+00  2.78110868e-14]
Rear panel world pos: [0.577     0.5185995 1.151499 ]
Rear panel rotation matrix:
[[ 3.60822483e-15  6.74473525e-14 -1.00000000e+00]
 [-2.66249485e-14 -1.00000000e+00 -6.74473525e-14]
 [-1.00000000e+00  2.66249485e-14 -3.60822483e-15]]
```


include depth data/spatial data

```
step = 880
box_pose = array([ 0.6326262 , -0.35418453,  1.11228994,  0.97255356,  0.06520675,
       -0.22335122,  0.00137496])
```

```
step = 900
box_pose = array([ 0.6333839 , -0.36237854,  1.12523647,  0.96405806,  0.06209325,
       -0.25655891, -0.0302325])
       
t=900 box_xyz=[ 0.63342371 -0.36287335  1.12601428]
```


```
<body name="Table_Assy_Chute_01" pos="0.08082437029044659 -1.4210854715202004e-16 0.400999999999965" euler="3.1415926535897922 -1.5707963267948946 0">

<geom name="Table_Assy_Chute_01_geom" type="mesh" mesh="Table_Assy_Chute_01" pos="0 0 0" euler="0 0 0" contype="0" conaffinity="0"/>

<geom name="Table_Assy_Chute_01_col" type="box" size="0.05 0.05 0.005" pos="0 0 0" contype="1" conaffinity="1"/>

<inertial mass="0.40162002519738565" pos="0.05772619690397901 0.09360286537352258 0.6484517705304826" fullinertia="0.005361750452761825 0.007420254096579313 0.002829995039988406 -0.0004265341319401823 0.000835543411297146 0.0006737716338254691" />
```