# Introduction
The robots that are used at group T are Turtlebots. These are the flagship robots of the robotic operating system.

## Turtlebot 3

## ROS

## Getting started
Flip the switch at the back of the Turtlebot to turn it on. 

### Establishing connection
Before you can make your robot do anything, you must first establish a connection between your computer and the onboard computer of the Turtlebot (which is a raspberry pi). In this scenario, your computer will be the 'master' or 'remote' pc, and the Turtlebot computer will be the 'slave'. 

#### On the Turtlebot (slave)
Execute the commands below in order while the robot is connected to a screen. If you are asked for a password, enter 'groupRBP'. While you are entering the password you will not see your cursor move, you will also see no stars or dots appear to indicate the number of letters you have typed. This is normal, just enter the password and press enter.

`sudo ifup wlan0`

`sudo service dnsmasq start`

#### On the remote PC (master)
Connect to the Turtlebot 3 wifi
Make an SSH connection to the raspberry pi with putty (IP: 192.168.42.1) or with the following terminal command:
`ssh rosberrypi@192.168.42.1`

Initialize a ROS master and the neccesary tutlebot nodes:

`roslaunch turtlebot3_bringup turtlebot3_robot.launch`

### Teleoperation 
You can test your connection by running the teleoperation example. On either the remote PC or on the raspberry pi run the following command:

`roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch`

This will allow you to control the Turlebot with your keyboard.