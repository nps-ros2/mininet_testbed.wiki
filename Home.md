Welcome to the mininet_testbed wiki!

To run:

Build testbed:

    cd ~/gits/mininet_testbed/testbed
    colcon build

Add to `.bashrc`:

    source /opt/ros/crystal/setup.bash
    source ~/gits/mininet_testbed/testbed/install/local_setup.bash

Set up robot roles, see `~/gits/mininet_testbed/csv_roles/*`.

Set up `mininet_runner.py` to start robots with roles.

Run:

    sudo ./mininet_runner.py
