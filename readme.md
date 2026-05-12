# mid360原始工程解读
## diablo_bringup.launch.py
第一步先看整体启动文件
```bash
ros2 launch diablo_bringup diablo_bringup.launch.py 
```

### 1) 传感器驱动：Livox 激光雷达---驱动包
/livox_driver_node
直接读取传感器数据流  不读取话题

### 2) 感知转换：将 Livox 点云投影为 2D LaserScan 供导航/建图使用---官方节点
pointcloud_to_laserscan_node

### 3) 传感器驱动：RealSense 相机---本工程没有源码
/camera/camera
工程当中没有源码

### 4) 远程通信：MQTT 收发---MQTT
/ros_to_mqtt_publisher
/mqtt_to_ros_node

#### /ros_to_mqtt_publisher
  Subscribers:

  Publishers:
    /mqtt_txd: std_msgs/msg/String

#### /mqtt_to_ros_node
  Subscribers:
    /diablo/sensor/Battery: sensor_msgs/msg/BatteryState
    /fix: sensor_msgs/msg/NavSatFix
    /mqtt_txd: std_msgs/msg/String
  Publishers:
    /cmd_vel: geometry_msgs/msg/Twist
    /led: std_msgs/msg/String
    /mqtt_rxd: std_msgs/msg/String
    /stand: std_msgs/msg/String





### 5) 机器人控制：底盘控制 + 站立控制 + 简易 UI
启动三个节点
diablo_ctrl_node
diablo_stand_node
user_interface_node

#### diablo_ctrl_node
底盘核心控制节点，负责真正和机器人底层控制器通信。


发布
/diablo_ctrl_node
  Subscribers:
    /diablo/MotionCmd: motion_msgs/msg/MotionCtrl

  Publishers:
    /diablo/sensor/Battery: sensor_msgs/msg/BatteryState
    /diablo/sensor/Body_state: motion_msgs/msg/RobotStatus
    /diablo/sensor/Imu: sensor_msgs/msg/Imu
    /diablo/sensor/ImuEuler: ception_msgs/msg/IMUEuler
    /diablo/sensor/Motors: motion_msgs/msg/LegMotors


- 将高层控制指令转换为底盘 SDK 命令并下发
- 发布机器人传感器信息

#### diablo_stand_node
站立/蹲下指令转换节点，负责把简单字符串命令转换为机器人姿态控制消息。

/diablo_stand_node
  Subscribers:
    /stand: std_msgs/msg/String
  Publishers:
    /key_control: motion_msgs/msg/MotionCtrl

功能：
- 订阅 `/stand` 接收 `standup` 和 `sitdown` 指令
- 生成 `MotionCtrl` 消息并发布到 `/key_control`
- 通过组合姿态、升降、站立模式等字段实现机器人站起或蹲下

它本身不直接控制底盘，而是把人类可读命令转换成底层可执行控制消息。

#### user_interface_node---UI界面
简易图形界面节点，提供桌面按钮控制。
不在node当中显示
在 diablo_ctrl.launch.py 里，user_interface_node 只是把可执行文件 ui_tools.py 当作进程拉起。
ui_tools.py 里没有 rclpy.init、没有 Node、没有 create_publisher。它是 Tkinter 程序，通过 subprocess 调 ros2 topic pub 发消息。
ros2 node list 只显示已经注册到 ROS 图里的节点。纯 GUI 进程不会显示。


### 节点6) 控制消息转换：融合 cmd_vel 与键盘控制消息
msg_convert//ros类当中写的是msg_convert

/msg_convert
  Subscribers:
    /cmd_vel: geometry_msgs/msg/Twist               # 导航来的控制指令
    /key_control: motion_msgs/msg/MotionCtrl        # 

  Publishers:
    /diablo/MotionCmd: motion_msgs/msg/MotionCtrl   # 最终控制消息


### 7) 坐标系：机器人静态/动态 TF
静态TF发布
'base_footprint','base_link'
'base_link', 'diablo_robot'
'base_link', 'livox_frame'
'base_link', 'camera_link'
#### display_no_rviz.launch.py
发布了两个节点
robot_state_publisher
joint_state_publisher/joint_state_publisher_gui

##### robot_state_publisher
读取URDF，运动学计算与坐标变换发布
/robot_state_publisher
  Subscribers:
    /joint_states: sensor_msgs/msg/JointState

  Publishers:
    /robot_description: std_msgs/msg/String     # URDF
    /tf: tf2_msgs/msg/TFMessage                 # 动态TF
    /tf_static: tf2_msgs/msg/TFMessage          # 静态TF


##### joint_state_publisher/joint_state_publisher_gui
解析 URDF 模型，为所有非固定关节生成并发布角度数据
发布关节角到 joint_states

/joint_state_publisher
  Subscribers:
    /robot_description: std_msgs/msg/String
  Publishers:
    /joint_states: sensor_msgs/msg/JointState




### 节点8) 状态估计：融合轮速里程计与 IMU 输出 /odom---第三方库
ekf_filter_node
核心是扩展卡尔曼滤波
把 IMU + 轮式里程计按各自可信度融合
输出更稳定的机器人位姿估计
/ekf_filter_node
  Subscribers:
    /diablo/sensor/Imu: sensor_msgs/msg/Imu
    /diablo_odom: nav_msgs/msg/Odometry                         # 轮式里程计
    /set_pose: geometry_msgs/msg/PoseWithCovarianceStamped      #  RViz 里点“2D Pose Estimate
  Publishers:
    /diagnostics: diagnostic_msgs/msg/DiagnosticArray           # 运行状态和健康信息，用于调试和监控
    /odom: nav_msgs/msg/Odometry
    /tf: tf2_msgs/msg/TFMessage

### 节点9) 里程计发布：基于电机状态计算轮式里程计
odom_publish_node

/odom_publish_node
  Subscribers:
    /diablo/sensor/Motors: motion_msgs/msg/LegMotors    # 订阅电机状态

  Publishers:
    /diablo_odom: nav_msgs/msg/Odometry                 # 生成里程计消息



### 节点10) 外设控制：氛围灯
不重要









## ros2 topic list
第二步、启动核心bringup节点后使用`ros2 topic list`查看话题名称
/cmd_vel
/diablo/MotionCmd
/diablo/sensor/Battery
/diablo/sensor/Body_state
/diablo/sensor/Imu
/diablo/sensor/ImuEuler
/diablo/sensor/Motors
/diablo_odom
/diagnostics
/fix
/joint_states
/key_control
/led
/mqtt_rxd
/mqtt_txd
/odom
/parameter_events
/robot_description
/rosout
/scan
/set_pose
/stand
/tf
/tf_static


## ros2 node list
第三步、节点名称

------------------------------------------------------
/camera/camera                          # 相机
/livox_lidar_publisher                  # 雷达

-------------------------------------------------------


/diablo_ctrl_node                       # 控制
/diablo_stand_node                      # 站立
/UI节点不显示

/odom_publish_node                      # 电机-》轮式里程计
/ekf_filter_node                        # 轮式里程计+IMU-》里程计

/msg_convert                            # 控制指令融合


/mqtt_to_ros_node                       # MQTT
/ros_to_mqtt_publisher                  # MQTT


------------------------------------------------------

/pointcloud_to_laserscan                # 点云转scan

/robot_state_publisher                  # URDF
/joint_state_publisher                  # URDF

------------------------------------------------------
/static_transform_publisher
/static_transform_publisher
/static_transform_publisher
/static_transform_publisher
/transform_listener_impl_55a6eec31060
/transform_listener_impl_55e0225a1df0
------------------------------------------------------


# 文件结构
整体分为三部分
`diablo_perception`：感知模块
`diablo_ros2`：ROS2核心模块
`utilities`:第三方库

src
├── 3rdparty
│   └── small_gicp
├── diablo_perception
│   ├── FASTLIO2_ROS2                  FAST-LIO2 主体，含回环、重定位与地图优化相关组件
│   ├── linefit_ground_segmentation_ros2  地面分割算法（点云地面/非地面分离）
│   ├── loam_interface                 LOAM 系统接口与数据桥接
│   ├── pb_nav2_plugins                Nav2 自定义插件集合
│   ├── pcd2grid                       PCD 点云转栅格地图工具
│   ├── point_lio_ros2                 Point-LIO 激光惯导里程计
│   ├── sensor_scan_generation         传感器坐标系激光扫描生成与转换
│   ├── terrain_analysis               地形分析模块（局部）
│   └── terrain_analysis_ext           扩展地形分析模块（大尺度）
├── diablo_ros2
│   ├── diablo_basic            基础能力层
│   ├── diablo_bringup          启动
│   ├── diablo_convert          控制消息转换层，把 cmd_vel 与键盘控制等输入统一转换为底盘控制消息。
│   ├── diablo_description      机器人坐标系与模型描述，主要提供 TF 关系定义与相关启动文件。
│   ├── diablo_led              氛围灯控制模块
│   ├── diablo_mqttMQTT         通信模块，提供消息接收与发送节点，用于云端/上位机互联。
│   ├── diablo_navigation2      2D 导航模块，包含地图、导航参数与 Nav2 启动文件。
│   ├── diablo_odom             轮式里程计模块，根据电机状态计算并发布机器人里程计信息。
│   ├── diablo_rviz             可视化配置模块，提供常用 RViz 配置文件与启动入口。
│   ├── diablo_slam             建图与定位算法入口，集成 gmapping、slam_toolbox、cartographer 等方案。
│   └── diablo_visualise        仿真与模型可视化模块，包含 URDF 显示、姿态转换与仿真相关功能。
└── utilities
  ├── livox_ros_driver2        Livox 雷达 ROS2 驱动
  ├── nav2_behavior_tree       Nav2 行为树节点与执行框架
  ├── nav2_map_server          地图服务
  ├── nav2_preview_msgs        Nav2 预览/实验用消息定义
  ├── nav2_recoveries          Nav2 恢复行为（后退/旋转/等待等）
  ├── nmea_navsat_driver       GPS/NMEA 数据解析驱动
  ├── pointcloud_to_laserscan  点云转 2D 
  ├── robot_localization       EKF/UKF 多传感器融合定位
  ├── slam_cartographer        Cartographer
  └── slam_gmapping            GMapping


## diablo_ros2
### diablo_basic

src/diablo_ros2/diablo_basic/
├── diablo_ception      机器人传感器感知模块
│   ├── diablo_body         电量信息+运动状态信息+IMU+电机
├── diablo_common       SDK与通用方法模块
│   ├── diablo_utils        通信协议+crc校验+电机控制协议+串口读写+模拟遥控器发送数据
├── diablo_interaction  控制交互模块
│   ├── diablo_ctrl         获取机器人SDK控制权限
│   ├── diablo_teleop       捕获键盘输入信息
├── diablo_interfaces   自定义消息接口
    ├── ception_msgs        感知
    └── motion_msgs         移动


### diablo_bringup
* [机器人ROS基础驱动模块](./diablo_bringup)


### diablo_convert
* [机器人运动控制消息转换模块](./diablo_convert/)

### diablo_description
* [机器人TF坐标变换模块](./diablo_description/)

### diablo_led
* [机器人氛围灯控制模块](./diablo_led/)

### diablo_mqtt
* [机器人mqtt平台通信模块](./diablo_mqtt/)

### diablo_navigation2
* [机器人2D导航模块](./diablo_navigation2/)
  > navigation2   (Navfn + DWB) 等

### diablo_odom
* [机器人轮式里程计模块](./diablo_odom/)

### diablo_rviz
* [机器人常用可视化配置模块](./diablo_rviz/)

### diablo_slam
* [机器人环境感知模块](./diablo_slam/)
  > gmapping

  > slam_toolbox

  > cartographer

### diablo_visualise
src/diablo_ros2/diablo_visualise/
├── diablo_simpose_trans
├── diablo_simulation



# 快速启动说明---来自苏杰哥
Ctrl + Alt + t新开一个终端，根据提示依次复制如下命令粘贴进终端，按下Enter键执行

## 一、启动整机ROS驱动 （使用后续命令，必须先启动本命令）

1. 建议此时机器人为坐下的状态，然后再运行如下命令
ros2 launch diablo_bringup diablo_bringup.launch.py

使用刚建好的地图map_2024-11-14-161721，完整的命令实例如下
ros2 launch diablo_navigation2 nav2.launch.py use_map:=map_2025-11-22-173958  

ctrl+c guanbi


当一直看到终端输出消息为
[mqtt_receive-3] [INFO] [1732670149.210665412] [ros_to_mqtt_publisher]: Received ROS message to publish to MQTT: BATT 12.247
[mqtt_receive-3] [INFO] [1732670150.209887891] [ros_to_mqtt_publisher]: Received ROS message to publish to MQTT: BATT 12.262
........
则表示正常

2. 导航模式站起
ros2 topic pub /stand std_msgs/msg/String "{data: standup}" --once

3. 导航模式蹲下
ros2 topic pub /stand std_msgs/msg/String "{data: sitdown}" --once

4. 开启探照灯
ros2 topic pub /led std_msgs/msg/String "{data: 0 255 0 0}" --once

5. 关闭探照灯
ros2 topic pub /led std_msgs/msg/String "{data: 0 0 0 0}" --once

## 二、运行2D SLAM算法建立环境地图

首次使用时，请建立一次环境地图，
可以使用的建图算法如下，有gmapping、slam_toolbox、cartographer_2d, 选择其中一个即可

1.Gmapping 建图

ros2 launch diablo_slam gmapping.launch.py 

2.SLAM_TOOLBOX 建图

ros2 launch diablo_slam slam_toolbox.launch.py

3.Cartographer 建图

ros2 launch diablo_slam cartographer_2d.launch.py

## 三、如何查看当前 2D 栅格地图的建立情况

ros2 launch diablo_rviz view_map.launch.py

## 四、保存并 2D 栅格地图

ros2 launch diablo_slam map_save.launch.py 

保存地图时，注意在运行该命令的终端中查看保存地图的名称，比如这里地图文件的名称就是`map_2024-11-14-161721`
[map_saver_cli-1] [INFO] [map_io]: Received a 209 X 236 map @ 0.05 m/pix
[map_saver_cli-1] [INFO] [map_io]: Writing map occupancy data to /home/tianbot/diablo_ws/src/diablo_ros2/diablo_navigation2/maps/map_2024-11-14-161721.pgm
[map_saver_cli-1] [INFO] [map_io]: Writing map metadata to /home/tianbot/diablo_ws/src/diablo_ros2/diablo_navigation2/maps/map_2024-11-14-161721.yaml
[map_saver_cli-1] [INFO] [map_io]: Map saved
[map_saver_cli-1] [INFO] [1731572241.580101996] [map_saver_cli]: Map saved successfully
[map_saver_cli-1] [INFO] [1731572241.580286026] [map_saver_cli]: Destroying
[INFO] [map_saver_cli-1]: process has finished cleanly [pid 483871]

## 五、如何使用刚刚建好的地图进行导航

如果是在云谷二期处导航，可以直接在本机上运行下行命令即可
ros2 launch diablo_navigation2 nav2_xixian.launch.py

ros2 launch diablo_navigation2 nav2.launch.py use_map:=xxxx  #xxx是刚才建立好的地图文件，这里我将xxx替换为map_2024-11-14-161721传入即可

使用刚建好的地图map_2024-11-14-161721，完整的命令实例如下
ros2 launch diablo_navigation2 nav2.launch.py use_map:=map_2025-11-22-173958       /////////sfy05-2

ros2 launch diablo_navigation2 nav2.launch.py use_map:=sfy05

回车运行后，等待5s，导航组件加载完成

## 六、当导航节点正确运行之后，可以在rviz界面中使用2D Pose Estimate工具，鼠标点击后，保持鼠标左键按下选定好箭头方向后再松开，以此给定机器人当前的初始位置和姿态朝向，正确给定后，即可看到地图膨胀层出现

## 七、此时可以开始 2D 导航，使用2D Nav Goal工具，鼠标点击后，保持鼠标左键按下选定好箭头方向后再松开，以给定目标点，此时rviz中会出现一条规划好的全局路径，（如果没有出现，请重新给点后再尝试）

！！！！！！注意使用2D Pose Estimate和2D Nav Goal工具时，不要点击到rviz中的膨胀区域上，可能导致机器人无法正确完成导航任务。
！！！！！！如该机器人在给定目标点后，出现全局路径，但是机器人没有移动，需要检查你的遥控器此时是否处于禁用模式下



# 建图---cartographer_2d

## ros2 launch diablo_slam cartographer_2d.launch.py
启动了三个节点
cartographer_node---官方
cartographer_occupancy_grid_node---官方
rviz2--可视化
### cartographer_node
官方节点
cartographer核心节点
参数配置：
系统框架层：
ROS 与 Cartographer 算法之间的接口
```lua
  map_builder = MAP_BUILDER,
  trajectory_builder = TRAJECTORY_BUILDER,
  ---------------------------------------------------------------------------------------------------------------------------
  map_frame = "map",
  tracking_frame = "livox_frame",
  -- tracking_frame = "base_footprint",
  published_frame = "odom",
  odom_frame = "odom",
  ---------------------------------------------------------------------------------------------------------------------------
  --设置为true，cartographer会发布一个 odom 坐标系；--程序正常运行，使用ros2 run tf2_tools view_frames可以看到map->odom->lidar_link;
  provide_odom_frame = false,-----------------发布里程计
  publish_frame_projected_to_2d = false,------把 3D 的点强行拍扁到 2D 平面上发布
  use_pose_extrapolator = true,---------------惯性推演如果系统卡顿根据刚才的速度和惯性，猜一下跑到哪了***
  use_odometry = true,------------------------使用odom***
  use_nav_sat = false,------------------------使用GPS
  use_landmarks = false,----------------------寻找特定路标
  ----------------------------------------------------------------------------------------------------------------------------
  --订阅的lidar scan数量
  num_laser_scans = 1,------------------------激光雷达个数--------scans
  num_multi_echo_laser_scans = 0,-------------多回波激光雷达个数
  num_subdivisions_per_laser_scan = 1,--------扫描分割数量，为1不分割
  num_point_clouds = 0,-----------------------3D激光雷达数量-----point_clouds
  --------------------------------------------------------------------------------------------------------------------------
  lookup_transform_timeout_sec = 0.2,---------坐标变换等待时间
  submap_publish_period_sec = 0.3,------------子图发送间隔时间
  pose_publish_period_sec = 5e-3,-------------实时位置发送时间    --1/5e-3 = 200hz
  trajectory_publish_period_sec = 30e-3,------轨迹发布时间
  --------------------------------------------------------------------------------------------------------------------------
  rangefinder_sampling_ratio = 1.,------------雷达数据使用比例
  odometry_sampling_ratio = 1.,---------------里程计数据使用比例
  fixed_frame_pose_sampling_ratio = 1.,-------外部定位源采用比例
  imu_sampling_ratio = 1.,--------------------imu比例
  landmarks_sampling_ratio = 1.,--------------特殊点比例
```
算法逻辑层:
以大写字母开头的全局变量,直接控制 SLAM 算法的内部数学模型
```lua
-- map_builder
-- 是否使用2d建图
MAP_BUILDER.use_trajectory_builder_2d = true----------------使用2d建图

-- trajectory_builder_2d
TRAJECTORY_BUILDER_2D.submaps.num_range_data = 35----------每个子图（Submap）在构建完成时插入的激光雷达帧数
TRAJECTORY_BUILDER_2D.min_range = 0.10---------------------激光雷达最小范围
TRAJECTORY_BUILDER_2D.max_range = 30-----------------------激光雷达最大范围
-- 当激光雷达在某方向上没有返回有效数据时，算法认为这个方向上存在"自由空间"的最远距离
TRAJECTORY_BUILDER_2D.missing_data_ray_length = 3.-------- 无效激光数据设置距离为该值
TRAJECTORY_BUILDER_2D.use_imu_data = true------------------使用IMU数据
TRAJECTORY_BUILDER_2D.use_online_correlative_scan_matching = true--在线相关扫描匹配---使用实时回环检测来进行前端的扫描匹配
--尽量小点；如果移动距离或旋转过小, 或者时间过短, 不进行地图的更新
--运动滤波器在角度上的阈值。它决定了机器人旋转角度变化超过多少弧度时，新的一帧激光雷达数据才会被保留并用于构建子图。
---如果这帧激光和上一帧相比，机器人车头只转了不到 0.1 弧度，它就把这帧数据丢掉不用，只有转够了角度，才会“有资格”被塞进小地图
TRAJECTORY_BUILDER_2D.motion_filter.max_angle_radians = math.rad(0.1)

-- pose graph
POSE_GRAPH.constraint_builder.min_score = 0.65----------------------回环匹配阈值（子图拼接时，回到原来位置，高于此值才认为是有效的回环）
POSE_GRAPH.constraint_builder.global_localization_min_score = 0.7---全局重定位阈值（绑架问题）
```
> cartographer扫描匹配算法分类
> online_correlative_scan_matching---在线相关扫描匹配需要手动开启
> 更鲁棒但更消耗算力
> 原理：在较大的搜索空间内进行暴力匹配，找到一个较好的初始位姿估计。
> 鲁棒性非常高。即使里程计很差或机器人运动很快，也不太容易跟丢。
> 计算开销高。需要在平移 (x, y) 和旋转 (θ) 三个维度上进行搜索。
> 
> Ceres 扫描匹配 (Ceres Scan Matching)---始终开启
> 基于较好的初始估计，进行非线性优化，得到最终、最精确的位姿。
> 原理：依赖于初始估计。如果初始位姿差很多，容易陷入局部最优解，导致建图失败。
> 计算量小很多.



### cartographer_occupancy_grid_node
Cartographer内部维护的是一种称为 Submaps（子图） 的概率结构。这种结构虽然对算法优化很友好，但机器人导航插件通常无法直接读取。

该节点的作用就是：

    监听：持续获取 Cartographer 生成的最新子图数据。

    拼接：将这些分散的、高维的子图数据融合并投影成一个 二维占据栅格地图 (Occupancy Grid)。

    发布：通过 /map 话题发布地图数据。

参数设置：
'resolution': 0.05
设定生成的地图分辨率。
地图中每个像素点（Grid Cell）代表现实世界中的 5 厘米。数值越小，地图越精细

## ros2 launch diablo_rviz view_map.launch.py
查看当前 2D 栅格地图的建立情况---rviz


## ros2 launch diablo_slam map_save.launch.py 
保存并 2D 栅格地图
启动`nav2_map_server`包下的`map_saver_cli`节点---官方节点

# 导航---官方导航
存在bug：map->odom没有找到-----解决：在rviz当中给出初始位置姿态
## ros2 launch diablo_navigation2 nav2.launch.py use_map:=map_2025-11-22-173958 
启动了一个launch文件和一个rviz节点
bringup_launch.py---官方
rviz2

### bringup_launch.py（humble/nav2_bringup/launch/bringup_launch.py）
1. 使用下面的代码加载参数
```python
    param_dir = LaunchConfiguration(
        'params_file',
        default = [nav2_dir,'/params','/diablo_nav2.yaml']
    )
```
2. 节点
 - nav2_container

3. launch文件
 - slam_launch.py
 - localization_launch.py
 - navigation_launch.py

4. 关键节点
/map_server
/amcl
/planner_server
/controller_server
/bt_navigator
/waypoint_follower

/lifecycle_manager



5. 关键参数（参数文件为dianlo_nav2.yaml）
--- 节点参数 ----------------------------------------
map_server:

amcl:
amcl_map_client:地图获取辅助节点
amcl_rclcpp_node:底层通信辅助节点


planner_server:
planner_server_rclcpp_node:底层通信辅助节点

controller_server:
controller_server_rclcpp_node:底层通信辅助节点


bt_navigator:
bt_navigator_rclcpp_node:底层通信辅助节点


waypoint_follower:

--- 其他参数 -------------------------------------------------
local_costmap:
局部代价地图

global_costmap:
全局代价地图

map_saver:
保存地图

recoveries_server:
导航失败时执行恢复操作

robot_state_publisher:
发布tf



