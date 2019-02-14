The Robotic Operating System (ROS) is not an actual operating system. It is technically middleware, which means it sits on top of a base operating system. This means that ROS can theoretically be installed on a range of systems running [ubuntu](http://wiki.ros.org/kinetic/Installation/Ubuntu), [debian](http://wiki.ros.org/kinetic/Installation/Debian),  [OSX](http://wiki.ros.org/kinetic/Installation/OSX/Homebrew/Source) or even [windows](http://wiki.ros.org/Installation/Windows). However, the latter two are rather experimental and not recommended. Best results are obtained with a full Linux install (which can run alongside another operating system on a dual boot. You will then be asked which operating system you want to start every time you start your computer). Alternatively, you can also make use of a virtual machine. This is a computer program that simulates a computer, and can run programs inside it.

## Installing Ubuntu

If you have not yet done so, linux must be installed first. If you are completely new to both Linux and ROS, we recommend that you install Ubuntu 16.04 with ROS kinetic alongside your usual operating system. These versions are the latest 'long term support' or LTS versions. Which means that they should be more stable than the most recent releases. **Update** currently, we are migrating to Ubuntu 18 and ROS melodic (latest LTS versions). This migration is not yet complete, but you can ask Robin about the current status if this page has not yet been updated: robin.amsters@kuleuven.be

To install Ubuntu:

1. First, download Ubuntu itself on the [official download page](https://www.ubuntu.com/download/desktop)
2. Next, follow along with the tutorial on the [Ubuntu website](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-desktop#0)

Following installation, you may want to take some time to get acquainted with this new operating system. You can follow a short introductory course on [codeacademy](https://www.codecademy.com/learn/learn-the-command-line) to get started. Additionally, this wiki also has a page on [linux basics](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/Linux-basics)

## Installing ROS 

To install ROS, you have two main options:

1. For a manual installation, follow the instructions on the [ROS wiki](http://wiki.ros.org/kinetic/Installation/Ubuntu)

2. For an automatic installation, open a terminal (either by clicking the terminal icon in the launcher, or by using the keyboard shortcut ctrl-alt-T), copy the following commands on after the other and press enter between commands:

   1. `sudo apt-get update`

   2. `sudo apt-get upgrade`

   3. ```bash
      $ wget https://raw.githubusercontent.com/ROBOTIS-GIT/robotis_tools/master/install_ros_kinetic.sh && chmod 755 ./install_ros_kinetic.sh && bash ./install_ros_kinetic.sh
      ```

**NOTE: ** the word 'sudo' sometimes comes in front of other commands. This signifies that the command is to be run as 'superuser' (sometimes also referred to as 'root privileges'). This is somewhat comparable to administrator privileges on windows. However, prefacing a command with 'sudo' will allow you to do virtually everything, such as deleting all system files, thus rendering your operating system useless. So don't  just use it for everything!

## Installing Anaconda

If you will be using python as a programming language, it is recommended to install the [Anaconda python distribution](https://www.anaconda.com/), this will take care of a lot of dependencies later on. Because ROS is mostly built on python 2.7 rather than 3.6, make sure you install the older version. You can download Anaconda [here](https://www.anaconda.com/download). After downloading the installer, following the instructions on [this page](https://docs.anaconda.com/anaconda/install/linux). 

## Additional dependencies

Anaconda contains most of the python packages that you might need. For ROS, however, a few additional packages are required. We will install these with 'pip', the package manager for python. Open a terminal and run the following commands:

`pip install rospkg`

`pip install catkin_pkg`

`pip install defusedxml`

`pip install netifaces`

### Turtlebot dependencies 

Some additional packages are required for interaction with the Turtlebot. If you don't plan to use a Turtlebot, then the following steps are not required.

```bash
sudo apt-get install ros-kinetic-joy ros-kinetic-teleop-twist-joy ros-kinetic-teleop-twist-keyboard ros-kinetic-laser-proc ros-kinetic-rgbd-launch ros-kinetic-depthimage-to-laserscan ros-kinetic-rosserial-arduino ros-kinetic-rosserial-python ros-kinetic-rosserial-server ros-kinetic-rosserial-client ros-kinetic-rosserial-msgs ros-kinetic-amcl ros-kinetic-map-server ros-kinetic-move-base ros-kinetic-urdf ros-kinetic-xacro ros-kinetic-compressed-image-transport ros-kinetic-rqt-image-view ros-kinetic-gmapping ros-kinetic-navigation ros-kinetic-interactive-markers 
```

The final class of packages has to be installed in a workspace. Make sure you have a catkin workspace (see Tutorial 1 on how to make one) and clone the Turtlebot 3 repositories:

```bash
cd ~/catkin_ws/src/
git clone https://github.com/ROBOTIS-GIT/turtlebot3_msgs.git
git clone https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git
git clone https://github.com/ROBOTIS-GIT/turtlebot3.git
cd ~/catkin_ws && catkin_make
```

### Turtlebot network setup

The Turtlebots from group T are set up to show as wireless access point. Establishing a connection is as simple as selecting the robot from the list of wireless connections, and typing the password ('groupRBP'). Before starting a roscore, make sure that the bashrc file of both your PC and the Turtlebot are setup correctly. This file contains a number of instructions that get executed every time a new terminal is opened. Therefore we can define the IP addresses required to establish a ROS master-slave configuration here. You can set everything up with the following instructions:

1. Flip the switch at the back of the Turtlebot to turn it on.

    1. On the remote PC (master) connect to the Turtlebot 3 wifi  by selecting it from the list of wireless connections in the top right corner of your screen (password = groupRBP) . It can take a few minutes for the robot to show in the available wireless connections.  ![](images/TB_wifi.png)

2. Next, find out your own IP address with `ifconfig` and write it down for later. You should get an output similar to the picture below: ![](http://emanual.robotis.com/assets/images/platform/turtlebot3/software/network_configuration2.png) 

3. Establish an SSH (secure shell) connection:
    1. Open a terminal and type: ssh rosberrypi@192.168.42.1
    2. When prompted for a password, type: *groupRBP*. Unlike most applications, you will not see any symbols while typing the password. However, the keys are still being registered. So type the password and hit enter.
    3. If you are asked to add rosberrypi to the list of known hosts, type 'yes' and press enter
    4. If everything went as expected, the user in the terminal should have changed. All your commands should now be preceded by *'rosberrypi@rosberrypi'*. Any command you now type in this terminal is executed on the raspberry pi.

4. Edit the .bashrc file of both your PC and the Turtlebot with the command ```sudo nano ~/.bashrc``` according to the configurations below. The passwords of the ROS workshop PC's and raspberry pi's are ROS and groupRBP, respectively (pay attention to the capital letters). ![network configuration]

  1. If you do not need a connection to the Turtlebot then the following configuration applies. Make sure you reset your .bashrc when you are no longer connected to a Turtlebot, otherwhise a `roscore` will no longer start! 

     ```bash
      ROS_MASTER_URI=http://localhost:11311
      ROS_HOSTNAME=localhost 
     ```

  2. If you do require communication with the Turtlebot, then use the following configuration: 

![](http://emanual.robotis.com/assets/images/platform/turtlebot3/software/network_configuration.png)

5. Finally, make sure to source the .bashrc file after making any changes:

```bash
source ~/.bashrc
```
