## Generally useful online tutorials
- [Instructions for getting started with nav2](https://docs.nav2.org/getting_started/index.html), which uses a big launch file that could be a useful reference for creating launch files
- [A more detailed overview of nav2](https://roboticsbackend.com/ros2-nav2-tutorial/#Start_the_SLAM_functionality_and_RViz)
- [A big list of tutorials](https://automaticaddison.com/tutorials/) from Automatic Addison, including the following.
  - [Even more detailed guide to nav2](https://automaticaddison.com/the-ultimate-guide-to-the-ros-2-navigation-stack/)
  - [Short explanation of transforms](https://automaticaddison.com/coordinate-frames-and-transforms-for-ros-based-mobile-robots/)
  - [Writing an odometry publisher](https://automaticaddison.com/how-to-publish-wheel-odometry-information-over-ros/)
- [Guide](https://docs.nav2.org/setup_guides/index.html) for setting up a new robot, including
  - [Transforms](https://docs.nav2.org/setup_guides/transformation/setup_transforms.html)
  - [Odometry](https://docs.nav2.org/setup_guides/odom/setup_odom.html)
- [Short explanation of ROS2 composition](https://www.stereolabs.com/docs/ros2/ros2-composition) in the context of the Zed cameras
- [Wikipedia page on conversion between Euler angles and Quaternions](https://en.wikipedia.org/wiki/Conversion_between_quaternions_and_Euler_angles)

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