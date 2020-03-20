Welcome to the mininet_testbed wiki!

# Install
Clone, have RSA key installed:

    mkdir ~/gits
    cd ~/gits
    git clone git@github.com:nps-ros2/mininet_testbed.git

or authenticate to push:

    git clone https://github.com/nps-ros2/mininet_testbed.git

# Setup
Build mininet_testbed:

    cd ~/gits/mininet_testbed/testbed
    colcon build

Add to `.bashrc`:

    source /opt/ros/crystal/setup.bash
    source ~/gits/mininet_testbed/testbed/install/local_setup.bash

Set up robot roles in your swarm scenario CSV setup file.  This file contains three parts: publishers, subscribers, and robots.

* Publishers - Defines publisher subscriptions by role.
* Subscribers - Defines subscriber subscriptions by role.
* Robots - Defines each robot in the swarm by role along with mobility specifications.  In future, this may include additional robot-specific information such as antenna characteristics.

Here is the mininet_testbed's example swarm defined at `~/gits/mininet_testbed/csv_roles/example1.csv`.  It defines one ground station that publishes odometry data and four red team robots that subscribe to odometry data:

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
Once your swarm scenario is defined, run your simulation, providing the scenario file and the output log file that will contain network flow data useful for network flow analytics.  Use Sudo so that Mininet can configure the virtual network devices required for your scenario:

    cd ~/gits/mininet_testbed
    sudo ./mininet_runner.bash <scenario input> <log output>

When ready, press `Ctrl-C` to cleanly stop the simulation.  If the Mininet configuration gets broken (a previous run did not clean the network configuration), type this to clean up:

    sudo mn -c
