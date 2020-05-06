# DDS Broadcast 4
The `example1.csv` setup configures the system to send 500 bytes from the ground station (`R1`) to four listening robots (`R2` to `R5`) at 10 Hz.  It also shows a real-time plot graph and starts Wireshark at `R1`.  Run it:

    cd ~/gits/mininet_testbed
    ./mininet_runner.bash ~/gits/mininet_testbed/scenarios/example1.csv _mininet_test_outfile

Here is the plot graph:

[[plots/five_geometry.png]]

To observe flows, capture from the `R1-wlan0` interface.  In time, the ad-hoc network should connect and you should see the data packets that flow to and from `R1`.  After some traffic flow is captured, plot the traffic analytics specifying the capture file and the plot title text.  Here we plot from file `_mininet_test_outfile`, naming the graph `five_reliable`:

    cd ~/gits/mininet_testbed
    ./plot_analytics.py _mininet_test_outfile five_reliable -w five_reliable

## Results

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

    Publishers
    Role, Subscription, Frequency, Size, History, Depth, Reliability, Durability
    R1_role, R1_to_R2, 2, 40, keep_last, 0, best_effort, volatile
    R2_role, R2_to_R3, 2, 40, keep_last, 0, best_effort, volatile
    R3_role, R3_to_R4, 2, 40, keep_last, 0, best_effort, volatile
    R4_role, R4_to_R5, 2, 40, keep_last, 0, best_effort, volatile
    R5_role, R5_to_R6, 2, 40, keep_last, 0, best_effort, volatile
    R6_role, R6_to_R7, 2, 40, keep_last, 0, best_effort, volatile
    R7_role, R7_to_R8, 2, 40, keep_last, 0, best_effort, volatile
    R8_role, R8_to_R9, 2, 40, keep_last, 0, best_effort, volatile
    R9_role, R9_to_R10, 2, 40, keep_last, 0, best_effort, volatile
    R10_role, R10_to_R1, 2, 40, keep_last, 0, best_effort, volatile
    
    Subscribers
    Role, Subscription, History, Depth, Reliability, Durability
    R1_role, R10_to_R1, keep_last, 0, best_effort, volatile
    R2_role, R1_to_R2, keep_last, 0, best_effort, volatile
    R3_role, R2_to_R3, keep_last, 0, best_effort, volatile
    R4_role, R3_to_R4, keep_last, 0, best_effort, volatile
    R5_role, R4_to_R5, keep_last, 0, best_effort, volatile
    R6_role, R5_to_R6, keep_last, 0, best_effort, volatile
    R7_role, R6_to_R7, keep_last, 0, best_effort, volatile
    R8_role, R7_to_R8, keep_last, 0, best_effort, volatile
    R9_role, R8_to_R9, keep_last, 0, best_effort, volatile
    R10_role, R9_to_R10, keep_last, 0, best_effort, volatile
    
    Robots
    Name, Role, X, Y, Z, Moves
    R1, R1_role,0.1,0,0,false
    R2, R2_role,0.2,0,0,false
    R3, R3_role,0.3,0,0,false
    R4, R4_role,0.4,0,0,false
    R5, R5_role,0.5,0,0,false
    R6, R6_role,0.6,0,0,false
    R7, R7_role,0.7,0,0,false
    R8, R8_role,0.8,0,0,false
    R9, R9_role,0.9,0,0,false
    R10, R10_role,1.0,0,0,false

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
