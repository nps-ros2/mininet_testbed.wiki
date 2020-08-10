### Mininet-Wifi resources

* Mininet-Wifi Users Manual https://usermanual.wiki/Pdf/mininetwifidraftmanual.297704656/view
* Mininet-Wifi Wiki: https://mininet-wifi.github.io/
* Mininet-Wifi GitHub: https://github.com/intrig-unicamp/mininet-wifi
* Mininet-Wifi citations: https://github.com/intrig-unicamp/mininet-wifi/wiki/Publications,-Citations-&-Users
* Book on Mininet-Wifi: "Wireless Network Emulation with Mininet-WiFi"
* Paper: "Mininet-WiFi: Emulating Software-Defined Wireless Networks": http://dl.ifip.org/db/conf/cnsm/cnsm2015sdn/1570196959.pdf
* Papers cited by Mininet-WiFi: https://github.com/intrig-unicamp/mininet-wifi/wiki/Publications,-Citations-&-Users

### Mininet resources
Mininet-Wifi is a fork from Mininet and may have better documentation.

* Introduction to Mininet: https://github.com/mininet/mininet/wiki/Introduction-to-Mininet
* Mininet walkthrough: http://mininet.org/walkthrough/
* A book chapter on Mininet: http://intronetworks.cs.luc.edu/current/html/mininet.html
* Mininet API: http://mininet.org/api/annotated.html
* Mininet examples: https://github.com/mininet/mininet/tree/master/examples

# From the Mininet WiFi UM
The Mininet-WiFi fork of Mininet adds virtualized WiFi stations and access points based on Linux drivers and the 80211_hwsim wireless simulation driver.  It also emulates mobility.

In particular, Mininet WiFi offers Mobility Models and Propagation Models (TC Tool, WMediumd)

APIs support Stations and Access Points.  Stations connect to access points through authentication and association.  Access Point control includes SSID, channel, mode, password, cryptography.

Wireless Medium emulation (Section 1.5): TC, WMediumd

* TC - Traffic Control: Linux Kernel packet scheduler: shaping (rate), scheduling, policing, dropping.  We use these to regulate bandwidth, loss, latency, delay.  We can use net.setChannelEquation(...) to set bandwidth, loss, delay, latency.  These equations don't work for nodes in motion.
* Wmediumd - Wireless medium simulator, a Linux wmediumd command-line tool.  Wmediumd is preferable to TC for WiFi because:
    * Isoltes WiFi interfaces.
    * Implements backoff algorithm (TC just uses FIFO)
    * Evokes association based on signal level.
    * QoS parameters use Gax Evaluation Methodology matrix instead.

## Mobility models
RandomWalk,TruncatedLevyWalk,RandomDirection,RandomWayPoint,GaussMarkov,ReferencePont, timeVariantCommunity.

## Propagation models
Friis Propagation Loss Model, Log-Distance Propagation Loss Model (DEFAULT ONE), Log-Normal Shadowing Propagation Loss Model, International Telecommunication Union (ITU) Propagation Loss Model and Two-Ray Ground Propagation Loss Model.

## Tutorials
Section 5.2.1: Mininet-WiFi adds mobility and WiFi inter faces.
### Tutorial 1
One access point: simplest.  Mobility allows Mininet-Wifi to emulate many hosts reconnecting between switches.
