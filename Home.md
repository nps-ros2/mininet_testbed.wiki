Welcome to the mininet_testbed wiki!

# Requirements
## ROS 2
Install ROS2 Crystal:

    sudo apt update && sudo apt install curl gnupg2 lsb-release
    curl http://repo.ros2.org/repos.key | sudo apt-key add -
    sudo sh -c 'echo "deb [arch=amd64,arm64] http://packages.ros.org/ros2/ubuntu `lsb_release -cs` main" > /etc/apt/sources.list.d/ros2-latest.list'
    sudo apt update
    sudo apt install ros-crystal-desktop

Also, source the ROS2 Crystal setup script in order to set up environment variables required for working with ROS2 as described in https://github.com/nps-ros2/nps-ros2-examples/wiki/Installing-the-ROS2-Environment#set-global-variables.  Specifically, add this line near the bottom of your `~/.bashrc` file:

    source /opt/ros/crystal/setup.bash


## Mininet-WiFi
Install Mininet-WiFi from source from its repository at https://github.com/intrig-unicamp/mininet-wifi.  For now, use mininet-WiFi V2.4.3 instead of the newer 2.5:

    mkdir ~/gits
    cd ~/gits
    git clone https://github.com/intrig-unicamp/mininet-wifi
    cd mininet-wifi
    git checkout v2.4.3
    sudo util/install.sh -Wlnfv

# Install mininet_testbed
Clone this repository:

    mkdir ~/gits
    cd ~/gits
    git clone https://github.com/nps-ros2/mininet_testbed.git

Developers who use RSA keys to authenticate may prefer to clone using git instead of https:

    git clone git@github.com:nps-ros2/mininet_testbed.git

# Build mininet_testbed
Build mininet_testbed:

    cd ~/gits/mininet_testbed/testbed_ws
    colcon build

Add to `.bashrc`:

    source ~/gits/mininet_testbed/testbed_ws/install/local_setup.bash

and open a new command window.

# Set up your Swarm Scenario
Set up the robot roles and the network topology for your swarm, see [[Designing your Scenario]].

# Run
Once your swarm scenario is defined, run your simulation, providing the scenario file and the output log file that will contain network flow data useful for network flow analytics by typing: `./mininet_runner.bash [-s <script setup file>] <scenario input> <log output>`.  This will use Sudo so that Mininet can configure the virtual network devices required for your scenario.  For example for the `example1.csv` scenario provided type:

    cd ~/gits/mininet_testbed
    ./mininet_runner.bash ~/gits/mininet_testbed/scenarios/example1.csv _mininet_test_outfile

Once the mininet runner has configured the network and started the robots in their respective network namespaces, it enters the Mininet command line interface (CLI).  From here you can spawn commands on specific stations.  Station names are the robot names.  Here are some example commands for the first station, robot name R1:

* To batch-open an `xterm` window in R1's network namespace where you can enter Ping commands to other stations (IP addresses start at 10.0.0.1):

      R1 xterm &

* To open Wireshark in R1's network namespace:

      `R1 wireshark`

The following ROS message type is used for transferring data from publishers to subscribers:

    string publisher_name
    uint32 tx_index
    string message

When you have collected enough log data, type `exit` or press `Ctrl-D` to cleanly stop the simulation.  If the Mininet configuration gets broken because a previous run did not end cleanly, type this to clean up:

    sudo mn -c

# Analysis
In the example run above we generated data in CSV output log file `_mininet_test_outfile`.  This contains CSV entries identifying every point transmitted to and every point received from.  Here are the transmit and receive fields that get written out:

* Transmit:

      from, to, subscription, tx index, timestamp

* Receive:

      from, to, subscription, tx index, rx index, message size, timestamp

We post-process this file using the `plot_analytics.py` tool, specifying the output log filename, the plot name, and optional parameters to specify maximum latency `-m`, bar period `-b`, and to optionally save plot files, `-w`.  Type `-h` for help.  This example plots latency and loss characteristics captured in log file  `_mininet_test_outfile` and labels the plot `test`:

    cd ~/gits/mininet_testbed
    ./plot_analytics.py _mininet_test_outfile test

Some example demos are presented here: [[Demos]].

# Limitations
There are limitations in modeling network behavior.  These limitations become dramatic when attempting to scale up to large network sizes, resulting in unrealistic and inconsistent communication failure.  Limitations include:

* Modeling the whole network within operating system's networking system.
* How the WiFi devices are simulated.
* Demands of the DDS and ad-hoc network protocols.
* Limitations of modeling all this on one computer.
* Undue congestion when transmit times are not randomly staggered.

An approach might be to start small and increase network load, being alert to limitations of the modeled network and the network modeler.