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

## Writing a simple publisher and subscriber
This tutorial covers how to write a publisher and subscriber node in C++.

Follow the tutorial [here](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29)

## Writing a simple service and client
This tutorial covers how to write a service and client node in C++.

Follow the tutorial [here](http://wiki.ros.org/ROS/Tutorials/WritingServiceClient%28c%2B%2B%29)

## Recording and Playing back data
This tutorial will teach you how to record data from a running ROS system into a .bag file, and then to play back the data to produce similar behavior in a running system.

Keywords: data, rosbag, record, play, info, bag

Follow the tutorials [here](http://wiki.ros.org/ROS/Tutorials/Recording%20and%20playing%20back%20data)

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
ls /usr/share/gazebo-4.1/worlds
```
# ROS with Gazebo
## Create projects for your simulated robot

The ROS community has established some conventions for packages that define robots, their ROS bindings and the Gazebo integration. We'll try to follow these conventions for this simple robot. Let's assume our robot will be called mybot. We are going to create 3 packages:

mybot_gazebo: provides launch files and worlds for easy starting of simulation mybot_description: provides the 3D model of the robot and the description of joints and sensors mybot_control: configures the ROS interface to our robot's joints Ok let's create these, first make sure you've sourced your workspace environment and go into the 'src' subfolder:
```
cd ~/catkin_ws/src
```

Let's create the three packages:
```
catkin_create_pkg mybot_gazebo gazebo_ros
catkin_create_pkg mybot_description
catkin_create_pkg mybot_control
```

## Creating your own World

Let's start with the gazebo package, go in there and create the following subfolders:
```
roscd mybot_gazebo 
mkdir launch worlds
```
At first we want to create a world for our gazebo server. Therefore we switch to our worlds directory of our turtlebot project and create a new world file.
```
cd worlds
gedit mybot.world
```
A basic world file defines at least a name:
```xml
<?xml version="1.0"?>
<sdf version="1.4">
<world name="myworld">
</world>
</sdf>
```
Here you could directly add models and object with their position. Also the laws of physics may be defined in a world. This is an important step to understand, because in this file you could also attach a specific plugin to an object. The plugin itself contains ROS and Gazebo specific code for more complex behaviors.

At first we just want to add some basic objects, like a ground and a basic illumination source inside the world tag.
```xml
	<include>
		<uri>model://sun</uri>
	</include>

	<include>
		<uri>model://ground_plane</uri>
	</include>
```
Check your "~/.gazebo/models" directory, as this is a default path for saved models. If this path does not exist try to find /usr/share/gazebo/setup.sh where gazebo looks for models. Otherwise add it to your model path.

As the ground plane and the sun are basic models that are also on the gazebo server they will be downloaded on startup if they cannot be found locally. If you want to know which object are available on the gazebo server, take a look at Gazebo model database. To start the gazebo server there are several methods. As it is a good practice to use a launch file, we will create one now. This could later also be used for multiple nodes.

Change to the launch directory of your project:
```
roscd mybot_gazebo/launch
```

Create a new file:
```
gedit mybot_world.launch
```
and insert:
```xml
<launch>	  
	<include file="$(find gazebo_ros)/launch/empty_world.launch">	    
		<arg name="world_name" value="$(find mybot_gazebo)/worlds/mybot.world"/>	    
		<arg name="gui" value="true"/>	  
	</include>	
</launch>
```
This launch file will just execute a default launch file provided by Gazebo, and tell it to load our world file and show the Gazebo client. You can launch it by doing:
```
roslaunch mybot_gazebo mybot_world.launch
```
Now you should see the gazebo server and the gui starting with a world that contains a ground plane and a sun (which is not obviously visible without objects). If not, it can be that there are some connections problems with the server. If that happens, start gazebo without the launch file, go to the models, you should find the one you want in the server. Click on them, they will be put in the cache. Now, if you close gazebo and start it again with the launch file, it should work.

If you would press "Save world as" in "File" in your gazebo client and save the world in a text file, you could investigate the full world description.

If you want to watch a more complex and beautiful world environment then add the following inside your world tag:
```xml
  	<include>
		<uri>model://willowgarage</uri>	
	</include>
```
This one shows you the office of Willow Garage, be careful, it's huge and may make your simulation extremely slow.

## Creating your own Model

The more accurate you want to model your robot the more time you need to spend on the design. In the next image you see a developing process of a robot model, from a simple cube to a differential drive robot. You can also check the ROS tutorial about the robot.

![Create your model with ROS Gazebo](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/createyourownmodel.jpg)

We could put our model as a SDF file in the ~/.gazebo/models directory, this is the standard way when you work only with Gazebo. However with ROS we'll prefer to use a URDF file generated by Xacro and put it the description package. The Universal Robotic Description Format (URDF) is an XML file format used in ROS as the native format to describe all elements of a robot. Xacro (XML Macros) is an XML macro language. It is very useful to make shorter and clearer robot descriptions.

Ok so first we need to go into our description package and create the urdf subfolder and the description file:
```
roscd mybot_description
mkdir urdf
cd urdf
gedit mybot.xacro
```
#### XACRO CONCEPTS
- **xacro:include**: Import the content from other file. We can divide the content in different xacros and merge them using xacro:include.
- **property**: Useful to define constant values. Use it later using ${property_name}
- **xacro:macro**: Macro with variable values. Later, we can use this macro from another xacro file, and we specify the required value for the variables. To use a macro, you have to include the file where the macro is, and call it using the macro's name and filling the required values.

This file will be the main description of our robot. Let's put some basic structure:
```xml
<?xml version="1.0"?>
<robot name="mybot" xmlns:xacro="http://www.ros.org/wiki/xacro">
        <!-- Put here the robot description -->
</robot>
```
The structure is basic for a urdf file. The complete description (links, joints, transmission...) have to be within the robot tag. The xmlns:xacro="http://www.ros.org/wiki/xacro" specifies that this file will use xacro. If you want to use xacro you have to put this.

With xacro, you can define parameters. Once again, this make the file clearer. They are usually put at the beginning of the file (within the robot tag, of course).

Let's define some physical properties for our robot, mainly the dimensions of the chassis, the caster wheel, the wheels and the camera:

```xml
<xacro:property name="PI" value="3.1415926535897931"/>

<xacro:property name="chassisHeight" value="0.1"/>
<xacro:property name="chassisLength" value="0.4"/>
<xacro:property name="chassisWidth" value="0.2"/>
<xacro:property name="chassisMass" value="50"/>

<xacro:property name="casterRadius" value="0.05"/>
<xacro:property name="casterMass" value="5"/>

<xacro:property name="wheelWidth" value="0.05"/>
<xacro:property name="wheelRadius" value="0.1"/>
<xacro:property name="wheelPos" value="0.2"/>
<xacro:property name="wheelMass" value="5"/>

<xacro:property name="cameraSize" value="0.05"/>
<xacro:property name="cameraMass" value="0.1"/>

‹arg name="gui" value="true"/›These parameters or properties can be used in all the file with ${property name}.
```
We will also include three files :
```xml
 <xacro:include filename="$(find mybot_description)/urdf/mybot.gazebo" />
 <xacro:include filename="$(find mybot_description)/urdf/materials.xacro" />
 <xacro:include filename="$(find mybot_description)/urdf/macros.xacro" />
```
These three correspond respectively to:

- all the gazebo-specific aspects of our robot
- definition of the materials used (mostly colors)
- definitions of some macros for easier description of the robot

Every file has to contain the robot tag and everything we put in them should be in this tag.

Now we want to add a rectangular base for our robot. Insert this within the robot tag of mybox.xacro:
```xml
<link name='chassis'>
  <collision> 
    <origin xyz="0 0 ${wheelRadius}" rpy="0 0 0"/> 
    <geometry> 
      <box size="${chassisLength} ${chassisWidth} ${chassisHeight}"/> 
    </geometry> 
  </collision>
  <visual> 
    <origin xyz="0 0 ${wheelRadius}" rpy="0 0 0"/> 
    <geometry> 
      <box size="${chassisLength} ${chassisWidth} ${chassisHeight}"/> 
    </geometry> 
    <material name="orange"/>
  </visual>
  <inertial> 
    <origin xyz="0 0 ${wheelRadius}" rpy="0 0 0"/> 
    <mass value="${chassisMass}"/> 
    <box_inertia m="${chassisMass}" x="${chassisLength}" y="${chassisWidth}" z="${chassisHeight}"/>
  </inertial>
</link>
```
We define a box with chassisLength x chassisWidth x chassisHeight meters and mass chassisMasskg. As you can see, we have three tags for this one box, where one is used to the collision detection engine, one to the visual rendering engine and the last to the physic engine. Most of the time they are the same, except when you have complicated and beautiful visual meshes. As they don't need to be that complicated for collision detection you could use a simple model for the collision. The material element in the visual tag refer to a color that must be defined in the materials.xacro and refred to in the mybot.gazebo file, at least, in the structure we adopted.

Add this in “mybot.gazebo”, within the robot tag :
```xml
<gazebo reference="chassis">
  <material>Gazebo/Orange</material>
</gazebo>
```
And this in the “materials.xacro” :
```xml
<material name="black">
  <color rgba="0.0 0.0 0.0 1.0"/>
</material>

<material name="blue">
  <color rgba="0.0 0.0 0.8 1.0"/>
</material>

<material name="green">
  <color rgba="0.0 0.8 0.0 1.0"/>
</material>

<material name="grey">
  <color rgba="0.2 0.2 0.2 1.0"/>
</material>

<material name="orange">
  <color rgba="${255/255} ${108/255} ${10/255} 1.0"/>
</material>

<material name="brown">
  <color rgba="${222/255} ${207/255} ${195/255} 1.0"/>
</material>

<material name="red">
  <color rgba="0.8 0.0 0.0 1.0"/>
</material>

<material name="white">
  <color rgba="1.0 1.0 1.0 1.0"/>
</material>
```
As you can see, we add more than just the color we wanted, this is for convenience. Now, we can leave this file alone and use any color we want.

Another particular thing in the chassis link is the use of “box_inertia” in the inertial tag. This is a macro made with xacro. As you can see, when you use a macro, you can simply use the tag and specifies the parameters. Xacro will understand.

Add this in the macros.xacro file, within the robot tag :
```xml
<macro name="cylinder_inertia" params="m r h">
  <inertia  ixx="${m*(3*r*r+h*h)/12}" ixy = "0" ixz = "0"
    iyy="${m*(3*r*r+h*h)/12}" iyz = "0"
    izz="${m*r*r/2}"
  />
</macro>

<macro name="box_inertia" params="m x y z">
  <inertia  ixx="${m*(y*y+z*z)/12}" ixy = "0" ixz = "0"
    iyy="${m*(x*x+z*z)/12}" iyz = "0"
    izz="${m*(x*x+z*z)/12}"
  />
</macro>

<macro name="sphere_inertia" params="m r">
  <inertia  ixx="${2*m*r*r/5}" ixy = "0" ixz = "0"
    iyy="${2*m*r*r/5}" iyz = "0"
    izz="${2*m*r*r/5}"
  />
</macro>
```
Once again, we add more than we needed. We will use the others later. The inertia tag is a convention of the inertial tag in a link.

We have two small things to do before testing our model with gazebo.

The physic engine does not accept a base_link with inertia. It is then useful to add a simple link without inertia and make a joint between it and the chassis. Add this before the chassis link in the mybot.xacro file :
```xml
<link name="footprint" />

<joint name="base_joint" type="fixed">
  <parent link="footprint"/>
  <child link="chassis"/>
</joint>
```
In order to start gazebo with our model, we have to modify the previously created launch file mybot_world.launch by adding the following two tags in the launch tag:
```xml
<!-- urdf xml robot description loaded on the Parameter Server, converting the xacro into a proper urdf file-->
<param name="robot_description" command="$(find xacro)/xacro.py '$(find mybot_description)/urdf/mybot.xacro'" />

<!-- push robot_description to factory and spawn robot in gazebo -->
<node name="mybot_spawn" pkg="gazebo_ros" type="spawn_model" output="screen"
 args="-urdf -param robot_description -model mybot" />
```

The first tag will first call the xacro script to convert of xacro description into an actual URDF. This URDF is then inserted into a ROS parameter called “robot_description” (this is a standard name used by many ROS tools).

The second tag launches a program from the gazebo_ros package that will load the URDF from the parameter “robot_description” and spawn the model into our Gazebo simulator

If you launch your project with this launch file, the gazebo client opens and the the chassis should be there. It should also fall because of the physic engine.

![model chassis created with ROS Gazebo](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/model_chassis_created_with_ros_gazebo.jpg)

As a next step we add a caster wheel to the robot. This is the simplest wheel as we have no axis and no friction. We can simply approximate the caster wheel with a ball. Add this after the chassis link in the main urdf file :
```xml
<joint name="fixed" type="fixed">
  <parent link="chassis"/>
  <child link="caster_wheel"/>
</joint>

<link name="caster_wheel">
  <collision>
    <origin xyz="${casterRadius-chassisLength/2} 0 ${casterRadius-chassisHeight+wheelRadius}" rpy="0 0 0"/>
    <geometry>
      <sphere radius="${casterRadius}"/>
    </geometry>
  </collision>
  
  <visual>
    <origin xyz="${casterRadius-chassisLength/2} 0 ${casterRadius-chassisHeight+wheelRadius}" rpy="0 0 0"/>
    <geometry>
      <sphere radius="${casterRadius}"/>
    </geometry>
    <material name="red"/>
  </visual>

  <inertial>
    <origin xyz="${casterRadius-chassisLength/2} 0 ${casterRadius-chassisHeight+wheelRadius}" rpy="0 0 0"/>
    <mass value="${casterMass}"/>
    <sphere_inertia m="${casterMass}" r="${casterRadius}"/>
  </inertial>
</link>
```
We attach this caster wheel to the chassis with a fixed joint. The two links will then always move together. We use the sphere_inertia macro we added earlier in the macros.xacro file. Also add a gazebo tag in the gazebo file for this link :
```xml
<gazebo reference="caster_wheel">
  <mu1>0.0</mu1>
  <mu2>0.0</mu2>
  <material>Gazebo/Red</material>
</gazebo>
```
As usual, we specify the color used in material. We also added mu1 and mu2, with value 0 to remove the friction.

Last but not least, we want to add some wheels to the robot. We could add the two links in the main file, but let's make one macro to make it simple. In the macro file, add this :
```xml
<macro name="wheel" params="lr tY">

<link name="${lr}_wheel">
  <collision>
    <origin xyz="0 0 0" rpy="0 ${PI/2} ${PI/2}" />
    <geometry>
      <cylinder length="${wheelWidth}" radius="${wheelRadius}"/>
    </geometry>
  </collision>

  <visual>
    <origin xyz="0 0 0" rpy="0 ${PI/2} ${PI/2}" />
    <geometry>
      <cylinder length="${wheelWidth}" radius="${wheelRadius}"/>
    </geometry>
    <material name="black"/>
  </visual>

  <inertial>
    <origin xyz="0 0 0" rpy="0 ${PI/2} ${PI/2}" />
    <mass value="${wheelMass}"/>
    <cylinder_inertia m="${wheelMass}" r="${wheelRadius}" h="${wheelWidth}"/>
  </inertial>
</link>

<gazebo reference="${lr}_wheel">
  <mu1 value="1.0"/>
  <mu2 value="1.0"/>
  <kp  value="10000000.0" />
  <kd  value="1.0" />
  <fdir1 value="1 0 0"/>
  <material>Gazebo/Black</material>
</gazebo>


<joint name="${lr}_wheel_hinge" type="continuous">
  <parent link="chassis"/>
  <child link="${lr}_wheel"/>
<origin xyz="${-wheelPos+chassisLength/2} ${tY*wheelWidth/2+tY*chassisWidth/2} ${wheelRadius}" rpy="0 0 0" />
  <axis xyz="0 1 0" rpy="0 0 0" />
  <limit effort="100" velocity="100"/>
  <joint_properties damping="0.0" friction="0.0"/>
</joint>


<transmission name="${lr}_trans">
  <type>transmission_interface/SimpleTransmission</type>
  <joint name="${lr}_wheel_hinge"/>
  <actuator name="${lr}Motor">
    <hardwareInterface>EffortJointInterface</hardwareInterface>
    <mechanicalReduction>10</mechanicalReduction>
  </actuator>
</transmission>

</macro>
```
The parameters allows us to specify which wheel we are talking about. “lr” could have two values (left or right) and “tY”, for translation along the Y-axis, also (respectively 1 and -1). There is nothing new concerning the link part. The gazebo tag is inserted here so that we don't need to worry about it every time we add a wheel. This macro is thus self-sufficient. The joint type is continuous. This allows a rotation around one axis. This axis is y 0 1 0 and connects each wheel to the chassis of your robot.

What's new is the transmission element. To use ros_control with your robot, you need to add some additional elements to your URDF. The element is used to link actuators to joints, see the spec for exact XML format. We'll use them in a minute.

Now you can add the wheels to the main file :
```xml
<wheel lr="left" tY="1"/>
<wheel lr="right" tY="-1"/>
```
As you see, the macro makes it very simple.

Now you can launch your simulation and the full robot should appear!

![Robot model created with ROS and Gazebo](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/robot_mode_created_with_ros_and_gazebo.jpg)

### Connect your robot to ROS

Alright, our robot is all nice and has this new car smell, but we can't do anything with it yet as it has no connection with ROS. In order to add this connection we need to add gazebeo plugins to our model. There are different kinds of plugins:

- World: Dynamic changes to the world, e.g. Physics, like illumination or gravity, inserting models
- Model: Manipulation of models (robots), e.g. move the robots
- Sensor: Feedback from virtual sensor, like camera, laser scanner
- System: Plugins that are loaded by the GUI, like saving images

First of all we'll use a plugin to provide access to the joints of the wheels. The transmission tags in our URDF will be used by this plugin the define how to link the joints to controllers. To activate the plugin, add the following to mybot.gazebo:
```xml
<gazebo>
  <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
    <robotNamespace>/mybot</robotNamespace>
  </plugin>
</gazebo>
```

With this plugin, we will be able to control the joints, however we need to provide some extra configuration and explicitely start controllers for the joints. In order to do so, we'll use the package mybot_control that we have defined before. Let's first create the configuration file:
```
roscd mybot_control
mkdir config
cd config
gedit mybot_control.yaml
```
This file will define three controllers: one for each wheel, connections to the joint by the transmission tag, one for publishing the joint states. It also defined the PID gains to use for this controller:
```yaml
mybot:
  # Publish all joint states -----------------------------------
  joint_state_controller:
    type: joint_state_controller/JointStateController
    publish_rate: 50  
  

  # Effort Controllers ---------------------------------------
  leftWheel_effort_controller:
    type: effort_controllers/JointEffortController
    joint: left_wheel_hinge
    pid: {p: 100.0, i: 0.1, d: 10.0}
  rightWheel_effort_controller:
    type: effort_controllers/JointEffortController
    joint: right_wheel_hinge
    pid: {p: 100.0, i: 0.1, d: 10.0}
```
Now we need to create a launch file to start the controllers. For this let's do:
```
roscd mybot_control
mkdir launch
cd launch
gedit mybot_control.launch
```
In this file we'll put two things. First we'll load the configuration and the controllers, and we'll also start a node that will provide 3D transforms (tf) of our robot. This is not mandatory but that makes the simulation more complete:
```xml
<launch>

  <!-- Load joint controller configurations from YAML file to parameter server -->
  <rosparam file="$(find mybot_control)/config/mybot_control.yaml" command="load"/>

  <!-- load the controllers -->
  <node name="controller_spawner"
    pkg="controller_manager"
    type="spawner" respawn="false"
    output="screen" ns="/mybot"
    args="joint_state_controller
      rightWheel_effort_controller
      leftWheel_effort_controller"
  />


  <!-- convert joint states to TF transforms for rviz, etc -->
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher" respawn="false" output="screen">
    <param name="robot_description" command="$(find xacro)/xacro.py '$(find mybot_description)/urdf/mybot.xacro'" />
    <remap from="/joint_states" to="/mybot/joint_states" />
  </node>

</launch>
```
We could launch our model on gazebo and then launch the controller, but to save some time (and terminals), we'll start the controllers automatically by adding a line to the “mybot_world.launch” in the mybot_gazebo package :
```xml
<!-- ros_control mybot launch file -->
<include file="$(find mybot_control)/launch/mybot_control.launch" />
```
Now launch your simulations. In a separate terminal, if you do a “rostopic list” you should see the topics corresponding to your controllers. You can send commands manually to your robot:
```
  rostopic pub -1 /mybot/leftWheel_effort_controller/command std_msgs/Float64 "data: 1.5"
  rostopic pub -1 /mybot/rightWheel_effort_controller/command std_msgs/Float64 "data: 1.0"
```
The robot should start moving. Congratulations, you can now control your joints through ROS ! You can also monitor the joint states by doing :
```
  rostopic echo /mybot/joint_states
```

### Teleoperation of your robot

Ok you can control joints individually, but that's not so convenient when you want to make your mobile robot move around. Let's use another plugin called differential drive to make it easier. Add this in the gazebo file of your model :
```xml
<gazebo>
  <plugin name="differential_drive_controller" filename="libgazebo_ros_diff_drive.so">
    <alwaysOn>true</alwaysOn>
    <updateRate>100</updateRate>
    <leftJoint>left_wheel_hinge</leftJoint>
    <rightJoint>right_wheel_hinge</rightJoint>
    <wheelSeparation>${chassisWidth+wheelWidth}</wheelSeparation>
    <wheelDiameter>${2*wheelRadius}</wheelDiameter>
    <torque>20</torque>
    <commandTopic>mybot/cmd_vel</commandTopic>
    <odometryTopic>mybot/odom_diffdrive</odometryTopic>
    <odometryFrame>odom</odometryFrame>
    <robotBaseFrame>footprint</robotBaseFrame>
  </plugin>
</gazebo>
```
This plugin will subscribe to the cmd_vel topic specified with the « commandTopic » tag and convert the messages to the proper commands on the wheels. It also provides some odometry data.

Now, you can start gazebo with the usual launch file.

To teleoperate your robot with the keybord you can use a teleoperation node as provided in turtlesim or turtlebot packages. We just need to remap the topic name to connect it to our robot :
```
	rosrun turtlesim turtle_teleop_key /turtle1/cmd_vel:=/mybot/cmd_vel
	rosrun turtlebot_teleop turtlebot_teleop_key /turtlebot_teleop/cmd_vel:=/mybot/cmd_vel
```
Enjoy the ride !

### Adding a camera

Let's add some sensors to our robot. If you already created some environment, you can now see what it is, with the eyes of your robot. For this we have to add a camera plugin to our robot model. For that, two things are necessary, a link and the actual plugin.

Add the link to your main model file :
```xml
<link name="camera">
  <collision>
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <geometry>
      <box size="${cameraSize} ${cameraSize} ${cameraSize}"/>
    </geometry>
  </collision>

  <visual>
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <geometry>
      <box size="${cameraSize} ${cameraSize} ${cameraSize}"/>
    </geometry>
    <material name="blue"/>
  </visual>

  <inertial>
    <mass value="${cameraMass}" />
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <box_inertia m="${cameraMass}" x="${cameraSize}" y="${cameraSize}" z="${cameraSize}" />
  </inertial>
</link>
```
And now add the plugin to the gazebo file:
```xml
<gazebo reference="camera">
  <material>Gazebo/Blue</material>
  <sensor type="camera" name="camera1">
    <update_rate>30.0</update_rate>
    <camera name="head">
      <horizontal_fov>1.3962634</horizontal_fov>
      <image>
        <width>800</width>
        <height>800</height>
        <format>R8G8B8</format>
      </image>
      <clip>
        <near>0.02</near>
        <far>300</far>
      </clip>
    </camera>
    <plugin name="camera_controller" filename="libgazebo_ros_camera.so">
      <alwaysOn>true</alwaysOn>
      <updateRate>0.0</updateRate>
      <cameraName>mybot/camera1</cameraName>
      <imageTopicName>image_raw</imageTopicName>
      <cameraInfoTopicName>camera_info</cameraInfoTopicName>
      <frameName>camera_link</frameName>
      <hackBaseline>0.07</hackBaseline>
      <distortionK1>0.0</distortionK1>
      <distortionK2>0.0</distortionK2>
      <distortionK3>0.0</distortionK3>
      <distortionT1>0.0</distortionT1>
      <distortionT2>0.0</distortionT2>
    </plugin>
  </sensor>
 </gazebo>Adding a camera
```
Let's add some sensors to our robot. If you already created some environment, you can now see what it is, with the eyes of your robot. 

Launch your simulation, and add some object in front of the robot. You can obtain the camera image as with any ROS compatible camera, by subscribing to the image topic. You can use the image_view tool to visualize it directly:
```
rosrun image_view image_view image:=/mybot/camera1/image_raw
```
![Image view Tool ROS Gazebo](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/image_view_tool_ros_gazebo.jpg)

### Visualisation with RViz

Rviz is one of these fantastic tools that will make you love ROS. It's capable of visualizing many different kind of information in the same interface. To start rviz:
```
rosrun rviz rviz
```
At the bottom left of the window there is an “add” button which allows you to load visualization plugins. In the parameters of these plugins you generally have to define the topic name to which the plugin subscribes, this should be fairly straightforward. A Rviz configuration file is provided with the sources and started by default in the launch file.

Here is an example visualization with plugins for: the robot model, the 3D transforms TF, the camera Image, the odometry:

![Rviz visualisation with ROS Gazebo](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/rviz_visualisation_with_ros_gazebo.jpg)
---
# More Gazebo tutorials
## Launching gazebo
The standard Gazebo launch file is started using: 
```
roslaunch gazebo_ros empty_world.launch
```
This should start the simulator and open up a GUI window that looks like this: 
![empty_world.png](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/empty_world.png)

### Launch script explained
Looking at the gazebo_ros/launch/empty_world.launch, 
```xml
<launch>
  <!-- start gazebo with an empty plane -->
  <param name="/use_sim_time" value="true" />
  <node name="gazebo" pkg="gazebo_ros" type="gazebo" args="$(find gazebo_worlds)/worlds/empty.world" respawn="false" output="screen"/>
</launch>
```
The script simply starts the Gazebo executable with a default world file (empty.world). The world file is where you can customize basic features of the simulator, such as physics engine parameters, ground plane textures, lighting and etc. For most users, the standard world file loaded by empty_world.launch should suffice. The ROS parameter /use_sim_time triggers ROS time to use the simulation time in the /clock ROS topic published by gazebo rather than the system wall clock time.

## Creating and Spawning Custom URDF Objects in Simulation
### Spawning Custom Objects in Simulation
**Description**: Here we demonstrate how to create a simple box urdf model using the box geometric primitive and spawn it in a simulated empty world.
#### Start Simulation of an Empty World
Start an empty world simulation 
```
roslaunch gazebo_ros empty_world.launch
```
#### Create a Simple Box URDF
Create an URDF for an object and save it as object.urdf: 
```xml
<robot name="simple_box">
  <link name="my_box">
    <inertial>
      <origin xyz="2 0 0" />
      <mass value="1.0" />
      <inertia  ixx="1.0" ixy="0.0"  ixz="0.0"  iyy="100.0"  iyz="0.0"  izz="1.0" />
    </inertial>
    <visual>
      <origin xyz="2 0 1"/>
      <geometry>
        <box size="1 1 2" />
      </geometry>
    </visual>
    <collision>
      <origin xyz="2 0 1"/>
      <geometry>
        <box size="1 1 2" />
      </geometry>
    </collision>
  </link>
  <gazebo reference="my_box">
    <material>Gazebo/Blue</material>
  </gazebo>
</robot>
```
Here the origins of the inertial center, visual and collision geometry centers are offset in +x by 2m relative to the model origin. The box geometry primitive is used here for visual and collision geometry, and has sizes 1m wide, 1m deep and 2m tall. Note that visual and collision geometries do not always have to be the same, sometimes you want to use a simpler collision geometry to save collision detection time when running a dynamic simulation. The box inertia is defined as 1kg mass and principal moments of inertia i<sub>xx</sub>=i<sub>zz</sub>=1 kg\*m<sup>2</sup> and i<sub>yy</sub>=100 kg\*m<sup>2</sup>.

#### Spawn Model in Simulation
To spawn above URDF object at height **z** = 1 meter and assign the name of the model in simulation to be **my_object**:
```
rosrun gazebo_ros spawn_model -file `pwd`/object.urdf -urdf -z 1 -model my_object
```
![boxobjectinsimultaion](https://github.com/abinashmeher999/beginner_tutorials/blob/master/images/SpawningObjectInSimulation.png)
Here spawn_model from gazebo package is a convenience command-line tool for accessing gazebo spawning service **gazebo_ros/spawn_model**.

For detailed tutorials see [here](http://gazebosim.org/tutorials?tut=ros_roslaunch&cat=connect_ros)

To start working with gazebo follow complete these tutorials  

1. [Make a mobile robot](http://gazebosim.org/tutorials/?tut=build_robot)
1. [Attach Meshes](http://gazebosim.org/tutorials/?tut=attach_meshes)
1. [Add a sensor to your robot](http://gazebosim.org/tutorials/?tut=add_laser)
1. [Model Editor](http://gazebosim.org/tutorials?tut=model_editor&cat=model_editor_top)
1. [Building a World](http://gazebosim.org/tutorials?tut=build_world&cat=build_world)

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