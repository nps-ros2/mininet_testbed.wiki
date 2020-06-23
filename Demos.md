# example1
The `example1.csv` setup configures the system to send 500 bytes from the ground station (`R1`) to four listening robots (`R2` to `R5`) at 10 Hz.  It also shows a real-time plot graph and starts Wireshark at `R1`.  Run it:

    cd ~/gits/mininet_testbed
    ./mininet_runner.bash ~/gits/mininet_testbed/scenarios/example1.csv _mininet_test_outfile

Here is the plot graph:

[[plots/five_geometry.png]]

To observe flows, capture from the `R1-wlan0` interface.  In time, the ad-hoc network should connect and you should see the data packets that flow to and from `R1`.  After some traffic flow is captured, plot the traffic analytics specifying the capture file and the plot title text.  Here we plot from file `_mininet_test_outfile`, naming the graph `five_reliable`:

    cd ~/gits/mininet_testbed
    ./plot_analytics.py _mininet_test_outfile five_reliable -w five_reliable

## Results
**NOTE: All results are old.  All examples need re-run.  It is expected that new performance will be better.**

Latency points:

[[plots/five_reliable_latency_points.png]]

Throughput:

[[plots/five_reliable_throughput.png]]

Latency:

[[plots/five_reliable_latency.png]]

Loss:

[[plots/five_reliable_loss.png]]

## Discussion
In this run, only two of the four listeners receive data.  They start receiving at about 40 seconds and stop receiving at about 130 seconds.  It would have been nice to see all of them receive, for them to receive sooner, and for them to not stop receiving.  ns-3 exhibited similar failures but they are less extreme than with Mininet.

# Circular 10
Ten robots communicating circularly to the next using this scenario file:

    # Publisher, Role, Topic, Frequency, Size, History, Depth, Reliability, Durability
    Publisher, R1_role, R1_to_R2, 2, 40, keep_last, 0, best_effort, volatile
    Publisher, R2_role, R2_to_R3, 2, 40, keep_last, 0, best_effort, volatile
    Publisher, R3_role, R3_to_R4, 2, 40, keep_last, 0, best_effort, volatile
    Publisher, R4_role, R4_to_R5, 2, 40, keep_last, 0, best_effort, volatile
    Publisher, R5_role, R5_to_R6, 2, 40, keep_last, 0, best_effort, volatile
    Publisher, R6_role, R6_to_R7, 2, 40, keep_last, 0, best_effort, volatile
    Publisher, R7_role, R7_to_R8, 2, 40, keep_last, 0, best_effort, volatile
    Publisher, R8_role, R8_to_R9, 2, 40, keep_last, 0, best_effort, volatile
    Publisher, R9_role, R9_to_R10, 2, 40, keep_last, 0, best_effort, volatile
    Publisher, R10_role, R10_to_R1, 2, 40, keep_last, 0, best_effort, volatile
    
    # Subscriber, Role, Topic, History, Depth, Reliability, Durability
    Subscriber, R1_role, R10_to_R1, keep_last, 0, best_effort, volatile
    Subscriber, R2_role, R1_to_R2, keep_last, 0, best_effort, volatile
    Subscriber, R3_role, R2_to_R3, keep_last, 0, best_effort, volatile
    Subscriber, R4_role, R3_to_R4, keep_last, 0, best_effort, volatile
    Subscriber, R5_role, R4_to_R5, keep_last, 0, best_effort, volatile
    Subscriber, R6_role, R5_to_R6, keep_last, 0, best_effort, volatile
    Subscriber, R7_role, R6_to_R7, keep_last, 0, best_effort, volatile
    Subscriber, R8_role, R7_to_R8, keep_last, 0, best_effort, volatile
    Subscriber, R9_role, R8_to_R9, keep_last, 0, best_effort, volatile
    Subscriber, R10_role, R9_to_R10, keep_last, 0, best_effort, volatile
    
    # Robot, Name, Role, X, Y, Z, Moves
    Robot, R1, R1_role,0.1,0,0,false
    Robot, R2, R2_role,0.2,0,0,false
    Robot, R3, R3_role,0.3,0,0,false
    Robot, R4, R4_role,0.4,0,0,false
    Robot, R5, R5_role,0.5,0,0,false
    Robot, R6, R6_role,0.6,0,0,false
    Robot, R7, R7_role,0.7,0,0,false
    Robot, R8, R8_role,0.8,0,0,false
    Robot, R9, R9_role,0.9,0,0,false
    Robot, R10, R10_role,1.0,0,0,false
    
    # Station, Name, param:value, ...
    Station, R1, range=100
    Station, R2, range=100
    Station, R3, range=100
    Station, R4, range=100
    Station, R5, range=100
    Station, R6, range=100
    Station, R7, range=100
    Station, R8, range=100
    Station, R9, range=100
    Station, R10, range=100
    
    # Links, Name, param:value, ...
    Link, R1, cls=adhoc, intf=R1-wlan0, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    Link, R2, cls=adhoc, intf=R2-wlan0, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    Link, R3, cls=adhoc, intf=R3-wlan0, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    Link, R4, cls=adhoc, intf=R4-wlan0, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    Link, R5, cls=adhoc, intf=R5-wlan0, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    Link, R6, cls=adhoc, intf=R6-wlan0, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    Link, R7, cls=adhoc, intf=R7-wlan0, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    Link, R8, cls=adhoc, intf=R8-wlan0, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    Link, R9, cls=adhoc, intf=R9-wlan0, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    Link, R10, cls=adhoc, intf=R10-wlan0, ssid=adhocNet, mode=g, channel=5, ht_cap=HT40+
    
    Propagation Model, model=logDistance, exp=4
    
    Mobility Model, time=0, model=RandomWayPoint, max_x=100, max_y=100, seed=20
    
    Plot Graph

## Run

    cd ~/gits/mininet_testbed
    ./mininet_runner.bash ~/gits/mininet_testbed/scenarios/circle_10.csv _mininet_test_circle_10

## Plot

     cd ~/gits/mininet_testbed
    ./plot_analytics.py _mininet_test_circle_10 circular_10 -w circular_10

Latency points:

[[plots/circular_10_latency_points.png]]

Throughput:

[[plots/circular_10_throughput.png]]

Latency:

[[plots/circular_10_latency.png]]

Loss:

[[plots/circular_10_loss.png]]

# Circular 50
Please avoid running this example because it hangs Wireshark and hangs network teardown, likely because of some network resource deadlock that requires a hard reboot.

    cd ~/gits/mininet_testbed
    ./mininet_runner.bash ~/gits/mininet_testbed/scenarios/circle_50.csv _mininet_test_circle_50

## Plot
Due to the large latencies, we adjust the maximum allowed latency from default 20 ms to 1,000,000 to view all latency values.

     cd ~/gits/mininet_testbed
    ./plot_analytics.py _mininet_test_circle_50 circular_50 -w circular_50 -m 1000000

Latency points:

[[plots/circular_50_latency_points.png]]

Throughput:

[[plots/circular_50_throughput.png]]

Latency:

[[plots/circular_50_latency.png]]

Loss:

[[plots/circular_50_loss.png]]
