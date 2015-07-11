# Create a ROS Workspace
##
Let's create a catkin workspace
```bash
$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws/src
$ catkin_init_workspace
```
Even though the workspace is empty (there are no packages in the 'src' folder, just a single CMakeLists.txt link) you can still "build" the workspace, catkin_make compiles the files that you have in the packages inside src.
```bash
$ cd ~/catkin_ws/
$ catkin_make
```
The catkin_make command is a convenience tool for working with catkin workspaces. If you look in your current directory you should now have a 'build' and 'devel' folder. Inside the 'devel' folder you can see that there are now several setup.*sh files. Sourcing any of these files will overlay this workspace on top of your environment. Before continuing source your new setup.*sh file: 
```bash
$ source devel/setup.bash
```
To make sure your workspace is properly overlayed by the setup script, make sure ROS_PACKAGE_PATH environment variable includes the directory you're in. 
```bash
$ echo $ROS_PACKAGE_PATH
/home/youruser/catkin_ws/src:/opt/ros/indigo/share:/opt/ros/indigo/stacks
```
# Navigating the ROS filesystem
It's good to have a set of reference while coding. Execute this to install tutorial packages
```bash
$ sudo apt-get install ros-indigo-ros-tutorials
```
## Quick Overview of Filesystem Concepts
- **Packages**: Packages are the software organization unit of ROS code. Each package can contain libraries, executables, scripts, or other artifacts.
- **Manifest (package.xml)**: A manifest is a description of a package. Its serves to define dependencies between packages and to capture meta information about the package like version, maintainer, license, etc... 

## Filesystem tools
`rospack` allows you to get information about packages. rospack find returns the path to the package
```bash
$ rospack find roscpp
/opt/ros/hydro/share/roscpp
```
`roscd` is part of the `rosbash` suite. It allows you to change directory (cd) directly to a package or a stack. `pwd` shows your current path.
```bash
$ roscd roscpp
$ pwd 
/opt/ros/hydro/share/roscpp
```
Note that roscd, like other ROS tools, will only find ROS packages that are within the directories listed in your ROS_PACKAGE_PATH. To see what is in your ROS_PACKAGE_PATH, type: 
```bash
$ echo $ROS_PACKAGE_PATH
```
Your `ROS_PACKAGE_PATH` should contain a list of directories where you have ROS packages separated by colons. A typical `ROS_PACKAGE_PATH` might look like this:
```bash
/opt/ros/indigo/base/install/share:/opt/ros/indigo/base/install/stacks
```
`rosls` is part of the `rosbash` suite. It allows you to ls directly in a package by name rather than by absolute path. 
```bash
$ rosls roscpp_tutorials
cmake launch package.xml  srv
```
# Creating a ROS Package
## What makes up a catkin Package?
For a package to be considered a catkin package it must meet a few requirements:
- The package must contain a catkin compliant package.xml file
  - That package.xml file provides meta information about the package 
- The package must contain a CMakeLists.txt which uses catkin. Catkin metapackages must have a boilerplate CMakeLists.txt file.
- There can be no more than one package in each folder
  - This means no nested packages nor multiple packages sharing the same directory 

The simplest possible package might look like this:
```
my_package/
  CMakeLists.txt
  package.xml
```
## Packages in Catkin Workspace
The recommended method of working with catkin packages is using a catkin workspace, but you can also build catkin packages standalone. A trivial workspace might look like this:
```
workspace_folder/        -- WORKSPACE
  src/                   -- SOURCE SPACE
    CMakeLists.txt       -- 'Toplevel' CMake file, provided by catkin
    package_1/
      CMakeLists.txt     -- CMakeLists.txt file for package_1
      package.xml        -- Package manifest for package_1
    ...
    package_n/
      CMakeLists.txt     -- CMakeLists.txt file for package_n
      package.xml        -- Package manifest for package_n
```

## Creating a catkin Package
First change to the source space directory of the catkin workspace you created
```
# You should have created this in the Creating a Workspace Tutorial
$ cd ~/catkin_ws/src
```
Now use the `catkin_create_pkg` script to create a new package called 'beginner_tutorials' which depends on `std_msgs`, `roscpp`, and `rospy`:
```bash
$ catkin_create_pkg beginner_tutorials std_msgs rospy roscpp
```
This will create a beginner_tutorials folder which contains a package.xml and a CMakeLists.txt, which have been partially filled out with the information you gave catkin_create_pkg.
catkin_create_pkg requires that you give it a package_name and optionally a list of dependencies on which that package depends:  

# Using a suitable Text Editor
Whether you’re a developer or a writer, a good text editor is a must-have on any computer, in any operating system. The humble text editor is great for managing code, writing down quick notes, or just as a distraction-free writing tool.  
***Sublime Text*** is the best to have for complete newbies.  
Go to Google, and type "Sublime Text install" in the toolbar. Follow the links and install the editor.

# Building a ROS package
## Using `catkin_make`
`catkin_make` is a command line tool which adds some convenience to the standard catkin workflow. You can imagine that `catkin_make` combines the calls to `cmake` and `make` in the standard CMake workflow.

Usage: 
```
# In a catkin workspace
$ catkin_make [make_targets] [-DCMAKE_VARIABLES=...]
```
Building zero to many catkin packages in a workspace follows this work flow: 
```
# In a catkin workspace
$ catkin_make
$ catkin_make install  # (optionally)
```
The above commands will build any catkin projects found in the src folder.
## Building your package
You should already have a catkin workspace and a new catkin package called beginner_tutorials from the previous tutorial, Creating a Package. Go into the catkin workspace if you are not already there and look in the src folder: 
```
$ cd ~/catkin_ws/
$ ls src
```
```
beginner_tutorials/  CMakeLists.txt@  
```
You should see that there is a folder called beginner_tutorials which you created with catkin_create_pkg in the previous tutorial. We can now build that package using catkin_make: 
```
$ catkin_make
```
You should see a lot of output from cmake and them make, which should be similar to this: 
```
Base path: /home/user/catkin_ws
Source space: /home/user/catkin_ws/src
Build space: /home/user/catkin_ws/build
Devel space: /home/user/catkin_ws/devel
Install space: /home/user/catkin_ws/install
####
#### Running command: "cmake /home/user/catkin_ws/src
-DCATKIN_DEVEL_PREFIX=/home/user/catkin_ws/devel
-DCMAKE_INSTALL_PREFIX=/home/user/catkin_ws/install" in "/home/user/catkin_ws/build"
####
-- The C compiler identification is GNU 4.2.1
-- The CXX compiler identification is Clang 4.0.0
-- Checking whether C compiler has -isysroot
-- Checking whether C compiler has -isysroot - yes
-- Checking whether C compiler supports OSX deployment target flag
-- Checking whether C compiler supports OSX deployment target flag - yes
-- Check for working C compiler: /usr/bin/gcc
-- Check for working C compiler: /usr/bin/gcc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Using CATKIN_DEVEL_PREFIX: /tmp/catkin_ws/devel
-- Using CMAKE_PREFIX_PATH: /opt/ros/groovy
-- This workspace overlays: /opt/ros/groovy
-- Found PythonInterp: /usr/bin/python (found version "2.7.1") 
-- Found PY_em: /usr/lib/python2.7/dist-packages/em.pyc
-- Found gtest: gtests will be built
-- catkin 0.5.51
-- BUILD_SHARED_LIBS is on
-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
-- ~~  traversing packages in topological order:
-- ~~  - beginner_tutorials
-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
-- +++ add_subdirectory(beginner_tutorials)
-- Configuring done
-- Generating done
-- Build files have been written to: /home/user/catkin_ws/build
####
#### Running command: "make -j4" in "/home/user/catkin_ws/build"
####
```
# Understanding ROS Nodes
## Quick Overview of Graph Concepts
- Nodes: A node is an executable that uses ROS to communicate with other nodes.
- Messages: ROS data type used when subscribing or publishing to a topic.
- Topics: Nodes can publish messages to a topic as well as subscribe to a topic to receive messages.
- Master: Name service for ROS (i.e. helps nodes find each other)
- rosout: ROS equivalent of stdout/stderr
- roscore: Master + rosout + parameter server (parameter server will be introduced later) 

## Nodes
A node really isn't much more than an executable file within a ROS package. ROS nodes use a ROS client library to communicate with other nodes. Nodes can publish or subscribe to a Topic. Nodes can also provide or use a Service. 

## Client Libraries
ROS client libraries allow nodes written in different programming languages to communicate:
  - rospy = python client library
  - roscpp = c++ client library 

## roscore
roscore is the first thing you should run when using ROS.

Please run: 
```
$ roscore
```
You will see something similar to:
```
... logging to ~/.ros/log/9cf88ce4-b14d-11df-8a75-00251148e8cf/roslaunch-machine_name-13039.log
Checking log directory for disk usage. This may take awhile.
Press Ctrl-C to interrupt
Done checking log file disk usage. Usage is <1GB.

started roslaunch server http://machine_name:33919/
ros_comm version 1.4.7

SUMMARY
========

PARAMETERS
 * /rosversion
 * /rosdistro

NODES

auto-starting new master
process[master]: started with pid [13054]
ROS_MASTER_URI=http://machine_name:11311/

setting /run_id to 9cf88ce4-b14d-11df-8a75-00251148e8cf
process[rosout-1]: started with pid [13067]
started core service [/rosout]
```
## Using rosnode
Open up a new terminal, and let's use rosnode to see what running roscore did...
> Note: When opening a new terminal your environment is reset and your ~/.bashrc file is sourced. If you have trouble running commands like rosnode then you might need to add some environment setup files to your ~/.bashrc or manually re-source them.

rosnode displays information about the ROS nodes that are currently running. The rosnode list command lists these active nodes:
```
$ rosnode list
```
You will see:
```
/rosout
```
This showed us that there is only one node running: rosout. This is always running as it collects and logs nodes' debugging output.

The rosnode info command returns information about a specific node. 
```
$ rosnode info /rosout
```
This gave us some more information about rosout, such as the fact that it publishes /rosout_agg.
```
------------------------------------------------------------------------
Node [/rosout]
Publications:
 * /rosout_agg [rosgraph_msgs/Log]

Subscriptions:
 * /rosout [unknown type]

Services:
 * /rosout/set_logger_level
 * /rosout/get_loggers

contacting node http://machine_name:54614/ ...
Pid: 5092
```
## Using rosrun
rosrun allows you to use the package name to directly run a node within a package (without having to know the package path).  
Usage:  
```
$ rosrun [package_name] [node_name]
```
So now we can run the turtlesim_node in the turtlesim package.  
Then, in a new terminal:
```
$ rosrun turtlesim turtlesim_node
```
You will see the turtlesim window.  
In a new terminal:
```
$ rosnode list
```
You will see something similar to:
```
/rosout
/turtlesim
```
Press Ctrl+C to quit a process in the terminal. like the turtlesim_node.

# Gazebo
## Run Gazebo
These three steps will run Gazebo with a default world.

1. Install Gazebo.
1. Open a terminal. On most Ubuntu systems you can press CTRL+ALT+t
1. Start Gazebo by entering the following at the command prompt.
```
gazebo
```

## Run Gazebo with a robot
Let's simulate something a bit more interesting by loading a world with a pioneer2dx.
1. Open a terminal and enter the following command.
```
gazebo worlds/pioneer2dx.world
```
**Where are the worlds located?**  
You may have noticed the mysterious worlds/pioneer2dx.world argument in the above command. This instructs gazebo to find the pioneer2dx.world file, and load it on start.  
World files are located in a versioned system directory, for example /usr/share/gazebo-4.0 on Ubuntu. If you have Gazebo 4.0 installed on Ubuntu, in a terminal type the following to see a complete list of worlds.  
```
ls /usr/share/gazebo-4.0/worlds
```

# rviz
## Startup
You might have to run a line such as
```
source /opt/ros/indigo/setup.bash
roscore &
```
Then start the visualizer:
```
rosrun rviz rviz
```
When rviz starts for the first time, you will see an empty window:  
![Empty Window](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/emptywindow.png)  
The big black thing is the 3D view (empty because there is nothing to see). On the left is the Displays list, which will show any displays you have loaded. Right now it just contains the global options and the time view. On the right are some of the other panels, described below. 

## Displays
A display is something that draws something in the 3D world, and likely has some options available in the displays list. An example is a point cloud, the robot state, etc. 
### Adding a new display
To add a display, click the Add button at the bottom:   
![Add Button](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/addbutton.png)  
This will pop up the new display dialog:  
![New Display](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/newdisplay.png)  
The list at the top contains the display type. The type details what kind of data this display will visualize. The text box in the middle gives a description of the selected display type. Finally, you must give the display a unique name. If you have, for example, two laser scanners on your robot, you might create two "Laser Scan" displays named "Laser Base" and "Laser Head".

### Display Properties
Each display gets its own list of properties. For example:  
![Display Properties](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/displayprop.png)  

### Display Status
Each display gets its own status to help let you know if everything is OK or not. The status can be one of 4: OK, Warning, Error and Disabled. The status is indicated in the display's title by the background color, as well as in the Status category that you can see if the display is expanded:  
![Display Status](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/displaystatus.png)  

The Status category also expands to show specific status information. This information is different for different displays, and the messages should be self explanatory.

### Moving Displays

You can move a display up or down in the list with the arrow buttons to the right of the Add/Remove buttons:  
![Moving Displays](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/movingdisplays.png)  

### Built-in Display Types
| Name           | Description    | Messages Used |
| :------------- | :------------- | :------------ |
|Axes            |Displays a set of Axes|         |
|Effort          |Shows the effort being put into each revolute joint of a robot.|sensor_msgs/JointStates|
|Camera          |Creates a new rendering window from the perspective of a camera, and overlays the image on top of it.|sensor_msgs/Image, sensor_msgs/CameraInfo|
|Grid            |Displays a 2D or 3D grid along a plane|  |
|Grid Cells      |Draws cells from a grid, usually obstacles from a costmap from the navigation stack.|nav_msgs/GridCells|
|Image  |Creates a new rendering window with an Image. Unlike the Camera display, this display does not use a CameraInfo. Version: Diamondback+|sensor_msgs/Image|
|InteractiveMarker  |Displays 3D objects from one or multiple Interactive Marker servers and allows mouse interaction with them. Version: Electric+|visualization_msgs/InteractiveMarker|
|Laser Scan  |Shows data from a laser scan, with different options for rendering modes, accumulation, etc.|sensor_msgs/LaserScan|
|Map|Displays a map on the ground plane.|nav_msgs/OccupancyGrid|
|Markers|Allows programmers to display arbitrary primitive shapes through a topic|visualization_msgs/Marker, visualization_msgs/MarkerArray|
|Path|Shows a path from the navigation stack.|nav_msgs/Path|
|Point|Draws a point as a small sphere.|geometry_msgs/PointStamped|
|Pose|Draws a pose as either an arrow or axes.|geometry_msgs/PoseStamped|
|Pose Array|Draws a "cloud" of arrows, one for each pose in a pose array|geometry_msgs/PoseArray|
|Point Cloud(2)|Shows data from a point cloud, with different options for rendering modes, accumulation, etc.|sensor_msgs/PointCloud, sensor_msgs/PointCloud2|
|Polygon|Draws the outline of a polygon as lines.|geometry_msgs/Polygon|
|Odometry|Accumulates odometry poses from over time.|nav_msgs/Odometry|
|Range|Displays cones representing range measurements from sonar or IR range sensors. Version: Electric+|sensor_msgs/Range|
|RobotModel|Shows a visual representation of a robot in the correct pose (as defined by the current TF transforms).| |
|TF|Displays the tf transform hierarchy.| |
|Wrench|Draws a wrench as arrow (force) and arrow + circle (torque)|geometry_msgs/WrenchStamped|
|Oculus|Renders the RViz scene to an Oculus headset| |