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

## Getting started: run the simulation

Start Gazebo with the RB-1 and all controllers:

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch rb1_ros2_description rb1_ros2_xacro.launch.py
```

Gazebo opens an empty world with the RB-1. If Gazebo does not start properly on the first try, stop it with `Ctrl+C` and launch again.

## Controller activation

The launch file loads and activates the controllers automatically, in this order: `joint_state_broadcaster` → `rb1_base_controller` → `elevator_controller`.

In a new terminal, check that all three are `active`:

```bash
source ~/ros2_ws/install/setup.bash
ros2 control list_controllers
```

Expected output:

```text
elevator_controller     forward_command_controller/ForwardCommandController  active
rb1_base_controller     diff_drive_controller/DiffDriveController            active
joint_state_broadcaster joint_state_broadcaster/JointStateBroadcaster        active
```

Check the hardware interfaces. The wheel velocities and the elevator position must be `[claimed]`:

```bash
ros2 control list_hardware_interfaces
```

If the elevator controller is not active, activate it manually:

```bash
ros2 control set_controller_state elevator_controller active
```

If it is not loaded at all (not listed), load and activate it in one step:

```bash
ros2 control load_controller --set-state active elevator_controller
```

The same commands work for `rb1_base_controller` and `joint_state_broadcaster`.

## Moving the robot

The differential drive controller listens on `/rb1_base_controller/cmd_vel` (`geometry_msgs/msg/TwistStamped`).

Drive in a circle (forward 0.2 m/s while turning left 0.2 rad/s). Stop with `Ctrl+C`; the robot stops after 0.5 s without commands:

```bash
ros2 topic pub --rate 10 /rb1_base_controller/cmd_vel geometry_msgs/msg/TwistStamped "{twist: {linear: {x: 0.2}, angular: {z: 0.2}}}"
```

Or drive with the keyboard (`i` forward, `,` backward, `j`/`l` turn, `k` stop):

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -p stamped:=true -r cmd_vel:=/rb1_base_controller/cmd_vel
```

## Moving the lifting unit (elevator)

The elevator controller listens on `/elevator_controller/commands` (`std_msgs/msg/Float64MultiArray`). The value is the platform height in meters, from `0.0` (down) to `0.034` (up). The elevator starts at `0.01`.

Move the elevator **up**:

```bash
ros2 topic pub --once /elevator_controller/commands std_msgs/msg/Float64MultiArray "{data: [0.034]}"
```

Move the elevator **down**:

```bash
ros2 topic pub --once /elevator_controller/commands std_msgs/msg/Float64MultiArray "{data: [0.0]}"
```

The platform on top of the robot rises or lowers by 3.4 cm and stays there. To see its position, look at `robot_elevator_platform_joint` in:

```bash
ros2 topic echo /joint_states --once
```


## Disclaimer

This package only modifies/adapts files from these repositories/packages:

- [RobotnikAutomation/rb1_base_sim](https://github.com/RobotnikAutomation/rb1_base_sim), licensed under the BSD 2-Clause "Simplified" License
- [RobotnikAutomation/rb1_base_common/rb1_base_description](https://github.com/RobotnikAutomation/rb1_base_common/tree/melodic-devel/rb1_base_description), licensed under the BSD License
- [RobotnikAutomation/robotnik_sensors](https://github.com/RobotnikAutomation/robotnik_sensors), licensed under the BSD License