Please provide us ROSCon UK [feedback here](https://forms.gle/1QM9HWDUekFCRc7b7)

# ROSCon 2025 ros2_control Workshop

## Docker

### Prerequisite
1. Install [docker compose](https://docs.docker.com/compose/install/linux/#install-using-the-repository).

### Docker Pull
1. Clone this repo and navigate to the directory `<path of cloned repo>/zenoh_host`

1. Get the latest container build with `docker compose pull`

#### If pulling fails, build
1. Build the Docker image with: `docker compose build`

It is possible you cannot pull due to network access or using an architecture for which there is no build available online.

### Docker Run
1. To run applications that have a GUI inside Docker (i.e. Rviz or Plotjuggler) we have to allow access to the screen by running: `xhost +` on the host PC once per machine startup.

2. To start the container run:
```bash
cd <path of cloned repo>/zenoh_host
xhost + && docker compose up -d
```

3. To open an interactive shell to the running container run: `docker exec -it ros2_control_roscon25 bash`

Handy alias to add to the `.bashrc`:
```bash
echo 'alias rc="docker exec -it ros2_control_roscon25 bash"' >> ~/.bashrc
```

4. To verify you have the container up at any time, you can run `docker ps`, you should see something similar:
```bash
CONTAINER ID   IMAGE                                                     COMMAND                  CREATED        STATUS        PORTS     NAMES
47852bf550b2   ghcr.io/ros-controls/roscon2025_control_workshop:latest   "/ros_entrypoint.sh …"   1 hours ago   Up 1 hours             ros2_control_roscon25
```

## Task 1: Mock Hardware & Introspection


1. Once in the container, let's start the zenoh daemon: `z`. This is also an alias, don't worry.

2. Open a new terminal, `rc`, then in the new shell inside the container, run the launch file below. This will bring up `rviz` with a simulated robot in there.
```bash
ros2 launch wbot_bringup wbot.launch.xml
```

3. Open a new terminal, `rc`, let's open `rqt_graph` & inspect the results. Close `rqt_graph` but keep the terminal open.

4. Make sure `rviz` is visible, let's teleop this bot:
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -p stamped:=true
```

5. Let's try the CLI tools too! Close the teleop tool and let's run a few commands
```bash
ros2 control list_controllers
ros2 control list_controller_types
ros2 control list_hardware_components -v
ros2 control list_hardware_interfaces
```

6. Close all terminals.

## Task 2: ESP32 bringup & Introspection

1. Take your ESP32 and plug a data-capable USB-C cable into the port labeled "COM" (see on the back).
2. Verify that the device shows up on your laptop. Open a new terminal and run `ls /dev/ttyACM*` or `ls /dev/ttyUSB*`. We have an alias in the container expecting `/dev/ttyACM0` but we can override it.
3. Go to the container now, `rc`, and `z` should start up the zenoh daemon with serial device support.
In case you have a different device path than `/dev/ttyACM0`, override it by running
```bash
echo "alias z='ZENOH_CONFIG_OVERRIDE=\"listen/endpoints=[\\\"tcp/[::]:7447\\\",\\\"serial//dev/YOUR_DEVICE_PATH#baudrate=460800\\\"]\" ros2 run rmw_zenoh_cpp rmw_zenohd'" >> /root/.bashrc
```
Now you can `source ~/.bashrc` and `z` should work fine. Since we won't take the container down, your setup should be fine for the rest of the day.
4. Let's inspect what we have running at the moment.
```bash
ros2 topic list
ros2 topic echo /picoros/joint_states --once
ros2 topic hz /picoros/joint_states
ros2 topic pub /picoros/joint_commands sensor_msgs/msg/JointState  '{name: ["wbot_wheel_left_joint", "wbot_wheel_right_joint", "dummy"], velocity: [1.0, 0.0, 0.0]}'
```

## Task 3: Hardware & Introspection

1. New terminal, `rc`, `z`
2. New terminal, `rc`,
```bash
ros2 launch wbot_bringup wbot.launch.xml mock_hardware:=false
```
Now let's introspect some more:

3. Let's inspect again. New terminal, `rc`.
```bash
rqt_graph
ros2 topic list
ros2 topic hz /joint_states
ros2 topic hz /picoros/joint_states
ros2 topic echo /joint_states
ros2 topic echo /picoros/joint_states
ros2 control list_controllers
ros2 control list_controller_types
ros2 control list_hardware_components -v
ros2 control list_hardware_interfaces
```

4. Let's drive it!
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -p stamped:=true
```
Note how now you have some lag and the ESP32 board is firing off different colours based on the direction of driving!

<img src="docs/esp32-led.gif">

At this stage, you are using a robot implementation running on the embedded board, controlled via your laptop. If you add wheels, you could drive it around now!

## Task 4: Let's look at the code of the hardware component & implement a limiter

[Let's review a PR implementing a limiter](https://github.com/ros-controls/topic_based_hardware_interfaces/pull/30)!
Good thing we already have this locally, let's test it!

1. New terminal, `rc`,
```bash
ros2 launch wbot_bringup wbot.launch.xml mock_hardware:=false enable_command_limiting:=true
```
2. Let's take a look at the ros2_control tag to remind ourselves of the configuration: `rc`,
```bash
cat src/wbot_description/urdf/wbot.ros2_control.xacro
```
3. Let's observe what happens when we drive the bot forward and backward now! New terminal, `rc`,
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -p stamped:=true
```
4. The ESP32 LEDs also act weirdly when driving forward. Why is that?

Things to note:
* We added a new parameter to the hardware component
* We accessed elements of the hardware component configuration defined in the `<ros2_control>` tag.
* A call to `std::clamp` implements a simple limiter for commands sent down to the robot

<img src="docs/wbot_limited.gif">

## Task 5: Advanced introspection with pal_statistics

The code from the previous PR still applies.
[Let's review a PR implementing a limiter](https://github.com/ros-controls/topic_based_hardware_interfaces/pull/31)!
We'll reuse the limiting code for this task.

1. New terminal, `rc`,
```bash
ros2 launch wbot_bringup wbot.launch.xml mock_hardware:=false enable_command_limiting:=true
```
2. New terminal, `rc`,
```bash
ros2 topic echo /controller_manager/introspection_data/full
```
Look for `wbot_base_control.nonlimited` and `wbot_base_control.limited` and observe how they change as you drive around.

3. New terminal, `rc`,
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -p stamped:=true
```

Things to note:
* We introduced new vectors to store non-limited and limited commands.
* We added an `on_configure()` method to the hardware component as this is the recommended place to call the introspection REGISTER macro and registered the new vectors in there.

This is obviously a toy example. The intended use-case for such introspection is to provide visibility into multi-step, complex computations, controller behaviour, hardware component internals, etc. Introspection-registered values could be anything that can be converted to a C++ double and are published at the rate of the `controller_manager` which is 100Hz for this workshop.

For convenience, here is a plot of the values before and after limiting. The non-limited values are what the `diff_drive_controller` produce and while the limited numbers are what our hardware component outputs to the ESP32 board.

<img src="docs/wbot_limited_introspection.gif">

## Task 6: Mixing mock and real hardware

Lets say we want to develop against our mobile base hardware but do not have access to a physical manipulator.
ros2_control makes this easy by allowing developers to choose which hardware instance is run per device at launch time.
For example you can see in [wbot_manipulator_macro.xacro](../zenoh_host/wbot_bringup/launch/wbot_manipulator.launch.xml#L25) I have hard coded the arm to always use mock hardware regardless of the xacro parameter `mock_hardware`.
This allows me to switch between simulating the diff drive base with mock or real hardware.

1. New terminal, `rc`, Launch the wbot_bringup with the `mock_hardware` argument set to `false`
```bash
ros2 launch wbot_bringup wbot_manipulator.launch.xml mock_hardware:=false
```
2. List the hardware components information: new terminal, `rc`,
```bash
ros2 control list_hardware_components
```

Where you can see `wbot_base_control` is now running the `JointStateTopicSystem` plugin to communicate with the embedded device.
```bash
Hardware Component 1
    name: wbot_arm_piper_control
    type: system
    plugin name: mock_components/GenericSystem
    state: id=3 label=active
    read/write rate: 100 Hz
    is_async: False
    command interfaces
        wbot_arm_joint_1/position [available] [claimed]
        wbot_arm_joint_2/position [available] [claimed]
        wbot_arm_joint_3/position [available] [claimed]
        wbot_arm_joint_4/position [available] [claimed]
        wbot_arm_joint_5/position [available] [claimed]
        wbot_arm_joint_6/position [available] [claimed]
        wbot_arm_gripper_joint/position [available] [claimed]
Hardware Component 2
    name: wbot_base_control
    type: system
    plugin name: joint_state_topic_hardware_interface/JointStateTopicSystem
    state: id=3 label=active
    read/write rate: 100 Hz
    is_async: False
    command interfaces
        wbot_wheel_left_joint/velocity [available] [claimed]
        wbot_wheel_right_joint/velocity [available] [claimed]
```

### Moving the robot
Now that we are running the base against it's "real" hardware interface and the arm is running the generic mock system we can ask them to move around and entire system should operate as if hardware were available to command and move.

### DiffDriveController
To drive the base around start a twist publisher that send commands to the `DiffDriveController` which calculates wheel velocity commands and sends them to the ESP embedded hardware.
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -p stamped:=true
```
It moves just as it did before, data goes through to the ESP32 board and state information comes back.

<img src="mobile_manipulator/wbot_teleop.gif">

### JointTrajectoryController
The `JointTrajectoryController` offers 2 different interfaces to move its joints.
There is an action interface where it takes [FollowJointTrajectory](https://github.com/ros-controls/control_msgs/blob/master/control_msgs/action/FollowJointTrajectory.action) action requests. (This is what MoveIt is configured to use by default)
```bash
ros2 action info /joint_trajectory_controller/follow_joint_trajectory
# Action: /joint_trajectory_controller/follow_joint_trajectory
# Action servers: 1
#     /joint_trajectory_controller
```
Or there is a topic command interface
```bash
ros2 topic info -v /joint_trajectory_controller/joint_trajectory
# Type: trajectory_msgs/msg/JointTrajectory
#
# Subscription count: 1
#
# Node name: joint_trajectory_controller
# Topic type: trajectory_msgs/msg/JointTrajectory

```

To test the topic interface lets send the arm to a different pose and give it a few seconds to get there.
```bash
ros2 topic pub /joint_trajectory_controller/joint_trajectory trajectory_msgs/JointTrajectory "{
  joint_names: [wbot_arm_joint_1, wbot_arm_joint_2, wbot_arm_joint_3, wbot_arm_joint_4, wbot_arm_joint_5, wbot_arm_joint_6, ],
  points: [
    { positions: [0.0, 0.85, -0.75, 0.0, 0.5, 0.0], time_from_start: { sec: 2 } },
  ]
}" -1
```

and back home
```bash
ros2 topic pub /joint_trajectory_controller/joint_trajectory trajectory_msgs/JointTrajectory "{
  joint_names: [wbot_arm_joint_1, wbot_arm_joint_2, wbot_arm_joint_3, wbot_arm_joint_4, wbot_arm_joint_5, wbot_arm_joint_6, ],
  points: [
    { positions: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0], time_from_start: { sec: 1 } },
  ]
}" -1
```
<img src="mobile_manipulator/wbot_manipulator_move.gif">

### GripperActionController
The last controller that is running is there to open and close the gripper.
The `GripperActionController` takes action requests on the `/gripper_controller/gripper_cmd` topic where the target position can be specified.

Open:
```bash
ros2 action send_goal /gripper_controller/gripper_cmd control_msgs/action/ParallelGripperCommand "{command: {name: [wbot_arm_gripper_joint], position: [0.03]}}"
```
Closed:
```bash
ros2 action send_goal /gripper_controller/gripper_cmd control_msgs/action/ParallelGripperCommand "{command: {name: [wbot_arm_gripper_joint], position: [0.0]}}"
```

<img src="mobile_manipulator/wbot_gripper.gif">


## Embedded projects:

These projects were developed as demonstrations for working with Zenoh Pico on the ESP32 and ROS.

#### [Sine Wave Twist Publisher](twist_publisher/README.md)

#### [Joint State Publisher](jointstate_publisher/README.md)

#### [Embedded Mobile Base](embedded_mobile_base/README.md)

## Learning

The ESP32-S3 + wheels are treated as a single hardware component by ros2_control.

Data flow for embedded mobile base:

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Host System   │    │  ESP32-S3 +     │    │   Physical      │
│                 │    │  Wheels         │    │   Hardware      │
│                 │    │                 │    │                 │
│ DiffDriveCtrlr  │───►│ JointStateTopic │───►│ Motor Drivers   │
│                 │    │ System          │    │ + Wheels        │
│                 │    │                 │    │                 │
│ /cmd_vel        │    │ /joint_commands │    │ PWM + Direction │
│ (Twist)         │    │ (JointState)    │    │ Signals         │
│                 │    │                 │    │                 │
│                 │◄───│ /joint_states   │◄───│ Encoder         │
│                 │    │ (JointState)    │    │ Feedback        │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```
Can this architecture be extended to Manipulator use case ?

Perhaps, Same Architecture, Different Hardware

```
<!-- Manipulator ros2_control configuration -->
<hardware>
  <plugin>joint_state_topic_hardware_interface/JointStateTopicSystem</plugin>
  <param name="joint_commands_topic">/manipulator_commands</param>
  <param name="joint_states_topic">/manipulator_states</param>
</hardware>

<joint name="wbot_arm_joint_1">
  <command_interface name="position"/>
  <state_interface name="position"/>
  <state_interface name="velocity"/>
</joint>
<!-- ... 5 more joints + gripper ... -->
```
Data flow:
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Host System   │    │  ESP32-S3       │    │   Physical      │
│                 │    │  Manipulator    │    │   Hardware      │
│                 │    │                 │    │                 │
│ JointTrajCtrlr  │───►│ JointStateTopic │───►│ Servo Motors    │
│                 │    │ System          │    │ + Gripper       │
│                 │    │                 │    │                 │
│ /joint_traj     │    │ /manip_commands │    │ PWM + Position  │
│ (Trajectory)    │    │ (JointState)    │    │ Control         │
│                 │    │                 │    │                 │
│                 │◄───│ /manip_states   │◄───│ Encoder         │
│                 │    │ (JointState)    │    │ Feedback        │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## Robotic Application Using ESP32

### 1. Educational/Hobby Robots
- ESP32 Robot Car Kits: Various manufacturers make differential drive robots, e.g. Waveshare ESP32 Robot.
- TurtleBot-style clones: ESP32-S3 versions of popular educational platforms

### 2. Industrial/Professional Applications

**Autonomous Cleaning Robots:**
- Small-scale vacuum robots using ESP32 for motor control
- Floor cleaning robots in warehouses and offices

**Agricultural Robots:**
- Greenhouse monitoring robots: Sensor data collection and plant monitoring
- Small autonomous sprayers: Precision agriculture applications
- Crop monitoring drones: Ground-based rovers for field analysis

**Security/Patrol Robots:**
- Building security robots: Indoor patrol with camera streaming
- Remote monitoring platforms: ESP32-S3 + camera for surveillance

### **3. Research Platforms**

**University Projects:**
- Multi-robot swarms: ESP32 enables low-cost swarm robotics research
- Bio-inspired robots: Insect-like robots using ESP32-S3 for locomotion control


## Why use ESP32-S3 for Real Robots:

### **Technical Advantages:**
- Dual-core processing: Real-time control + WiFi communication
- Rich peripherals: PWM, I2C, SPI, ADC for comprehensive sensor integration
- Low power: Battery-powered robots with extended operation
- Cost-effective: $5-15 per unit vs $50-200 for Raspberry Pi solutions
- Real-time capabilities: Deterministic motor control without OS overhead

### **Integration Benefits:**
- OTA updates(?): Remote firmware updates for deployed robots


## Why use 250Hz for Mobile Robots ?

Based on ChatGPT:

### Mechanical System Response

Wheel Dynamics:
```cpp
// Typical wheel response characteristics
Wheel inertia: ~0.01-0.1 kg⋅m²
Motor time constant: ~10-50ms
Mechanical bandwidth: ~20-100Hz

// 250Hz provides 2-5x oversampling
// Ensures smooth acceleration/deceleration
```

Differential Drive Physics:
- Wheel slip compensation: High frequency needed to detect and correct
- Odometry accuracy: More frequent updates = better position tracking
- Dynamic balance: Quick response to disturbances

### Control Theory Requirements

Nyquist Sampling Theorem:
```
Control bandwidth needed: ~10-50Hz
Sampling rate: 250Hz = 5-25x oversampling
Result: Excellent control performance
```

PID Control Benefits: high frequency reduces noise in velocity calculations for derivative term accuracy. Prevents windup with frequent updates for integral term stability. Quick reaction to command changes for proportional response.

### Real-World Use Case

**Obstacle Avoidance:**
```cpp
// At 250Hz with 1m/s speed:
Distance per update = 1m/s ÷ 250Hz = 4mm
// Can detect and react to obstacles within 4mm
// Critical for safety in cluttered environments
```

### ESP32-S3 Capabilities

**Processing Power:**
```cpp
// ESP32-S3 at 250Hz
Available time per cycle = 1000ms ÷ 250Hz = 4ms
- Communication: ~1ms
- Control calculations: ~0.5ms
- Sensor reading: ~0.5ms
- Safety checks: ~0.5ms
- Remaining buffer: ~1.5ms
```

### Comparison with Other Frequencies

| **Frequency** | **Update Time** | **Use Case** | **Pros** | **Cons** |
|---------------|-----------------|--------------|----------|----------|
| **50Hz** | 20ms | Basic control | Low CPU usage | Jerky motion |
| **100Hz** | 10ms | Standard control | Good balance | Some jerkiness |
| **250Hz** | 4ms | **Smooth control** | **Very smooth** | **Higher CPU** |
| **500Hz** | 2ms | High-performance | Extremely smooth | CPU intensive |
| **1000Hz** | 1ms | Servo control | Maximum smoothness | Overkill for wheels |

### Industry Examples

- **iRobot Roomba**: ~100-200Hz
- **Clearpath robots**: ~50-250Hz
- **KUKA mobile platforms**: ~100-500Hz
- **Research platforms**: Often 250-1000Hz

## Zenoh-Pico

**Zenoh-pico** is a lightweight implementation of the Zenoh protocol designed for resource-constrained embedded systems. It provides a minimal-footprint Zenoh client for microcontrollers (ESP32, Arduino, etc.). It enables real-time data communication between embedded devices and larger systems

**Architecture:**

In our example:
```
ESP32 (zenoh-pico) ←→ Serial ←→ Host (zenoh router) ←→ ROS2
```

Git https://github.com/eclipse-zenoh/zenoh-pico

## Reference

linorobot2_hardware with esp32 and pico support https://github.com/hippo5329/linorobot2_hardware
