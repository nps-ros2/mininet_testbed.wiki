Your scenario consists of your network topology and the messages that communicate across this topology.  To define your scenario, identify the following:

1) The roles your scenario will offer and the publications and subscriptions each role will participate in.
1) The stations and the linkage between each station.

Define your swarm scenario by constructing a CSV scenario file.  This file defines publishers and subscribers by role, defines the robots by role, and defines the stations, links, and other network properties for your swarm.  The file is broken into sectioins, where each section has a section title, section header, and scenario information for that section.  Here are the sections:

* Publishers - Defines publisher subscriptions by role.  Also defines the QoS policy for publishing the subscription.  Publisher entries have this format:

      Publishers
      Role, Subscription, Frequency, Size, History, Depth, Reliability, Durability

* Subscribers - Defines subscriber subscriptions by role.  Also defines the QoS policy for subscribing to the subscription.  Subscriber entries have this format:

      Subscribers
      Role, Subscription, History, Depth, Reliability, Durability

* Robots - Defines robot names and the role the robots will take:

      Robots
      Name, Role

* Stations - Station definitions for each robot such as location for fixed-location stations:

      Stations
      Name, param=value, ...

  For example settings, see `addStation` in the examples in the mininet-wifi repository.

* Links - Radio link information for the network link on each robot:

      Links
      Name, param=value, ...


  For example settings, see `addLink` in the examples in the mininet-wifi repository.

* Propagation Model - The radio signal propagation model:

      Propagation Model
      param=value, ...

  See `setPropagationModel` in the examples in the mininet-wifi repository.

* Mobility Model - The mobility model:

      Mobility Model
      param=value, ...

  See `setMobilityModel` in the examples in the mininet-wifi repository.

* Plot Graph - How to plot the real-time mobility graph:

      Plot Graph
      param=value, ...

  See `plotGraph` in the examples in the mininet-wifi repository.

* Log Level - The level of detail for mininet-WiFi to log at:

      Log Level
      Level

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
    Name, Role
    R1, GS
    R2, red_team
    R3, red_team
    R4, red_team
    R5, red_team
    
    Stations
    Name, param=value, ...
    R1, range=100, position=0;0;0
    R2, range=100, position=1;0;0
    R3, range=100, position=0;1;0
    R4, range=100, position=-1;0;0
    R5, range=100, position=0;-1;0
    
    Links
    Name, param=value, ...
    R1, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    R2, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    R3, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    R4, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    R5, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    
    Propagation Model
    param=value, ...
    model=logDistance, exp=4
    
    Mobility Model
    param=value, ...
    
    Plot Graph
    param=value, ...
    min_x=-2, min_y=-2, max_x=2, max_y=2

