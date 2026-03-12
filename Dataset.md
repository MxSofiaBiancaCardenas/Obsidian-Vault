# Plan

- Save the common metadata across datasets with Rosbag
- Simultaenously save data in Lerobot
- Automatically save these to cloud to prevent full storage in the local setup
- Prepare a script to convert data from Lerobot to RLDS & Rosbag to Lerobot/RLDS

# Common Metadata across datasets

| **Metadata**                                                                                 | **Description**                                                                                                                                                         |
| -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Independent Variable**                                                                     |                                                                                                                                                                         |
| timestamp: float32                                                                           | • The independent variable that relates all variables together                                                                                                          |
| **Dependent Variables**                                                                      |                                                                                                                                                                         |
| **Robot States**                                                                             |                                                                                                                                                                         |
| observation.state: list                                                                      | • Robot information such as joint positions, velocities, gripper state, motor angles, torques, end-effector positions, and any proprioceptive data at a given timestamp |
| • What the robot perceives from its environment                                              |                                                                                                                                                                         |
| action: list                                                                                 | • What the robot will do next after knowing the current observation state                                                                                               |
| • This also consists of robot information                                                    |                                                                                                                                                                         |
| **Camera Information**                                                                       |                                                                                                                                                                         |
| videos: image                                                                                | • mp4 video that is recording what the robot is doing                                                                                                                   |
| depth_information: image                                                                     | • Depth information of the camera saved as a png file                                                                                                                   |
| **Indexing**                                                                                 |                                                                                                                                                                         |
| episode_index: int64                                                                         | • Identifies which demonstration/trajectory/episode a particular datapoint belongs to                                                                                   |
| • 1 episode = 1 complete task execution from start to finish                                 |                                                                                                                                                                         |
| frame_index: int64                                                                           | • A timeline of that particular episode (the image)                                                                                                                     |
| task_index: int64                                                                            | • Used when you have multi-task datasets                                                                                                                                |
| • This is used to identifiy which tasks a data belongs to                                    |                                                                                                                                                                         |
| index: int64                                                                                 | • A global unique identifier across entire dataset                                                                                                                      |
| start_frame: int                                                                             | • The start index of a frame                                                                                                                                            |
| end_frame: int                                                                               | • The end index of a frame                                                                                                                                              |
| **Unique Identifiers**                                                                       |                                                                                                                                                                         |
| experiment_id                                                                                | • A unique identifier for a particular episode (different from episode index)                                                                                           |
| episode_id                                                                                   | • A unique identifier for a particular episode                                                                                                                          |
| agent_id                                                                                     | • A unique identifier for the control policy that was running on the robot when the data was collected                                                                  |
| **Language Instruction**                                                                     |                                                                                                                                                                         |
| task_name: string / action_text: string                                                      | • The action that the robot is doing                                                                                                                                    |
| • The specific task of a robot                                                               |                                                                                                                                                                         |
| • Example: “Place onion into the plastic bag in the shopping cart”                           |                                                                                                                                                                         |
| init_scene_text: string                                                                      | • Description of the starting scenario                                                                                                                                  |
| • "The robot is in front of the fruit shelf in the supermarket.”                             |                                                                                                                                                                         |
| skill: string                                                                                | • The general procedure of a robot                                                                                                                                      |
| • Example: the action_text is to “Pick up an onion from the shelf” so the skill is “Pick”    |                                                                                                                                                                         |
| environment_config                                                                           | • Settings/parameters that define how the environment behaves                                                                                                           |
| • Example: gravity, object_mass, table_height, camera_angle, max_episode_length, reward_type |                                                                                                                                                                         |
| **Feedbacks**                                                                                |                                                                                                                                                                         |
| next.done: bool                                                                              | • Indicates whether the episode terminates after this step                                                                                                              |
| reward: float32                                                                              | • The feedback signal after taking an action                                                                                                                            |
| • It tells you how close you are to your goal after doing the action                         |                                                                                                                                                                         |
| is_terminal: bool                                                                            | • Checks if the task ended (either you won, lost, oor some system timeout happened)                                                                                     |
| • True: Goal was reached or failure occured                                                  |                                                                                                                                                                         |
| • False: Timeout/truncation                                                                  |                                                                                                                                                                         |
| discount: float                                                                              | • How much the agent values future rewards compared to immediate awards                                                                                                 |
| • A value between 0 to 1                                                                     |                                                                                                                                                                         |
| • Higher, more value to future rewards                                                       |                                                                                                                                                                         |
| invalid: bool                                                                                | • Marks broken or incomplete episodes                                                                                                                                   |

# Popular Formats

| Format                                 | Description                                                                                                                                                                                                                                                                                                                                               | Metadata                                                                                                                                                                                                                                                  |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lerobot                                | • Uses HuggingFace’s Lerobot library to record data  <br>• Many formats can be converted to Lerobot using [Any4Lerobot](https://github.com/Tavish9/any4lerobot/)                                                                                                                                                                                          | • observation.state (list)  <br>• action (list)  <br>• episode_index (int64)  <br>• frame_index (int64)  <br>• timestamp (float32)  <br>• next.done (bool)  <br>• index (int64)  <br>• task_index (int64)                                                 |
| Rosbag                                 | • A tool from ROS2 to record and playback data                                                                                                                                                                                                                                                                                                            | • published topics and services                                                                                                                                                                                                                           |
| Reinforcement Learning Datasets (RLDS) | • It is a format developed by Google/DeepMind to handle RL and IL applications  <br>• Standardized Format typically build on top of TensorFlow Datasets (TFDS)  <br>• Efficient storage by handling large data using TFRecord  <br>• Manipulates data by filtering episodes, transforming observations/actionas, combine datasets, and compute statistics | • Episode  <br>- episode_id  <br>- agent_id  <br>- environment_config  <br>- experiment_id  <br>- invalid  <br>• Step  <br>- is_first  <br>- is_last  <br>- action, reward, discount  <br>- observations  <br>- action  <br>- is_terminal  <br>- discount |

# Lerobot
- https://docs.phospho.ai/learn/lerobot-dataset
- https://huggingface.co/docs/lerobot/en/lerobot-dataset-v3
# For Lerobot Imitation Learning
| Field                       | Meaning                                 |
| --------------------------- | --------------------------------------- |
| **action**                  | Desired robot movement (training label) |
| **observation.state**       | Actual robot joint positions            |
| **observation.images.up**   | Top camera video metadata               |
| **observation.images.side** | Side camera metadata                    |
| **timestamp**               | Time of the frame                       |
| **frame_index**             | Index into the MP4 video                |
| **episode_index**           | Which demonstration this row belongs to |
| **index**                   | Global dataset row ID                   |
| **task_index**              | Which task this episode is for          |
| **data_path**               | Parquet file path                       |
| **video_path**              | MP4 file path used for images           |
It is organized into three main components:
- Tabular Data: data such as joint states, actions, and timestamps
- Visual Data: camera frames concatenated and encoded into MP4
- Metadata: JSON/Parquet records describing schema (feature names, dtypes, shapes), frame rates, normalization stats, and episode segmentation (start/end offsets into shared Parquet/MP4 files)

## Lerobot Structure
lerobot v2.1 (episode-based)
```
<dataset_name>/
├── data/
│   └── chunk-000/
│       ├── episode_000000.parquet
│       ├── episode_000001.parquet
│       └── ...
├── videos/
│   └── chunk-000/
│       ├── observation.images.main/  (or your_camera_key_1)
│       │   ├── episode_000000.mp4
│       │   └── ...
│       ├── observation.images.secondary_0/ (or your_camera_key_2)
│       │   ├── episode_000000.mp4
│       │   └── ...
│       └── ...
├── meta/
│   ├── info.json
│   ├── episodes.jsonl
│   ├── tasks.jsonl
│   ├── episodes_stats.jsonl  (for v2.1) or stats.json (for v2.0)
│   └── README.md (often, for Hugging Face Hub)
└── README.md (top-level, for Hugging Face Hub)
```

```
# v2.1 (episode-based)
├── data/
│   └── chunk-000/
│       ├── episode_000000.parquet
│       ├── episode_000001.parquet
│       └── ...
├── videos/
    └── image_key/
	    └── chunk-000/
	        │   ├── episode_000000.mp4
	        │   └── ...
	        
# v3.0 (file-based)
├── data/
│   └── chunk-000/
│       ├── file-000.parquet
│       ├── file-001.parquet
│       └── ...
├── videos/
    └── image_key/
	    └── chunk-000/
	        │   ├── file-000.mp4
	        │   └── ...
```

## Recording a lerobot dataset
- From trossen lerobot plugin: https://docs.trossenrobotics.com/trossen_arm/main/tutorials/lerobot_plugin/record_episode.html
- From hugging face [docs](https://huggingface.co/docs/lerobot/en/il_robots?record=API+example#record-a-dataset)


## HDF5 (Mujoco)
- `sim` A boolean attribute indicating whether the data was collected in simulation (`True`) or on real hardware (`False`).
- `observations` group: Contains all the observations recorded during the simulation.
    > - `images` subgroup: Stores image data from multiple cameras.
    >     > - Each camera has its own dataset named after the camera (e.g., `cam_name`).
    >     > - Dataset shape: `(max_timesteps, 480, 640, 3)`, where:
    >     >     > - `max_timesteps`: Number of timesteps in the episode.
    >     >     > - `480, 640, 3`: Image dimensions (height, width, RGB channels).
    >     > - Data type: `uint8` (8-bit unsigned integers for pixel values).
    >     > - Chunked storage: `(1, 480, 640, 3)` for efficient access to individual timesteps.
    > - `qpos`: Joint positions of the robot arms in radians and gripper positions in meters.
    >     > - Shape: `(max_timesteps, 16)`, where:
    >     >     > - `max_timesteps`: Number of timesteps in the episode.
    >     >     >     
    >     >     > - `16`: Number of joints (8 per arm: 6 revolute in radians + 2 prismatic in meters).
    > - `qvel`: Joint velocities of the robot arms in radians/s and gripper velocities in meters/s.
    >     > - Shape: `(max_timesteps, 16)`.
- `action`: Contains the commanded joint positions (in radians) and gripper positions (in meters) for the robot arms.
    > - Shape: `(max_timesteps, 16)`, where:
    >     > - `max_timesteps`: Number of timesteps in the episode.
    >     > - `16`: Number of control dimensions (8 per arm: 6 revolute joints in radians + 2 prismatic joints in meters).


# Rosbag
- a bag file for storing ROS message data
- a ROS package that facilitates recording from and playing back from ROS topics (that were being published)
- [Format](https://wiki.ros.org/Bags/Format/2.0#Records-1)
- it is consist of a bag header, compressed chunks containing message data and connection records (topic names, message definitions), and a two-layer index structure that enables efficient random access to time-stamped messages organized by connection ID
- Recording a bag from a node [docs](https://docs.ros.org/en/jazzy/Tutorials/Advanced/Recording-A-Bag-From-Your-Own-Node-Py.html)

## Commands
To know the info of the recorded bag
```
ros2 bag info <foldername>
```

To play the recorded bag again
```
ros2 bag play <foldername>
```

To echo the topic
```
ros2 topic echo /<topicname>
```

### Record a bag from a topic
Recording a ROS data from a topic to a bag
```
ros2 bag record /<topicname>
```
- mcap file and yaml file

Recording and providing a name
```
ros2 bag record -o test /<topicname>
```

Recording multiple topics
```
ros2 bag record /topicname /topic name
```

Recording all topics
```
ros2 bag record -o <foldername> -a
```

### Record a bag from a node
1. Create a  package
```
ros2 pkg create --build-type ament_python --license Apache-2.0 bag_recorder_nodes_py --dependencies rclpy rosbag2_py example_interfaces std_msgs
```

#### Simple Bag Recorder
2. Write a python node (simple_bag_recorder.py) 
```
import rclpy
from rclpy.node import Node
from rclpy.serialization import serialize_message
from std_msgs.msg import String

import rosbag2_py

class SimpleBagRecorder(Node):
    def __init__(self):
        super().__init__('simple_bag_recorder')
        self.writer = rosbag2_py.SequentialWriter()

        storage_options = rosbag2_py.StorageOptions(
            uri='my_bag',
            storage_id='mcap')
        converter_options = rosbag2_py.ConverterOptions('', '')
        self.writer.open(storage_options, converter_options)

        topic_info = rosbag2_py.TopicMetadata(
            id=0,
            name='chatter',
            type='std_msgs/msg/String',
            serialization_format='cdr')
        self.writer.create_topic(topic_info)

        self.subscription = self.create_subscription(
            String,
            'chatter',
            self.topic_callback,
            10)
        self.subscription

    def topic_callback(self, msg):
        self.writer.write(
            'chatter',
            serialize_message(msg),
            self.get_clock().now().nanoseconds)

def main(args=None):
    rclpy.init(args=args)
    sbr = SimpleBagRecorder()
    rclpy.spin(sbr)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

3. Add entry point in setup.py
```
entry_points={
    'console_scripts': [
        'simple_bag_recorder = bag_recorder_nodes_py.simple_bag_recorder:main',
    ],
```

4. Build then run

#### Record synthetic data from a node (with a timer)
- this generates some data
- uses a node with a timer; use this if your data generation is external to the node, such as reading data directly from a hardware (e.g. camera)

2. Write a python node (data_generator_node.py)
```
import rclpy
from rclpy.node import Node
from rclpy.serialization import serialize_message
from example_interfaces.msg import Int32

import rosbag2_py

class DataGeneratorNode(Node):
    def __init__(self):
        super().__init__('data_generator_node')
        self.data = Int32()
        self.data.data = 0
        self.writer = rosbag2_py.SequentialWriter()

        storage_options = rosbag2_py.StorageOptions(
            uri='timed_synthetic_bag',
            storage_id='mcap')
        converter_options = rosbag2_py.ConverterOptions('', '')
        self.writer.open(storage_options, converter_options)

        topic_info = rosbag2_py.TopicMetadata(
            id=0,
            name='synthetic',
            type='example_interfaces/msg/Int32',
            serialization_format='cdr')
        self.writer.create_topic(topic_info)

        self.timer = self.create_timer(1, self.timer_callback)

    def timer_callback(self):
        self.writer.write(
            'synthetic',
            serialize_message(self.data),
            self.get_clock().now().nanoseconds)
        self.data.data += 1

def main(args=None):
    rclpy.init(args=args)
    dgn = DataGeneratorNode()
    rclpy.spin(dgn)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

3. Add entry point in setup.py
4. Build then run

#### Record synthetic data from an executable
- non-node executable
- use when you do not need to use any functionality from the ROS infrastructure

2. Write a python executable (data_generator_executable.py)
```
from rclpy.clock import Clock
from rclpy.duration import Duration
from rclpy.serialization import serialize_message
from example_interfaces.msg import Int32

import rosbag2_py

def main(args=None):
    writer = rosbag2_py.SequentialWriter()

    storage_options = rosbag2_py.StorageOptions(
        uri='big_synthetic_bag',
        storage_id='mcap')
    converter_options = rosbag2_py.ConverterOptions('', '')
    writer.open(storage_options, converter_options)

    topic_info = rosbag2_py.TopicMetadata(
        id=0,
        name='synthetic',
        type='example_interfaces/msg/Int32',
        serialization_format='cdr')
    writer.create_topic(topic_info)

    time_stamp = Clock().now()
    for ii in range(0, 100):
        data = Int32()
        data.data = ii
        writer.write(
            'synthetic',
            serialize_message(data),
            time_stamp.nanoseconds)
        time_stamp += Duration(seconds=1)

if __name__ == '__main__':
    main()
```

3. Add entry point in setup.py
4. Build then run


# RLDS (Reinforcement Learning Dataset)
- an ecosystem of tools to store, retrieve and manipulate episodic data in the context of Sequential Decision Making including Reinforcement Learning (RL), Learning for Demonstrations, Offline RL or Imitation Learning
- Tutorial [notebook](https://colab.research.google.com/github/google-research/rlds/blob/main/rlds/examples/rlds_tutorial.ipynb)
- Examples [notebook](https://colab.research.google.com/github/google-research/rlds/blob/main/rlds/examples/rlds_examples.ipynb)
- [Paper](https://arxiv.org/abs/2111.02767)
## Format
The dataset is retrieved as a `tf.data.Dataset` of Episodes where each episode contains a `tf.data.Dataset` of steps.

- **Episode**: dictionary that contains a `tf.data.Dataset` of Steps, and metadata.
    The metadeta fields are user-defined. While no names or types are prescribed, we propose a set of optional fields that are generic and useful.
    - Metadata optional fields:
        - `episode_id`: Unique identifier of the episode within the dataset. The episode ID should also be unique with high probability across datasets so different datasets can be merged easily on the fly.
        - `agent_id`: Unique identifier of the agent(s) that generated the episode. In a multi-agent setting, this could be for example a tensor of size Nx2 where N is the number of agents and where each pair represents the agent name in the environment and the ID of the agent that actually generated the episode.
        - `environment_config`: Configuration of the environment that was used to generate the episode.
        - `experiment_id`: Identifier of an experiment when the episode was generated as part of an experiment.
        - `invalid`: Flag to signal invalid episodes, which in general should be discarded at read time. Since episodes are in general recorded step by step, there are a few scenarios where an episode might be incomplete: e.g. machine preemption. This flag is usually used in datasets that have just been created and not polished for sharing.
- **Step**: dictionary that contains:
    - Mandatory fields:
        - `is_first`: if this is the first step of an episode that contains the initial state.
        - `is_last`: if this is the last step of an episode, that contains the last observation. When true, `action`, `reward` and `discount`, and other custom fields subsequent to the observation are considered invalid.
    - Optional fields:
        - `observation`: current observation
        - `action`: action taken in the current observation
        - `reward`: return after applying the action to the current observation
        - `is_terminal`: if this is a terminal step
        - `discount`: discount factor at this step.
        - extra metadata
    
When `is_terminal = True`, the `observation` corresponds to a final state, so `reward`, `discount` and `action` are meaningless. Depending on the environment, the final `observation` may also be meaningless.
    
  If an episode ends in a step where `is_terminal = False`, it means that this episode has been truncated. In this case, depending on the environment, the action, reward and discount might be empty as well.
  
Note: Although some fields of the steps are optional, all the steps in the same dataset are required to have the same fields.


# Any4Lerobot
- [Github](https://github.com/Tavish9/any4lerobot/)
- Lerobot to RLDS only

Use this code as a basis to test the data conversion on a sample data
```
from huggingface_hub import snapshot_download

# Download the entire repository
snapshot_download(
	repo_id="lerobot/aloha_static_cups_open",    
	repo_type="dataset",
	local_dir="sample_lerobot_data"
    )
```

Convert command (modify the paths)
convert.sh
```
python lerobot2rlds.py \
    --src-dir /path/to/lerobot/dataset \
    --output-dir /path/to/rlds_dir \
    --task-name default_task
```


Download source code:
```
git clone https://github.com/Tavish9/any4lerobot.git
```

Modify path in `convert.sh`:
```
python lerobot2rlds.py \
    --src-dir /path/to/lerobot/dataset \
    --output-dir /path/to/rlds_dir \
    --task-name default_task
```

 Customizing rlds:

```
    --encoding-format png \
    --version 1.0.0 \
    --citation "@{...}"
```

For more flags, check `python lerobot2rlds.py --help`

Execute the script:
```
cd lerobot2rlds && bash convert.sh
```


# Rosbag to Lerobot
- Github [link](https://github.com/konu-droid/ros2bag_lerobot)

**Prerequisites:** Your ROS2 bag **must** contain messages on the topics specified in the configuration, particularly:
- `STATE_TOPIC` (e.g., `/joint_states`) for robot joint positions/velocities.   
- `ACTION_TOPIC` (e.g., `/joint_command`) for the commands sent to the robot.
- `IMAGE_TOPIC` (e.g., `/rgb`) for visual observations.
- `TF_TOPIC` / `TF_STATIC_TOPIC` (e.g., `/tf`, `/tf_static`) for coordinate frame information, if relevant. 
- `TASK_DESCRIPTION_TOPIC` (e.g., `/task`)` topic for task descriptions.

# Rosbag to RLDS
- Forge github [Link](https://github.com/arpitg1304/forge/tree/main)

           TO →
FROM ↓     RLDS   LeRobot   RoboDM
─────────────────────────────────
RLDS               -              ✓                ✓
LeRobot        ✓             -                 ✓
RoboDM        ✓            ✓                -
Zarr                 ✓            ✓               ✓
HDF5              ✓            ✓               ✓
Rosbag           ✓           ✓                ✓

## Basic Commands
**Basic inspection**
```
forge inspect /path/to/dataset
```

**Basic conversion**
```
forge convert /path/to/input /path/to/output --format lerobot-v3
```
Target formats:
- `lerobot-v3` - LeRobot v3 (recommended for HuggingFace)
- `rlds` - RLDS/TensorFlow Datasets
- `robodm` - RoboDM .vla format (up to 70x compression)

**View a dataset**
```
forge visualize /path/to/dataset
```

**Basic quality report**
```
forge quality /path/to/dataset
```

**Basic statistics**
```
forge stats /path/to/dataset
```

**Verify conversion quality**
```
# Compare original vs converted
forge visualize original_dataset/ --compare converted_dataset/

# Check statistics match
forge stats original_dataset/ --output original.json
forge stats converted_dataset/ --output converted.json
diff original.json converted.json
```
