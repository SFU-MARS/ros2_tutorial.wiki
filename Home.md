Welcome to the ROS2 Tutorial wiki!

## Basic tutorials
- [ROS2 crash course](https://roboticsbackend.com/how-to-learn-ros2/)
- [Instructions for getting started with nav2](https://docs.nav2.org/getting_started/index.html)
- [A more detailed overview of nav2](https://roboticsbackend.com/ros2-nav2-tutorial/#Start_the_SLAM_functionality_and_RViz)

## Quickstart for nav2
### Host computer
1. [Build the dev container](#building-the-dev-container)
2. Run `ifconfig` in a terminal on the **host** to obtain the desired network interface 
  - It should be something like `eth0` or `enp39s0` for ethernet connections, or `wlan0` for wireless connections

### Dev container
1. Replace `eth0` in `cyclonedds.xml` with the correct network interface obtained from the above
2. Run turtlebot3 simulation: `ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False`

## Other Useful ROS2 Material
- [A big list of tutorials](https://automaticaddison.com/tutorials/) from Automatic Addison. The following are especially relevant:
  - [Even more detailed guide to nav2](https://automaticaddison.com/the-ultimate-guide-to-the-ros-2-navigation-stack/)
  - [Short explanation of transforms](https://automaticaddison.com/coordinate-frames-and-transforms-for-ros-based-mobile-robots/)
  - [Writing an odometry publisher](https://automaticaddison.com/how-to-publish-wheel-odometry-information-over-ros/)
- [Guide](https://docs.nav2.org/setup_guides/index.html) for setting up a new robot, including
  - [Transforms](https://docs.nav2.org/setup_guides/transformation/setup_transforms.html)
  - [Odometry](https://docs.nav2.org/setup_guides/odom/setup_odom.html)
- [Short explanation of ROS2 composition](https://www.stereolabs.com/docs/ros2/ros2-composition) in the context of the Zed cameras