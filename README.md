# ROS 2 Turtle Tracking and Catching Simulation

A multi-node ROS 2 simulation built on [turtlesim](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Introducing-Turtlesim/Introducing-Turtlesim.html). One turtle (`turtle1`) autonomously chases and catches other turtles that spawn and move randomly across the map.

## How it works

1. **Turtle spawner** periodically spawns new turtles at random positions.
2. **Turtle monitor** drives those turtles with random velocity commands and publishes their live positions.
3. **Turtle controller** steers `turtle1` toward a target turtle, then calls a catch service when it gets close enough. Caught turtles are removed from the simulation.

```text
turtle_spawner ──alive_turtles──► turtle_monitor ──moving_turtles──► turtle_controller
       ▲                                                                    │
       └──────────────────── catch_turtle (service) ◄────────────────────────┘
```

## Prerequisites

- [ROS 2](https://docs.ros.org/en/humble/Installation.html) (tested with Humble; other distros may work)
- `turtlesim` and `colcon` build tools

```bash
sudo apt install ros-humble-turtlesim ros-humble-ros-base
```

## Build

From the workspace root:

```bash
cd ROS2-Based-Turtle-Tracking-and-Catching-Simulation
colcon build
source install/setup.bash
```

## Run

Launch the full simulation:

```bash
ros2 launch my_robot_bringup final_project.launch.xml
```

You should see the turtlesim window with `turtle1` chasing spawned turtles.

### Configuration

Parameters are defined in `src/my_robot_bringup/config/final_project.yaml`:

| Node | Parameter | Default | Description |
|------|-----------|---------|-------------|
| `turtle_controller` | `catch_closest_turtle` | `true` | Target the nearest turtle; if `false`, target the first in the list |
| `turtle_spawner` | `turtle_name_prefix` | `"my_turtle"` | Prefix for spawned turtle names |
| `turtle_spawner` | `spawn_frequency` | `1.5` | Spawns per second |

## Packages

| Package | Description |
|---------|-------------|
| `final_project` | Main simulation nodes (`turtle_controller`, `turtle_spawner`, `turtle_monitor`) |
| `my_robot_interfaces` | Custom messages (`Turtle`, `TurtleList`) and services (`CatchTurtle`) |
| `my_robot_bringup` | Launch files and YAML configuration |
| `my_py_pkg`, `activity2`, `activity4` | Earlier course exercises (topics, services, parameters) |

## ROS 2 concepts used

- **Nodes** — separate processes for spawning, monitoring, and control
- **Topics** — `alive_turtles`, `moving_turtles`, pose and velocity streams
- **Services** — `catch_turtle`, turtlesim `spawn` / `kill` / `set_pen`
- **Parameters** — runtime behavior via YAML
- **Launch files** — one-command startup of the full stack

## License

See [LICENSE](LICENSE).
