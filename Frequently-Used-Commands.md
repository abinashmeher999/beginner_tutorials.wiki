# ROS frequently used commands
- `catkin_make`

    Run from the root directory of your workspace. Makes all your packages
- `catkin_make --pkg <package-name>`

    
- `catkin_create_pkg`

    Creates a new ROS package.
- `roscd`

    Changes to the mentioned package directory.
- `roscore`

    The basic nodes and all programs for ROS-based systems. A roscore must be running for ROS nodes to communicate.
- `rosrun`

    Runs a ROS package’s executable with minimal typing.

- `roslaunch`

    Starts a roscore (if needed), local nodes, remote nodes via SSH, and sets parameter server parameters
- `rostopic list`

    List all published topics.
- `rostopic echo /topic_name`

    Print messages to the screen.  

See [ROS Cheatsheet](https://github.com/ros/cheatsheet/releases) for more details
