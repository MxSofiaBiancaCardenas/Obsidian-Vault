- Lerobot Plugin Github [Link](https://github.com/TrossenRobotics/lerobot_trossen)
- Lerobot Plugin Documentation [Link](https://docs.trossenrobotics.com/trossen_arm/main/tutorials/lerobot_plugin/setup.html)
- Lerobot Fork Github [Link](https://github.com/Interbotix/lerobot)
- Lerobot Fork Documentation [Link](https://docs.trossenrobotics.com/trossen_arm/main/tutorials/lerobot.html)

Teleoperate
```
uv run lerobot-teleoperate \
    --robot.type=widowxai_follower_robot \
    --robot.ip_address=192.168.1.4 \
    --robot.id=follower \
    --robot.cameras="{
        cam_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
        }" \
    --teleop.type=widowxai_leader_teleop \
    --teleop.ip_address=192.168.1.2 \
    --teleop.id=leader \
    --display_data=true
```

