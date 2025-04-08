Welcome to the ROS2 Tutorial wiki!

## Basic ROS2 Tutorials
- [ROS2 crash course](https://roboticsbackend.com/how-to-learn-ros2/)
- [Instructions for getting started with nav2](https://docs.nav2.org/getting_started/index.html)
- [A more detailed overview of nav2](https://roboticsbackend.com/ros2-nav2-tutorial/#Start_the_SLAM_functionality_and_RViz)

### Quick tips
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

### Ubuntu on WSL2

If you plan to install Ubuntu on Windows using WSL2 instead of setting up a native Ubuntu system, follow these steps. Otherwise, you can skip this section.

1. **Download and Install WSL**  
   Ensure that WSL (Windows Subsystem for Linux) is installed on your system. You can do this using PowerShell.

2. **Set WSL to Use Version 2**  
   Open PowerShell with administrator privileges and run the following command to set WSL2 as the default:  
     ```bash
     wsl --set-default-version 2
     ```  

3. **Install Ubuntu 22.04**  
   Install the Ubuntu 22.04, by running:  
     ```bash
     wsl --install -d Ubuntu-22.04
     ```  

4. **Proceed to the Next Section**  
   After completing the setup, you're ready to move on to the next section.


### Setting up the host computer
1. Clone this repo
2. [Build the dev container](https://github.com/SFU-MARS/ros2_tutorial/wiki/Building-and-using-the-dev-container)
3. Run `ifconfig` in a terminal on the **host** to obtain the desired network interface 
  - It should be something like `eth0` or `enp39s0` for ethernet connections, or `wlan0` for wireless connections

### Setting up dev container
1. Replace `eth0` in `cyclonedds.xml` with the correct network interface obtained from the above
2. Run turtlebot3 simulation: `ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False`

#### Known issues
- If Gazebo does not load correctly (e.g. the turtlebot is not found), the following may help:
  - Stop the simulation (Ctrl + C in terminal) and restart the simulation
  - Run `pkill -9 gzclient` and/or `pkill -9 gzserver` in the terminal before restarting the simulation

- If Rviz does not load and display the map correctly, the following may help:  
  - Stop Rviz  
  - Run `sudo gedit /opt/ros/humble/share/turtlebot3_navigation2/param/burger.yaml` and replace `robot_model_type: "differential"` with `robot_model_type: "nav2_amcl::DifferentialMotionModel"`  
  - Save the YAML file and restart Rviz  

- If you installed Docker Desktop (on Ubuntu 22.04) rather than Docker Server directly and encountered errors during the Docker build, the following might help:  
  - Uninstall Docker Desktop completely  
  - Install Docker Server directly, clean the build cache, and rebuild

 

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

## [Useful Debugging Tips](https://github.com/SFU-MARS/ros2_tutorial/wiki/Useful-Debugging-Tips)

## [Additional Resources](https://github.com/SFU-MARS/ros2_tutorial/wiki/Additional-Resources)