## Forcing simulations to run locally (advanced)
This is useful for avoiding broadcasting any messages to the network

### On host computer
Run `sudo ip link set lo multicast on` in terminal

### Inside the dev container
1. In `~/.bashrc`, change the line `export CYCLONEDDS_URI=/workspaces/ros2_tutorial/cyclonedds.xml` to `export CYCLONEDDS_URI=/workspaces/ros2_tutorial/cyclonedds_lo.xml`
2. Run `ros2 daemon stop && ros2 daemon start` in terminal

## Rosbags
Rosbags are used to record ROS data.

[Basic tutorial](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html) | [Advanced tutorials](https://docs.ros.org/en/humble/Tutorials/Advanced.html) | [Repo](https://github.com/ros2/rosbag2)

### Tools for working with rosbags (and ROS2 in general)
- PlotJuggler: [Website](https://plotjuggler.io/) | [Repo](https://github.com/facontidavide/PlotJuggler)
- This [Medium post](https://medium.com/evocargo/9-awesome-open-source-tools-to-manage-your-rosbags-b350fdb651c8) contains some other tools (potentially outdated)

### Recording and playing back data using rosbags and plotjuggler
1. `sudo apt install ros-${ROS_DISTRO}-plotjuggler-ros` 
2. Record the desired topics to some output folder: `ros2 bag record <topics> -o <output_folder>`
  - Example: `ros2 bag record /tf /cmd_vel -o test`
  - A default file name will be used if the `-o` option is not used
  - **Warning**: Using `ros2 bag record --all` will usually result in _gigantic_ file sizes
3. `ros2 run plotjuggler plotjuggler`
4. Load data or stream from current topics