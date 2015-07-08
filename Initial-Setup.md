# Installing Ubuntu
## Download
Download Ubuntu 14.04 disk image by following instructions from [here](http://www.ubuntu.com/download/desktop)

## Dual boot Windows
Follow the instructions from [here](http://www.everydaylinuxuser.com/2013/09/install-ubuntu-linux-alongside-windows.html) to install Ubuntu alongside Windows 8.

## Setting the Proxy
- Press the windows key. This will open up a search bar.
- Type "Network" in it. Click the first icon that shows "Network".
- This should bring you to the Network settings window. You will see three options on the left of the window.
    - Wireless
    - Wired
    - Network Proxy
- Select network proxy and from the dropdown menu that shows "None" on the pane, select manual.
- Enter the IP address(ask this from your project supervisor) and the port(which is usually 8080) and click on "Apply system wide".
- Enter your password.

---
# Installing ROS
## Configure your Ubuntu repositories
Configure your Ubuntu repositories to allow "restricted," "universe," and "multiverse." You can [follow the Ubuntu guide](https://help.ubuntu.com/community/Repositories/Ubuntu) for instructions on doing this.

> GUI-based repository management is normally accomplished via "Software Sources". This interface can be accessed via several methods. For the latest versions of Ubuntu, the easiest way is to go through the "Ubuntu Software Center". Open the software center, then from the Edit menu select "Software Sources". You will have to enter your password to change settings in this window.

## Setup your sources.list
Setup your computer to accept software from packages.ros.org. ROS Indigo ONLY supports Saucy (13.10) and Trusty (14.04) for debian packages.
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```

## Set up your keys
```bash
sudo -E apt-key adv --keyserver hkp://pool.sks-keyservers.net --recv-key 0xB01FA116
```
Keys are important for authentication of the package.

## Installation
First, make sure your Debian package index is up-to-date:
```bash
sudo apt-get update
```
> If you are using Ubuntu Trusty 14.04.2 and experience dependency issues during the ROS installation, you may have to install some additional system dependencies.

> **Do not install these packages if you are using 14.04, it will destroy your X server:**

>        sudo apt-get install xserver-xorg-dev-lts-utopic mesa-common-dev-lts-utopic libxatracker-dev-lts-utopic libopenvg1-mesa-dev-lts-utopic libgles2-mesa-dev-lts-utopic libgles1-mesa-dev-lts-utopic libgl1-mesa-dev-lts-utopic libgbm-dev-lts-utopic libegl1-mesa-dev-lts-utopic

> **Do not install the above packages if you are using 14.04, it will destroy your X server**  
> Alternatively, try installing just this to fix dependency issues:*

>       sudo apt-get install libgl1-mesa-dev-lts-utopic

> For more information on this issue see this [answers.ros.org thread](http://answers.ros.org/question/203610/ubuntu-14042-unmet-dependencies/) or this [launchpad issue](https://bugs.launchpad.net/ubuntu/+source/mesa-lts-utopic/+bug/1424059)

### Desktop-Full Install
> Indigo uses Gazebo 2 which is the default version of Gazebo on Trusty and is recommended. If you need to upgrade to Gazebo 3 see [these instructions](http://wiki.gazebosim.org/wiki/Install/Gazebo_and_ROS#Gazebo_3.x_series) about how to upgrade the simulator.

>       sudo apt-get install ros-indigo-desktop-full
or [click here](apt:ros-indigo-desktop-full?refresh=yes)

## Initialize rosdep
Before you can use ROS, you will need to initialize `rosdep`. `rosdep` enables you to easily install system dependencies for source you want to compile and is required to run some core components in ROS.
```bash
sudo -E rosdep init
rosdep update
```

## Environment setup
It's convenient if the ROS environment variables are automatically added to your bash session every time a new shell is launched:
```bash
echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## Getting rosinstall
rosinstall is a frequently used command-line tool in ROS that is distributed separately. It enables you to easily download many source trees for ROS packages with one command.

To install this tool on Ubuntu, run:
```bash
sudo apt-get install python-rosinstall
```

## Installing Gazebo 4
Execute out the following commands on the terminal  
```bash
codename=`lsb_release -sc`
sudo sh -c "echo \"deb http://packages.osrfoundation.org/gazebo/ubuntu ${codename} main\" > /etc/apt/sources.list.d/gazebo-latest.list"
wget  http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
sudo apt-get update
sudo apt-get remove ros-${ROS_DISTRO}-simulators libsdformat1

sudo apt-get install gazebo4 ros-${ROS_DISTRO}-gazebo4-ros-pkgs ros-${ROS_DISTRO}-gazebo4-ros-control

sudo apt-get install ros-${ROS_DISTRO}-desktop ros-${ROS_DISTRO}-perception
```

The following packages can also be installed if needed (optional)  
```bash
sudo apt-get install ros-${ROS_DISTRO}-controller-manager ros-${ROS_DISTRO}-ackermann-msgs ros-${ROS_DISTRO}-effort-controllers ros-${ROS_DISTRO}-joint-state-controller ros-${ROS_DISTRO}-map-server ros-${ROS_DISTRO}-robot-pose-ekf
```

add the following line to `~/.bashrc` if not already there  
```bash
source /usr/share/gazebo/setup.sh
```

## Tutorials
Now, to test your installation, please proceed to the [ROS Tutorials](http://wiki.ros.org/ROS/Tutorials).

Read: Beginner level 1-6, 8 and 11-17.
## Setting up bashrc
After setting up the ROS workspace, add the path to the `src` folder in the workspace to the ROS_PACKAGE_PATH

Add this line to your `~/.bashrc`
```bash
export ROS_PACKAGE_PATH=/<path to workspace>/src:$ROS_PACKAGE_PATH

```

---
# Git and Github
## Installing git
Install git by
```bash
sudo apt-get install git
```
## Configure git
Set your name
```bash
git config --global user.name "Firstname Lastname"
```
Set your email id
```bash
git config --global user.email emailname@example.com
```
## Creating a github account
Setup a free personal account on [github.com](https://github.com/join).

## Forking the repository
Fork the repository(make your own copy) by clicking the fork button on the upper right corner of the repository page

## Cloning the repository
After your fork is created(username/reponame), look at the link given in the right hand side of the page below "HTTPS clone url". Copy that url and execute this at the path where you want to download the code
```bash
git clone <url that you got>
```

## Tutorials
Practice using git with Github from our [git-sandbox](https://github.com/AGV-IIT-KGP/git-sandbox). This step is extremely important. *It is **MANDATORY** to finish the task before moving further*.
