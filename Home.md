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
Install Mininet-WiFi from source from its repository at https://github.com/intrig-unicamp/mininet-wifi:

    mkdir ~/gits
    cd ~/gits
    git clone https://github.com/intrig-unicamp/mininet-wifi
    cd mininet-wifi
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

    cd ~/gits/mininet_testbed/src
    colcon build

Add to `.bashrc`:

    source ~/gits/mininet_testbed/src/install/local_setup.bash

and open a new command window.

# Set up your Swarm Scenario
Set up robot roles in your swarm scenario using a CSV swarm setup file.  This file contains three parts: publisher definitions, subscriber definitions, and robot definitions.  Define publisher and subscriber roles that your robots will take on, then assign these roles to your robots.

* Publishers - Defines publisher subscriptions by role.  Also defines the QoS policy for publishing the subscription.  Publisher entries have this format:

      Role, Subscription, Frequency, Size, History, Depth, Reliability, Durability

* Subscribers - Defines subscriber subscriptions by role.  Also defines the QoS policy for subscribing to the subscription.  Subscriber entries have this format:

      Role, Subscription, History, Depth, Reliability, Durability

* Robots - Defines robot names and the role the robots will take.  The current format is changing soon, but here it is:

      Name,Role,X,Y,Z,Moves

  Currently, Moves can only be "false".

  In the future, robot node settings will be available.  Here are some settings:
  * `minv`, `maxv`: minimum and maximum velocity in meters.
  * `min_x`, `min_y`, `min_z`, `max_x`, `max_y`, `max_z`: box boundary in meters.
  * `min_wt`, `max_wt`: Wait time between movement in seconds.
  * `position`: position in `'x;y;z'`.
  * `range`: range in meters.

  Some other settings include nvif, passwd, encrypt, ipv6, mac, ip, antennaHeight, antennaGain, battery.  For detail see mininet examples at `~gits/mininet-wifi/examples` and see mininet source code.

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

Once the mininet runner has configured the network and started the robots in their respective network namespaces, it enters the Mininet command line interface (CLI).  From here you can spawn commands on specific stations.  Station names are the robot names.  Here are some example commands for the first station, robot name R1:

* To batch-open an `xterm` window in R1's network namespace where you can enter Ping commands to other stations (IP addresses start at 10.0.0.1):

      R1 xterm &

* To open Wireshark in R1's network namespace:

      `R1 wireshark`

Data that flows between packets is the following ROS message:

    string publisher_name
    uint32 tx_index
    string message

When you have collected enough log data, type `exit` or press `Ctrl-C` to cleanly stop the simulation.  If the Mininet configuration gets broken because a previous run did not end cleanly, type this to clean up:

    sudo mn -c

# Analysis
In the example run above we generated data in CSV file `_mininet_test_outfile`.  This contains CSV entries identifying every point transmitted to and every point received from:

* Transmit:

      from, to, subscription, tx index, timestamp

* Receive:

      from, to, subscription, tx index, rx index, message size, timestamp

We post-process this CSV file using the `plot_analytics.py` tool, specifying the CSV file and plot name and optional parameters to specify maximum latency `-m`, bar period `-b`, and whether to save plots to files, `-w`.  Type `-h` for help.  This example plots `_mininet_test_outfile` and labels the plot `test`:

    cd ~/gits/mininet_testbed
    ./plot_analytics.py _mininet_test_outfile test

Demos are available here: [[Demos]].