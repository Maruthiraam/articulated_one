<div align="center">

# ⚙️ ARTICULATED ONE · MARK ZERO

**Iron Man-inspired robotics development | ROS 2 robot description scaffold**

![ROS 2](https://img.shields.io/badge/ROS%202-A51C30?style=for-the-badge) ![Xacro](https://img.shields.io/badge/Xacro-B8860B?style=for-the-badge) ![CMake](https://img.shields.io/badge/CMake-31363F?style=for-the-badge)

</div>

---

## Mission briefing

Every powered suit starts with a blueprint. **Articulated One** is the first stage of a ROS 2 robot model: a clean package that can grow into an articulated robot. Rather than claim a working arm, this repository establishes the robot description and launch infrastructure.

Based on the [my_bot ROS 2 package template](https://github.com/joshnewans/my_bot). See the repository’s Apache-2.0 license.

## System architecture

```mermaid
flowchart LR
    A["Xacro blueprint<br/>robot.urdf.xacro"] --> B["ROS 2 launch<br/>rsp.launch.py"]
    B --> C["Expanded URDF<br/>robot_description"]
    C --> D["robot_state_publisher"]
    D -. "When joints and visuals are added" .-> E["TF / RViz visualization"]
    classDef blueprint fill:#5b161d,stroke:#ef6262,color:#fff
    classDef core fill:#624b16,stroke:#efc65b,color:#fff
    classDef future fill:#252b34,stroke:#8999aa,color:#fff
    class A,B blueprint
    class C,D core
    class E future
```
## The Mark Zero systems

| Module | Function | Status |
| --- | --- | --- |
| Xacro model | Defines the robot's base link | Implemented |
| ROS launch | Expands Xacro and starts the state publisher | Implemented |
| CMake package | Installs description, configuration, launch and worlds | Implemented |
| Articulated joints, geometry and controllers | Future robot model | Not implemented |
| Gazebo simulation | World integration and robot spawning | Not implemented |

## Activate the development environment

On Ubuntu with ROS 2 Humble installed:

```bash
source /opt/ros/humble/setup.bash
sudo apt install ros-humble-xacro ros-humble-robot-state-publisher
mkdir -p ~/articulated_ws/src
cd ~/articulated_ws/src
git clone https://github.com/Maruthiraam/articulated_one.git
cd ..
colcon build --symlink-install
source install/setup.bash
ros2 launch articulated_one rsp.launch.py
```
A second terminal can inspect the node and parameter after sourcing ROS and the workspace:

```bash
ros2 node list
ros2 param get /robot_state_publisher robot_description
```
The package currently defines only a base link; there is no visible articulated mechanism or joint motion yet. The launch file defaults to wall-clock time; simulation time can be enabled via its launch argument when integrating a simulator.

## Blueprint archive

```text
articulated_one/
├── description/robot.urdf.xacro
├── launch/rsp.launch.py
├── config/
├── worlds/
├── CMakeLists.txt
└── package.xml
```
## Next upgrades

- Add links, visual geometry, inertial properties and joint limits.
- Add joint state publication and RViz configuration.
- Integrate a simulator and controllers.
- Declare runtime dependencies and complete package metadata before distribution.

---

<div align="center">

**Built by [Hare Shri Raam N.](https://github.com/Maruthiraam)** · CSE · Robotics enthusiast

*Marvel-inspired presentation · independent student engineering project.*

</div>

