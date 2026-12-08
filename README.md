# Hesper | 机器人运动控制与 ROS 2

求职方向为机器人运动控制算法。公开项目聚焦于机械臂视觉伺服、RGB-D 抓取和移动底盘闭环控制，涵盖感知、坐标变换、任务状态机和执行器接口。

## 核心技术

- **控制与机器人开发** · ROS 2 Humble、视觉伺服、手眼标定、分阶段抓取、里程计目标跟踪、速度仲裁
- **编程与感知** · Python、C++、OpenCV、RGB-D、YOLO、PyTorch
- **平台与接口** · RDK X5、Orbbec、RoArm-M3 串口、AIRBOT Play SDK、ROS 1/ROS 2 桥接

## 代表项目

| 项目 | 技术看点 |
| --- | --- |
| [Dog Arm · 四足平台机械臂视觉伺服](https://github.com/hesper941-ops/dog-arm) | 红色物块 RGB-D 定位、手眼坐标变换、居中优先的自适应小步伺服与分段下降。含 ROS 1/ROS 2 抓取任务接口。 |
| [AIRBOT · RGB-D 视觉抓取](https://github.com/hesper941-ops/airbot-vision-grasping) | OpenCV 检测、三维反投影和眼在手上坐标变换。开环任务状态机通过单一执行节点调用机械臂 SDK。 |
| [OriginCar · ROS 2 智能车控制](https://github.com/hesper941-ops/origincarpro) | 语义航点任务、里程计闭环跟踪、视觉避障、速度仲裁与启停门控。 |
| [多模态意图与场景识别](https://github.com/hesper941-ops/machine_learning) | PyTorch Perceiver 融合视觉、语音、文本与 IMU 特征。含缺失模态和噪声条件的实验脚本。 |
