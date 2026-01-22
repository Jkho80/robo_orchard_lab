# SEM 推理 (工控机)

## 一、服务端 (宿主机)
### 1.1 激活 conda 环境
```bash
conda activate RoboTwingyx
```

### 1.2 运行服务端 
```bash
cd /home/asc_vln/Data/GYX/RoboOrchardLab/projects/sem/robotwin
python model_infer.py
```

### 1.3 更换模型
在 `model_infer.py` 找到类似 `output_path = "/home/asc_vln/Data/GYX/Final/bowls/checkpoints_bowls_final/checkpoint_3"` 并将其更换成你想要的模型

## 二、客户端 (Docker)
### 2.1 进入 docker 容器：ros2_SEM
打开方式：
1) 直接使用 VS Code 的 Remote Explorer 打开 (推荐)
2) 使用命令行
```bash
sudo docker exec -it ros2_SEM /bin/bash
```

### 2.2 启动相机节点

```bash
cd /root/ros2_ws/d435_ws2/
source install /root/ros2_ws/d435_ws2/install/setup.bash
bash /root/ros2_ws/d435_ws2/multi_cam.sh
```

### 2.3 启动机械臂节点
```bash
cd /root/ros2_ws/piper_ros/
source install /root/ros2_ws/d435_ws2/install/setup.bash
bash find_all_can_port.sh
bash can_muti_activate.sh
ros2 launch piper start_multi_arms.launch.py 
```

### 2.4 启动客户端
```bash
cd /root/ros2_ws/RoboOrchardLab/projects/sem/robotwin
python dual_arm_sync_deploy_node.py
```
