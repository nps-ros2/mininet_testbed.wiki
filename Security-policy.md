ROS2 offers Security through DDS, see https://design.ros2.org/articles/ros2_dds_security.html.  Specifically:

* Authentication: identity of participant
* Access control: restrict authenticated participant
* Crypotography: encrypt, sign, hash

ROS2 offers several implementations of DDS, see https://index.ros.org/doc/ros2/Concepts/DDS-and-ROS-middleware-implementations.  For example eProsima FastRTPS (default) and RTI Connext (needs license).

Your security configuration consists of your settings for your DDS implementation, see https://design.ros2.org/articles/ros2_dds_security.html.  Specifically, you define security settings for your publishers, subscribers, and topics.  To assist with this, ROS2 provides a `security` command line tool and instructions at https://github.com/ros2/sros2.  When running ROS2, shell variables must be set identifying information about your security settings.

# Example 1
In this example we work through [[example 1]] but with traffic encrypted.

* Create keystore `example1_keys` under path `~/gits/mininet_testbed/security`:

      cd ~/gits/mininet_testbed
      mkdir -p security
      cd security
      ros2 security create_keystore example1_keys

* Create certificates for each robot:

      cd ~/gits/mininet_testbed/security
      ros2 security create_key example1_keys /R1
      ros2 security create_key example1_keys /R2
      ros2 security create_key example1_keys /R3
      ros2 security create_key example1_keys /R4
      ros2 security create_key example1_keys /R5

* Define environment variables for securiy: Put this in your `.bashrc` file:




      mkdir -p security
      cd security
      ros2 security create_keystore example1_keys



