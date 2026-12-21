# KUKA KR 10 mobile manipulator

ROS 2 Jazzy simulation project for a six-axis KUKA KR 10 R1100 arm mounted on a mobile base. The aim is to inspect the combined model in RViz and simulate the arm and base together in Gazebo Sim.

**Repository status** — Workspace outline only. The robot descriptions, meshes, launch files and simulation results are pending import. There is no runnable simulation in this revision.

## Planned ROS 2 workspace

| Package under `src/` | Contents |
| --- | --- |
| `kr10_description` | Arm and base xacro files, mounting transform, meshes and RViz configuration |
| `kr10_gazebo` | Gazebo world, spawn launch file and sensor bridges |
| `kr10_control` | Mobile base drive, six arm joints and controller parameters |

## Simulation checks after import

- Expand the combined xacro and run `check_urdf` on the resulting URDF. Confirm a single root and a connected chain from the base to the tool.
- Inspect the mount, joint axes, limits and collision geometry in RViz.
- Spawn in Gazebo Sim and check that the base remains stable at rest.
- Verify simulated drive commands, arm joint states and LiDAR scans before integrating Nav2 and MoveIt 2.

Keep generated colcon files out of version control. Record the ROS distribution, launch command and controller state alongside any simulation captures.
