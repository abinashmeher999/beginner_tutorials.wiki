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

##
A little desciption

Task to do
```
code blocks to execute
```
again little descriptions
```
and corresponding code
```