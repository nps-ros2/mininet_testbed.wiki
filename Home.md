Welcome to the mininet_testbed wiki!

# Requirements
## ROS 2
Mininet_testbed works with ROS2.  Please install the latest ROS2 environment (older ROS2 may also work), see https://index.ros.org/doc/ros2/Installation/Eloquent/Linux-Install-Debians/.  For Ubuntu 18, you can put these ROS2 setup instructions in a file called, for example, `install_ros2.bash`:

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

## Mininet-WiFi
Install Mininet-WiFi from source from its repository at https://github.com/intrig-unicamp/mininet-wifi:

    mkdir ~/gits
    cd ~/gits
    git clone https://github.com/intrig-unicamp/mininet-wifi
    cd mininet-wifi
    sudo util/install.sh -Wlnfv

# Install mininet_testbed
Clone this repository.  If you use RSA keys:

    mkdir ~/gits
    cd ~/gits
    git clone git@github.com:nps-ros2/mininet_testbed.git

or without RSA (authenticate to push):

    git clone https://github.com/nps-ros2/mininet_testbed.git

# Build mininet_testbed
Build mininet_testbed:

    cd ~/gits/mininet_testbed/src
    colcon build

Add to `.bashrc`:

    source ~/gits/mininet_testbed/src/install/local_setup.bash

and open a new command window.

# Set up your Swarm Scenario
Set up robot roles in your swarm scenario using a CSV swarm setup file.  This file contains three parts: publishers, subscribers, and robots:

* Publishers - Defines publisher subscriptions by role.
* Subscribers - Defines subscriber subscriptions by role.
* Robots - Defines each robot in the swarm by role along with mobility specifications.  In future, this may include additional robot-specific information such as antenna characteristics.

History, depth, reliability, and durability define the QoS policy, see https://index.ros.org/doc/ros2/Concepts/About-Quality-of-Service-Settings/.  Here is the QoS syntax for scenario files:

* `History` controls history depth.  Modes are `keep_all` and `keep_last`.  For `keep_last`, use `Depth`.
* `Depth` defines history depth when `History` mode is `keep_last`.
* `Reliability` regulates reliability of data received.  Modes are `reliable` and `best_effort`.  For `reliable`, DDS will track transmissions and attempt to repair lost transmissions.  For `best_effort`, DDS will not track transmissions and will not attempt to repair lost transmissions.
* `Durability` provides durability by transmitting previously transmitted data to readers that join late.  Modes are `transient_local` and `volatile`.

Here is the mininet_testbed's example swarm defined at `~/gits/mininet_testbed/scenarios/example1.csv`.  It defines one ground station that publishes odometry data and four red team robots that subscribe to odometry data:

    Publishers
    Role, Subscription, Frequency, Size, History, Depth, Reliability, Durability
    GS, odometry, 10, 500, keep_last, 0, reliable, volatile
    
    Subscribers
    Role, Subscription, History, Depth, Reliability, Durability
    red_team, odometry, keep_last, 0, reliable, volatile
    
    Robots
    Role,X,Y,Z,Moves
    GS,0,0,0,false
    red_team,1,0,0,false
    red_team,0,1,0,false
    red_team,-1,0,0,false
    red_team,0,-1,0,false

# Run
Once your swarm scenario is defined, run your simulation, providing the scenario file and the output log file that will contain network flow data useful for network flow analytics by typing: `./mininet_runner.bash <scenario input> <log output>`.  This will use Sudo so that Mininet can configure the virtual network devices required for your scenario.  For example for the `example1.csv` scenario provided type:

    cd ~/gits/mininet_testbed
    ./mininet_runner.bash ~/gits/mininet_testbed/scenarios/example1.csv _mininet_test_outfile

Once the mininet runner has configured the network and started the robots in their respective network namespaces, it enters the Mininet command line interface (CLI).  From here you can spawn commands on specific stations.  For example batch-open an `xterm` window on station 0: `sta0 xterm &` to enter Ping commands to other stations (IP addresses start at 10.0.0.1).  Or open Wireshark for the network view at station 1: `sta1 wireshark`.

When you have collected enough log data, type `exit` or press `Ctrl-C` to cleanly stop the simulation.  If the Mininet configuration gets broken because a previous run did not end cleanly, type this to clean up:

    sudo mn -c
