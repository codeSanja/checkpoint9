# rb1_ros2_description

ROS 2 description package for Robotnik's **RB-1** mobile base, simulated in **Gazebo Sim (Harmonic)** and controlled with **ROS 2 Control**.

With this package you can:

- spawn the RB-1 in an empty Gazebo world,
- drive the robot with a **differential drive controller** (`rb1_base_controller`),
- move the robot's **lifting unit (elevator)** up and down with a **forward command controller** (`elevator_controller`).

All controllers run through `gz_ros2_control`, so the same controller setup can later be used on the real robot by changing only the hardware plugin.

## Prerequisites

- Ubuntu 24.04 with **ROS 2 Jazzy**
- **Gazebo Sim Harmonic**
- ROS 2 packages:

```bash
sudo apt install ros-jazzy-ros-gz ros-jazzy-gz-ros2-control ros-jazzy-ros2-control ros-jazzy-ros2-controllers ros-jazzy-xacro ros-jazzy-teleop-twist-keyboard
```

## Installation

Clone the repository into your workspace. It contains two packages: `rb1_ros2_description` and `robotnik_sensors` (sensor models used by the robot).

```bash
cd ~/ros2_ws/src
git clone https://github.com/codeSanja/checkpoint9.git
```

Build and source the workspace:

```bash
cd ~/ros2_ws && colcon build && source install/setup.bash
```

## Disclaimer

This package only modifies/adapts files from these repositories/packages:

- [RobotnikAutomation/rb1_base_sim](https://github.com/RobotnikAutomation/rb1_base_sim), licensed under the BSD 2-Clause "Simplified" License
- [RobotnikAutomation/rb1_base_common/rb1_base_description](https://github.com/RobotnikAutomation/rb1_base_common/tree/melodic-devel/rb1_base_description), licensed under the BSD License
- [RobotnikAutomation/robotnik_sensors](https://github.com/RobotnikAutomation/robotnik_sensors), licensed under the BSD License