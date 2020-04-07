# DDS Broadcast
The `example1.csv` setup configures the system to send 500 bytes from the ground station (`R1`) to four listening robots (`R2` to `R5`) at 10 Hz.  It also starts Wireshark at `sta0`.  To observe flows, capture from the `R1-wlan0` interface.  In time, the ad-hoc network should connect and you should see the data packets that flow at `R1`.  After some traffic flow is captured, plot the traffic analytics specifying the capture file, the plot title text.  Use optional parameters to specify maximum latency `-m`, bar period `-b`, and to write to file `-w`, type `-h` for help.  Here we plot from file `_mininet_test_outfile`:

    cd ~/gits/mininet_testbed
    ./plot_analytics _mininet_test_outfile five_reliable -w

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

