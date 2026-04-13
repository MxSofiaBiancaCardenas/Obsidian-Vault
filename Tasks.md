# 1
- [x] Generate synthetic data for [[NLP]] training (organization, names)
	- Filipino names {1000/1000}
	- English names {1040/1040}
	- Organization names {1000/1000}
	- [x] Uploaded in google drive
 - [ ] ~~Research on sensors that could determine bulky objects [[Detection of bulky objects]]~~
 - [ ] Collect [[OCR]] data from all of our boxes (I'll help you naman kung paano ito)

- **Once dumating yung postage stamps natin, take a picture of each stamp individually for synthetic data generation.**
	- [x] picture postage stamps for synthetic data generation
	- [x] once double sided tape has arrived, make physical mails
- **Then, we will create the real-world postage stamp dataset together**
- **Then, image capture the postage stamp envelopes**
- **Fix the data -> data annotation**
- **[[Finetune object detection model for postage stamps (experiment on CNN, Vision Transformers, and VLM)]]**

- Bale your task nalang is to set up the training and inference script for different open source [[Object Detection Models]]. then we can experiment na once we finish the data gathering

- Learn LLM: [Course: LLM Engineering: Master AI, Large Language Models & Agents | Udemy](https://www.udemy.com/course/llm-engineering-master-ai-and-large-language-models/learn/lecture/52932165?start=0#overview)

- [ ] Fix data on postage stamps (synthetic data and real data)
- [ ] Finetune object detection model on postage stamps
- [ ] Think of ways to make the system efficient (is there a better layout design?)



# 2
1. **Learn uv**: [https://www.youtube.com/watch?v=AMdG7IjgSPM](https://www.youtube.com/watch?v=AMdG7IjgSPM)
2. **The Dataset Format** (Lerobot, RLDS, using Rosbag (please practice), and the conversion of Lerobot to another format)
    1. Rosbag: [https://docs.ros.org/en/jazzy/Tutorials/Advanced/Recording-A-Bag-From-Your-Own-Node-Py.html](https://docs.ros.org/en/jazzy/Tutorials/Advanced/Recording-A-Bag-From-Your-Own-Node-Py.html)
        1. Rosbag records and replays the data (we have to configure this in Trossen so we can easily record and replay with rosbag)
        2. Turtlesim example: [https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html)
    2. Use [any4lerobot](https://github.com/Tavish9/any4lerobot/) to convert dataset formats
        1. Lerobot to RLDS only
        2. Use this code as a basis to test the data conversion on a sample data
```
from huggingface_hub import snapshot_download

# Download the entire repository
snapshot_download(
	repo_id="lerobot/aloha_static_cups_open",    
	repo_type="dataset",
	local_dir="sample_lerobot_data"
    )
```
            
3. **Familiarize with Azure Blob Storage API** (transfer files from and to azure blob storage)
    1. Data transfers using the Dataset format (Lerobot, RLDS, Rosbag)
    2. What is the most common format: Lerobot, RLDS, or Rosbag?
    3. Can we convert Rosbag to any format (Lerobot, RLDS, OpenX, etc.)?
        1. [ros2bag to lerobot github](https://github.com/konu-droid/ros2bag_lerobot)
4. **Runpod** (Transfer files and use docker with it)
    1. Sofi Documentation:  [Notion](https://www.notion.so/Runpod-Transferring-of-Files-2fe0a95eeb1680f388c5ebc0c19e6dba?source=copy_link)
5. **Jetson Orin** (medium priority)
    1. I believe we will get this earlier than the robot arm. Please check videos that could help you in familiarizing the Jetson Orin
    2. Video Tutorial to set it up: [https://www.youtube.com/watch?v=-PjMC0gyH9s](https://www.youtube.com/watch?v=-PjMC0gyH9s)
6. **Trossen Documentation**
    1. Familiarize with teloperation setup, data gathering setup, model training setup, model inference setup
    2. ROS setup for possible rule-based programming
        1. ros2_control
            1. [https://articulatedrobotics.xyz/tutorials/mobile-robot/applications/ros2_control-concepts/](https://articulatedrobotics.xyz/tutorials/mobile-robot/applications/ros2_control-concepts/)
        2. CAD to URDF
            1. Github: [https://github.com/neurobionics/onshape-robotics-toolkit](https://github.com/neurobionics/onshape-robotics-toolkit)
            2. Documentation: [https://neurobionics.github.io/onshape-robotics-toolkit/tutorials/export/](https://neurobionics.github.io/onshape-robotics-toolkit/tutorials/export/)
    3. Mujoco (least priority)
    4. Isaac Sim (least priority)
7. **Docker, Kubernetes, AWS in Udemy**

# Current tasks
- [x] Learn uv
- [x] Lerobot
- [x] RLDS
- [x] Rosbag
- [x] Any4lerobot (lerobot to rlds)
- [x] Rosbag to lerobot
- [ ] Azure blob
- [x] Runpod
- [ ] try training trossen using the mock data converted using forge
- [ ] Jetson Orin
- [x] CAD to URDF
- [ ] Isaac Sim
- [ ] Configure training script and model inference (lerobot)
- [ ] integrate buzzer arduino code inside leader script