# ros2_snake_control_msgs

ROS 2 messages for controlling and monitoring the MINOTAUR snake robot. They are used by the robot control stack (`state_controller`, `motor_control`, `logging`, `motor_control_py`), the Unity simulation (`Minotaur_Unity_Simulation`, via ROS–TCP-Connector) and the MINOTAUR sandbox.

Tested with ROS 2 Jazzy (Ubuntu 24.04).

## Contents

- [Build](#build)
- [Overview](#overview)
- [Topics](#topics)
- [Messages](#messages)
- [Services](#services)
- [Constants](#constants)
- [Using the messages](#using-the-messages)
- [Maintainer](#maintainer)

## Build

```bash
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/LTU-RAI/ros2_snake_control_msgs.git
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --packages-select ros2_snake_control_msgs
source install/setup.bash
ros2 interface list | grep ros2_snake_control_msgs     # check
```

Dependencies: `geometry_msgs`, `builtin_interfaces`, `rosidl_default_generators`.

**Unity:** the C# classes under `Assets/RosMessages/` must be generated from this package, so that their ROS names start with `ros2_snake_control_msgs/` (not an older package name). Otherwise the ROS–TCP endpoint cannot resolve them.

## Overview

| Message | Purpose | Topic |
|---|---|---|
| `ControlSpeedArray` | Speed commands to all actuators + drill speed | `control_signals` |
| `MotorControlSpeed` | One speed command (element of `ControlSpeedArray`) | – |
| `ActuatorStatusArray` | State of all actuators (displacement, speed, load) | `actuator_status` |
| `ActuatorStatus` | State of one actuator (element of `ActuatorStatusArray`) | – |
| `ModuleInertialMeasurementArray` | Pose and twist of every robot module | `module_imu` |
| `ModuleInertialMeasurement` | Pose and twist of one module (element of the array) | – |
| `ForceSensorArray` | Readings of all force sensors | not yet used in the control stack |
| `ForceSensor` | One force reading (element of `ForceSensorArray`) | – |

## Topics

| Topic | Type | Published by | Subscribed by |
|---|---|---|---|
| `control_signals` | `ControlSpeedArray` | `state_controller` | `motor_control` (real robot) / Unity (simulation), `dummy_motors`, `logging` |
| `actuator_status` | `ActuatorStatusArray` | `motor_control` (real robot) / Unity (simulation), `dummy_motors` | `state_controller`, `logging` |
| `module_imu` | `ModuleInertialMeasurementArray` | Unity (simulation) | `state_controller`, `logging`, `minotaur.unity.plotter.py`, sandbox |

The control loop: `state_controller` reads `actuator_status` and `module_imu`, and publishes `control_signals`; the motors (or Unity) execute them and report back on `actuator_status`.

## Messages

### Commands

**`MotorControlSpeed`**

| Field | Type | Unit | Description |
|---|---|---|---|
| `speed` | float64 | RPM | Speed command |
| `id` | int32 | – | Actuator id (matches `ActuatorStatus.id`) |

**`ControlSpeedArray`**

| Field | Type | Unit | Description |
|---|---|---|---|
| `ref_speed` | `MotorControlSpeed[]` | – | One command per actuator |
| `drill_speed` | float64 | RPM | Drill speed command |

### Actuator state

**`ActuatorStatus`**

| Field | Type | Unit | Description |
|---|---|---|---|
| `id` | int32 | – | Actuator id |
| `type` | int32 | – | Actuator type, see [constants](#actuatorstatus-type) |
| `motor_position` | int32 | – | Where the motor is mounted on the module, see [constants](#actuatorstatus-motor_position) |
| `displacement` | float64 | mm or deg | Displacement of the joint: mm for prismatic joints, deg for revolute joints |
| `speed` | float64 | RPM | Speed |
| `load` | float64 | Nm | Load |

**`ActuatorStatusArray`**

| Field | Type | Description |
|---|---|---|
| `actuators` | `ActuatorStatus[]` | One entry per actuator |

### Module pose

**`ModuleInertialMeasurement`**

| Field | Type | Description |
|---|---|---|
| `type` | int32 | Module, see [constants](#moduleinertialmeasurement-type) |
| `pose` | `geometry_msgs/Pose` | Position [m] and orientation (quaternion) of the module |
| `twist` | `geometry_msgs/Twist` | Linear [m/s] and angular [rad/s] velocity of the module, in the world frame |

**`ModuleInertialMeasurementArray`**

| Field | Type | Description |
|---|---|---|
| `modules` | `ModuleInertialMeasurement[]` | One entry per module |

Notes from use in the simulation:
- In Unity, `pose` is the module's pose in the world frame (ROS FLU convention via ROS–TCP-Connector).
- STM, DPM and EHM are rigidly connected, so they report the same angular velocity. Their readings refer to the base of the drilling module, not the drill tip.
- The drill tip can be estimated from EHM and DPM positions: tip = EHM + 0.115 m × unit(EHM − DPM) (checked in simulation to ~1 cm).

### Force sensors

**`ForceSensor`**

| Field | Type | Unit | Description |
|---|---|---|---|
| `type` | int32 | – | Which anchoring module, see [constants](#forcesensor) |
| `position` | int32 | – | Pad position: LEFT / RIGHT / TOP |
| `direction` | int32 | – | Force axis: X / Y / Z |
| `force` | float32 | N | Measured force |

**`ForceSensorArray`**

| Field | Type | Description |
|---|---|---|
| `sensors` | `ForceSensor[]` | One entry per sensor axis |

## Services

`TrajectoryTracking` (service `trajectory_tracking`) is in development: the client (steering controller) sends the robot pose and receives the desired heading in the robot frame; the sandbox provides the server. Its definition will be added here once it is pushed.

## Constants

### `ActuatorStatus` type

| Name | Value |
|---|---|
| `PAD_BAM` | 0 |
| `PAD_FAM` | 1 |
| `PUSHER_BPM` | 2 |
| `PUSHER_DPM` | 3 |
| `DRILL` | 4 |
| `NON_CONTROLLED` | 5 |
| `STEERING` | 6 |
| `AUGER_PIPE` | 7 |

### `ActuatorStatus` motor_position

| Name | Value |
|---|---|
| `LEFT` | 10 |
| `RIGHT` | 11 |
| `TOP` | 12 |
| `NONE` | 13 |

### `ModuleInertialMeasurement` type

| Name | Value | Module |
|---|---|---|
| `BAM` | 0 | Back Anchoring Module |
| `BPM` | 1 | Body Propulsion Module |
| `FAM` | 2 | Front Anchoring Module |
| `DPM` | 3 | Drill Propulsion Module |
| `EHM` | 4 | Excavation Head Module; front-most module |
| `STM` | 5 | Steering Module |
| `SSM` | 6 | Sensing Module |

### `ForceSensor`

| Field | Name | Value |
|---|---|---|
| `type` | `PAD_BAM` / `PAD_FAM` | 0 / 1 |
| `position` | `LEFT` / `RIGHT` / `TOP` | 10 / 11 / 12 |
| `direction` | `X` / `Y` / `Z` | 20 / 21 / 22 |

### C++ header `include/motor_types.hpp`

`motorType` (`BAM_PAD` 0, `FAM_PAD` 1, `PUSHER_BPM` 2, `PUSHER_DPM` 3, `DRILL` 4, `AUGER_PIPE` 7) and `motorPos` (`LEFT` 10, `RIGHT` 11, `TOP` 12, `NONE` 13, used for `ActuatorStatus.motor_position`), matching the values above.

```cpp
#include <ros2_snake_control_msgs/motor_types.hpp>
```

## Using the messages

**Echo the module poses**
```bash
ros2 topic echo /module_imu
```

**Python**
```python
from ros2_snake_control_msgs.msg import ModuleInertialMeasurementArray, ModuleInertialMeasurement

def on_imu(msg: ModuleInertialMeasurementArray):
    for m in msg.modules:
        if m.type == ModuleInertialMeasurement.EHM:
            p = m.pose.position
            print(f"EHM at {p.x:.3f} {p.y:.3f} {p.z:.3f} m")

node.create_subscription(ModuleInertialMeasurementArray, "module_imu", on_imu, 10)
```

**C++**
```cpp
#include <ros2_snake_control_msgs/msg/control_speed_array.hpp>
auto pub = node->create_publisher<ros2_snake_control_msgs::msg::ControlSpeedArray>("control_signals", 10);
```

## Maintainer

Lina van Brügge (lina.van.brugge@ltu.se), Luleå University of Technology.
