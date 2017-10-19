**Under construction**
# Introduction

## Turtlebot 3
The robots that are used at group T are Turtlebots. We use the third iteration of this platform, more specifically the burger model. It is comprised of a few main components:

- **LIDAR** : on the very top of the Turlebot, you will find a 360° laser scanner. This sensor transmits a rotating laser. This laser reflects of nearby obstacles. By using the reflection time, distance to the obstacles can be obtained. These can be used to build a map of the environment.
- **Raspberry Pi**: underneath the LIDAR you will find a Raspberry Pi 3. This credit card-sized computer runs a special version of ubuntu linux. Since its introduction a few years ago, the Raspberry Pi has gained incredible popularity among hobbyists and researchers due to its small size, low cost and power use. Its most usefull in applications that need a computer, but not a huge amount of processing power. On the Turtlebot, its job is to read out the data from the and communicate this with a 'master' pc, which does the actual computations.
- **OpenCR**: just above the battery and the motors, you will find the hardware control board. It contains an onboard IMU with a three axis accelerometer, gyroscope and magnetometer. Its main function is to connect the raspberry pi, the motor and the sensors.
<img src="images/TB3_burger.png" width="750" />

The Turtlebot 3 is a very new platform. Pre orders started shipping in june of 2017. As such there might be a few bugs that have to be worked out. If you have any problems, take a look at the [frequently asked questions](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/FAQ). This documentation is kept brief, but you can find much more information on the [official wiki](http://turtlebot3.robotis.com/en/latest/). If none of your questions were answered, you can always ask the lab responsible or you can [submit an issue](https://github.com/RobinAmsters/GT_mobile_robotics/issues).

## ROS
The turlebot is the flagship robot of the [robotic operating system](http://www.ros.org/).  ROS is an open-source, meta-operating system used in robotics research and industry. It combines the efforts of researchers around the world, so that others have to spend less time 'reinventing the wheel'. It provides functionality like hardware abstraction, localization, navigation, visualization and much more in a communication infrastructure that is easy to scale. ROS is truly a godsend for research and teaching. Prior to it's introduction, researchers and teachers had to first select hardware, build a robot, write drivers for the sensors and motors before they could even begin to think about higher level applications such as navigation. An enormous amount of time was spent solving the same problems. Today, one can simply buy one of the many [ROS-enabled robots](http://robots.ros.org/) and get started right away! ROS is often used in robotics research, but also has a branch that is focussed on [industrial robots](http://rosindustrial.org/) industrial robots. In these courses you will therefore learn skills that can help you in your future robotics career.

ROS works via a publisher-subscriber interface. Programs are broken up into smaller units called 'nodes'. Example functionalities of a node are: reading data from a sensor, computing a trajectory or estimating a location. Nodes communicate with each other trough 'topics'. A node can make information available by 'publishing' it on a topic. This information is made available in the form of a 'message' (which is wat the data formats in ROS are called). Another node can then 'subscribe'. Publishing nodes don't care if anyone subscribes to the topic, they just make the information available. Likewhise a subscribing node doesn't necessarily know if anything has been published. This approach allows you to modularly build your program and abstract a number of layers.

![](images/publish_subscribe_concept.png) 

# Getting started

## Dowloading the files
You can download all the files in this repository as a .zip file. This will download the wiki as well, which might be usefull as you will not be able to access the internet while you are connected to the Turtlebot. The documentation is written as markdown files, which you can view offline with a markdown viewer such as [markdownpad](http://markdownpad.com/) (for windows) or [remarkable](https://remarkableapp.github.io/)  (for linux). 

![](images/download_files.jpg)

## Installing the software
The required software depends on the subject you are taking:

- **Mobile robotics**: As this course only has three lab sessions, we will use a simplified software setup. You will need MATLAB, if you do not already have this installed then follow the instructions on the [ICTS page](https://icts.kuleuven.be/sc/software/matlab). You will also need to have the Robotics System Toolbox installed. To install this when your MATLAB install is already complete, go to the tab 'apps', select 'get more apps' and look for the robotics system toolbox in the search bar. 

- **Embedded control systems**: This course requires a full installation of ROS. First you will have to install [ubuntu](https://help.ubuntu.com/community/Installation/FromUSBStickQuick). We will use the 'kinetic' distribution of ROS, installation instructions can be found [here](http://wiki.ros.org/kinetic/Installation/Ubuntu). 

# Establishing connection
Before you can make your robot do anything, you must first establish a connection between your computer and the onboard computer of the Turtlebot (which is a raspberry pi). In this scenario, your computer will be the 'master' or 'remote' pc, and the Turtlebot computer will be the 'slave'. 

### On the Turtlebot (slave)
Flip the switch at the back of the Turtlebot to turn it on. Execute the commands below in order while the robot is connected to a screen. If you are asked for a password, enter 'groupRBP'. While you are entering the password you will not see your cursor move, you will also see no stars or dots appear to indicate the number of letters you have typed. This is normal, just enter the password and press enter.

`sudo ifup wlan0`

`sudo service dnsmasq start`

### On the remote PC (master)
Connect to the Turtlebot 3 wifi
Make an SSH connection to the raspberry pi with putty (IP: 192.168.42.1) or with the following terminal command:
`ssh rosberrypi@192.168.42.1`

Initialize a ROS master and the neccesary tutlebot nodes:

`roslaunch turtlebot3_bringup turtlebot3_robot.launch`

## Teleoperation 
You can test your connection by running the teleoperation example. On either the remote PC or on the raspberry pi run the following command:

`roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch`

This will allow you to control the Turlebot with your keyboard.