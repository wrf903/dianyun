# Leo Rover 果园仿真工作空间

基于 ROS 2 Jazzy + Gazebo Sim 8 的 Leo Rover 果园地形扫描仿真系统。机器人在 tile collision 近似地形上自动行驶，64 线 GPU LiDAR 扫描原始 mesh，点云经累积、优化后可重建三维果园地形 mesh。

## 项目结构

```
turtlebot4_ws/
├── src/
│   ├── auto_drive/              # 自动驾驶节点（弓字形扫描、Pure Pursuit、坡道恢复）
│   ├── leo_rover_description/   # 机器人 URDF、launch 文件
│   └── orchard_sim/             # 仿真世界、地形模型、点云处理节点
├── scripts/                     # 快速启动脚本
├── install_jazzy_deps.sh        # 全量依赖安装脚本
└── venv/                        # Python 虚拟环境（open3d / trimesh，由脚本生成）
```

---

## 一、迁移到新电脑的环境配置

### 0. 设置工作空间路径变量

**将压缩包解压到你的目标位置后，先设置路径变量。** 后续所有命令均使用该变量，无需手动替换路径。

```bash
# ★ 改为你自己的实际路径 ★
export WS=~/your/path/to/turtlebot4_ws

# 写入 ~/.bashrc 使其永久生效（推荐）
echo "export WS=~/your/path/to/turtlebot4_ws" >> ~/.bashrc
source ~/.bashrc
```

### 1. 操作系统要求

- Ubuntu 24.04 LTS（Noble）
- 已安装显卡驱动（软渲染模式下无要求）

### 2. 安装 ROS 2 Jazzy

```bash
sudo apt update && sudo apt install -y software-properties-common curl
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
  http://packages.ros.org/ros2/ubuntu noble main" \
  | sudo tee /etc/apt/sources.list.d/ros2.list
sudo apt update
sudo apt install -y ros-jazzy-desktop
```

### 3. 一键安装所有运行时依赖

脚本会自动安装 Gazebo Harmonic、ROS 桥接包、tf2、cv_bridge、sensor_msgs_py、rviz2 以及 open3d / trimesh 虚拟环境：

```bash
bash "$WS/install_jazzy_deps.sh" "$WS"
```

脚本执行内容：
| 步骤 | 内容 |
|------|------|
| Gazebo | `gz-harmonic` |
| ROS 桥接 | `ros-gz`、`ros-gz-bridge`、`ros-gz-sim` |
| 机器人工具 | `robot-state-publisher`、`xacro`、`rviz2` |
| TF / 传感器 | `tf2-ros`、`tf2-sensor-msgs`、`sensor-msgs-py` |
| 视觉 | `cv-bridge`、`vision-opencv`、`python3-opencv`、`python3-numpy` |
| Python venv | `open3d`、`trimesh`（安装到 `$WS/venv/`） |

### 4. 初始化 rosdep

```bash
sudo rosdep init   # 已初始化过则跳过此行
rosdep update
rosdep install --from-paths "$WS/src" --ignore-src -r -y
```

### 5. 配置 bash 环境（推荐）

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 二、编译

### 首次完整编译

```bash
source /opt/ros/jazzy/setup.bash
cd "$WS"

# colcon 会自动创建 build/、install/、log/ 目录，无需手动创建
colcon build --symlink-install

source "$WS/install/setup.bash"
```

> `--symlink-install` 使 Python 源文件修改后无需重新编译即时生效。

### 日常增量编译（仅本项目三个包）

```bash
cd "$WS"
colcon build --packages-select auto_drive leo_rover_description orchard_sim
source "$WS/install/setup.bash"
```

---

## 三、仿真运行

**每次新开终端都需要先 source：**

```bash
source /opt/ros/jazzy/setup.bash
source "$WS/install/setup.bash"
```

### 方式一：快速启动脚本（推荐）

脚本内已处理好 source 和 PYTHONPATH，直接运行即可：

```bash
# 仅启动仿真（Gazebo + RViz，不自动驾驶）
bash "$WS/scripts/start_sim.sh"

# 启动仿真 + 自动弓字形扫描驾驶
bash "$WS/scripts/start_autodrive.sh"
```

> **注意**：如果你的工作空间路径不是 `~/workspace1/turtlebot4_ws`，需要编辑两个脚本，将其中的路径改为你的 `$WS`：
> ```bash
> sed -i "s|~/workspace1/turtlebot4_ws|$WS|g" "$WS/scripts/start_sim.sh" "$WS/scripts/start_autodrive.sh"
> ```

### 方式二：手动 launch

```bash
# 仅仿真环境
ros2 launch leo_rover_description orchard_sim.launch.py

# 仿真 + 自动驾驶
ros2 launch leo_rover_description orchard_sim.launch.py launch_drive:=true

# 无头模式（适合远程 / 服务器）
ros2 launch leo_rover_description orchard_sim.launch.py launch_drive:=true gui:=false rviz:=false
```

### Launch 参数说明

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `launch_drive` | `false` | 是否启动自动驾驶节点 |
| `gui` | `true` | 是否启动 Gazebo GUI |
| `rviz` | `true` | 是否启动 RViz2 |

---

## 四、点云处理与 Mesh 重建

仿真运行后，点云数据流：

```
/livox/points  →  pointcloud_accumulator  →  /cloud_original
                        ↓ 调用服务
               /pointcloud_optimizer/optimize  →  优化点云
                        ↓ 调用服务
               /pointcloud_to_mesh/reconstruct  →  RViz mesh marker
```

手动触发优化与重建：

```bash
# 触发点云优化（Voxel 滤波 + 统计离群点剔除）
ros2 service call /pointcloud_optimizer/optimize std_srvs/srv/Trigger {}

# 触发 Poisson mesh 重建
ros2 service call /pointcloud_to_mesh/reconstruct std_srvs/srv/Trigger {}
```

---

## 五、地形配置

当前默认地形：`terrain_alpha2_h15`（20×20 m，中等复杂度，高差 15 cm）。

可用地形（位于 `src/orchard_sim/models/`）：

| 名称 | 复杂度 (alpha) | 高差 | 说明 |
|------|---------------|------|------|
| `terrain_alpha2_h8` | 2 | 8 cm | 平缓 |
| `terrain_alpha2_h15` | 2 | 15 cm | 默认 |
| `terrain_alpha2_h25` | 2 | 25 cm | 坡度大 |
| `terrain_alpha10_h15` | 10 | 15 cm | 密集起伏 |
| `*_noise` 变体 | — | — | 加入随机突起噪声 |

切换地形：修改 `src/orchard_sim/worlds/orchard_world.sdf` 中的模型引用，重新编译 orchard_sim。

---

## 六、常见问题

**Gazebo 报 `[Err] [MeshManager.cc] Mesh collision not supported`**

当前已改用平滑 tile collision 物理近似，该报错不影响运行，LiDAR 仍扫描原始 mesh visual。

**小车无法移动 / 卡在原地**

检查 spawn 高度（`orchard_sim.launch.py` 中 `-z 1.50`）是否高于地形中心高度。调整 `TILES` 或 `SMOOTH_SIGMA_PX` 参数使地形更平滑。

**`ModuleNotFoundError: No module named 'open3d'`**

手动补充 PYTHONPATH（Python 版本号按实际调整）：

```bash
export PYTHONPATH="$WS/venv/lib/python3.12/site-packages:$PYTHONPATH"
```

**RViz 显示黑屏 / OpenGL 错误**

```bash
export LIBGL_ALWAYS_SOFTWARE=1
export GZ_SIM_RENDERING_BACKEND=ogre2
```

以上变量已在 launch 文件中预设，单独运行 RViz 时手动 export。

**小车向前走但实际后退**

在 `orchard_sim.launch.py` 的 effort_drive_node 参数中翻转符号：

```python
'left_effort_sign': -1.0,
'right_effort_sign': -1.0,
```

---

## 七、关键日志确认

仿真正常运行时应看到以下日志：

```
# 驾驶节点就绪
[auto_drive_node] Mesh scan route loaded, N waypoints
[auto_drive_node] Pure Pursuit tracking started

# 坡道恢复（遇坡时触发）
Recovery command phase=engine_boost: ...
Work-area guard yielding to traction recovery: ...

# 点云处理
[pointcloud_accumulator] Accumulated M points → /cloud_original
[pointcloud_optimizer] Optimized: M → K points
```
