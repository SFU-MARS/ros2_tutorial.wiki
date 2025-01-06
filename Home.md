Welcome to the ROS2 Tutorial wiki!

## Basic tutorials
- [ROS2 crash course](https://roboticsbackend.com/how-to-learn-ros2/)
- [Instructions for getting started with nav2](https://docs.nav2.org/getting_started/index.html)
- [A more detailed overview of nav2](https://roboticsbackend.com/ros2-nav2-tutorial/#Start_the_SLAM_functionality_and_RViz)

### Quick tips:
- In ROS2, different nodes that represent software packages that perform things like sensor processing and planning.
    - Nodes communicate with each other through topics, services, and actions
- `ros2 run ...` will run a single node
- `ros2 launch ...` will run multiple nodes at once from a launch file; launch files can be nested

## Quickstart for nav2
Typically, there will be at least two computers running during robotics experiments. These computers constantly communicate with each other
1. A host computer (e.g. a laptop or desktop computer) preferably running Ubuntu (virtual machines highly discouraged)
    - Normally, lots of things need to be installed on the computer, and often packages will not on a different computer with different things installed.
    - Virtual/Conda environments would normally be the solution, but unfortunately ROS2 does not work well with those
    - **To make sure code is able to be run on different computers, we will be using a dev container (this repo) with all the right things installed.** The dev container will run on the host computer, and anything ROS-related will be run inside the dev container
2. A computer in a robot
    - Everything ROS-related on robot is installed on the host (i.e. we do not run a dev container on the robot)

### Setting up the host computer
1. Clone this repo
2. [Build the dev container](https://github.com/SFU-MARS/ros2_tutorial/wiki/Building-the-dev-container)
3. Run `ifconfig` in a terminal on the **host** to obtain the desired network interface 
  - It should be something like `eth0` or `enp39s0` for ethernet connections, or `wlan0` for wireless connections

### Setting up dev container
1. Replace `eth0` in `cyclonedds.xml` with the correct network interface obtained from the above
2. Run turtlebot3 simulation: `ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False`

#### Known issues
- If Gazebo does not load correctly (e.g. the turtlebot is not found), the following may help
  - Stop the simulation (Ctrl + C in terminal) and restart the simulation
  - Run `pkill -9 gzclient` and/or `pkill -9 gzserver` in the terminal before restarting the simulation

#### Installing packages that come with the dev container (including ones we may create as part of a project)
- Build and source packages
    - `colcon build --symlink-install`
    - `source install/setup.bash`
- Optional: Test a dummy ROS2 launch file in this repo: 
    - `ros2 launch controller experiment.launch.py`

### Running Nav2 on the Robot (real world, e.g. TurtleBot3)
1. Make sure to have the following in `~/.bashrc`:
```
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export ROS_DOMAIN_ID=5 # This domain ID should be the same as the computer's
export CYCLONEDDS_URI=~/ros2_ws/cyclonedds.xml # Make sure the workspace directory is correct
```
2. Install cyclonedds if needed: `sudo apt install ros-humble-rmw-cyclonedds-cpp`
3. Make sure the the network interface in `cyclonedds.xml` is correct

## Other Useful ROS2 Material
- [A big list of tutorials](https://automaticaddison.com/tutorials/) from Automatic Addison. The following are especially relevant:
  - [Even more detailed guide to nav2](https://automaticaddison.com/the-ultimate-guide-to-the-ros-2-navigation-stack/)
  - [Short explanation of transforms](https://automaticaddison.com/coordinate-frames-and-transforms-for-ros-based-mobile-robots/)
  - [Writing an odometry publisher](https://automaticaddison.com/how-to-publish-wheel-odometry-information-over-ros/)
- [Guide](https://docs.nav2.org/setup_guides/index.html) for setting up a new robot, including
  - [Transforms](https://docs.nav2.org/setup_guides/transformation/setup_transforms.html)
  - [Odometry](https://docs.nav2.org/setup_guides/odom/setup_odom.html)
- [Short explanation of ROS2 composition](https://www.stereolabs.com/docs/ros2/ros2-composition) in the context of the Zed cameras