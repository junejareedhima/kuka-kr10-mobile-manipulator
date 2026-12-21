# KUKA KR 10 mobile manipulator

A ROS 2 Jazzy model of a KUKA KR 10 R1100 sixx arm on a differential-drive base. View the joints in RViz or launch the combined robot in an empty Gazebo Sim world. The model includes a caster, a simulated LiDAR, and a six-joint trajectory controller.

## Simulation demo

![KUKA KR 10 arm moving in RViz beside a Gazebo LiDAR scan of nearby obstacles](demo.svg)

These two excerpts play at twice the recorded speed. On the left, the arm folds and extends in RViz. On the right, blue rays show where the simulated LiDAR scan meets obstacles in Gazebo. The default launch starts with an empty world.

## Build

The two text parts contain all 14 original STL meshes compressed together. The commands below restore and check the archive before building.

Start in a terminal with ROS 2 Jazzy, Gazebo Sim, colcon and rosdep installed. Run the following commands in a new workspace.

```bash
source /opt/ros/jazzy/setup.bash
mkdir -p ~/kuka_ws/src
cd ~/kuka_ws
git clone https://github.com/junejareedhima/kuka-kr10-mobile-manipulator.git src/kuka-kr10-mobile-manipulator
cd src/kuka-kr10-mobile-manipulator
cat meshes.tar.xz.b64.00 meshes.tar.xz.b64.01 | base64 --decode > meshes.tar.xz
echo '9b4d81cd25bb78b5a3c15aaac5bfd0fdbdf80198fe2cd9d2b964ac3cbe1842ea  meshes.tar.xz' | sha256sum --check && tar -xJf meshes.tar.xz
cd ../..
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --packages-select mobile_manipulator
source install/setup.bash
```

## View the model in RViz

```bash
ros2 launch mobile_manipulator display.launch.py
```

Move the joint sliders to inspect the arm. Add `with_payload:=true` to display the optional payload. Stop the display launch before starting the simulation so the two launches do not publish competing joint states.

## Simulate in Gazebo

```bash
ros2 launch mobile_manipulator gazebo.launch.py
```

The launch file spawns the robot, connects Gazebo topics to ROS 2, then starts the joint state broadcaster and arm controller. Add `rviz:=false` to skip RViz.

In another terminal, check the controllers and sensor output.

```bash
source /opt/ros/jazzy/setup.bash
source ~/kuka_ws/install/setup.bash
ros2 control list_controllers
ros2 topic echo /scan --once
```

| Interface | Purpose |
| --- | --- |
| `/cmd_vel` | Differential-drive velocity commands |
| `/odom`, `/tf` | Base odometry and transforms |
| `/scan` | Simulated LiDAR readings |
| `/joint_states` | Wheel and arm joint feedback |
| `arm_controller` | Position trajectories for joints `q1` through `q6` |

## Model and credits

The combined Xacro joins the mounting plate to the chassis with a fixed joint. The arm model uses scaled geometry and inertial estimates. Treat the simulation as a model for development. Its dimensions and dynamics have not been validated against physical hardware.

The differential-drive descriptions in `mobile_base.xacro` and `mobile_base.gazebo` credit Aleksandar Haber. Their original notices are retained. The package manifest leaves the license unspecified. Check the applicable terms for the base and meshes before reuse.
