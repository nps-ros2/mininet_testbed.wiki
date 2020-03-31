# Using ROS2 Eloquent
Currently, ROS2 Eloquent does not appear to work with Mininet-Wifi.  This needs re-tested.  To work with Eloquent, port ROS2 Node interfaces `create_publisher` and `create_subscription` to handle new parameter requirements.

In the future, to install ROS2 Eloquent:

see https://index.ros.org/doc/ros2/Installation/Eloquent/Linux-Install-Debians/.  For Ubuntu 18, you can put these ROS2 setup instructions in a file called, for example, `install_ros2.bash`:

    #!/bin/bash
    # abort on error
    set -e
    
    sudo apt update && sudo apt install curl gnupg2 lsb-release
    curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
    sudo sh -c 'echo "deb http://packages.ros.org/ros2/ubuntu `lsb_release -cs` main" > /etc/apt/sources.list.d/ros2-latest.list'
    sudo apt update
    sudo apt install ros-eloquent-desktop
    sudo apt install ros-eloquent-ros-base
    sudo apt install python3-argcomplete
    sudo apt install python3-colcon-common-extensions

and then run it:

     bash install_ros2.bash

Set up your environment to access ROS2 by adding this to the bottom of your `.bashrc` file:

    source /opt/ros/eloquent/setup.bash

If you happen to have multiple ROS versions installed, be sure only one of them is sourced in your `.bashrc` file.
