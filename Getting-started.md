# Establishing connection
# On the raspberry pi
Execute the commands below in order while the robot is connected to a screen. If you are asked for a password, enter 'groupRBP'. While you are entering the password you will not see your cursor move, you will also see no stars or dots appear to indicate the number of letters you have typed. This is normal, just enter the password and press enter.

`sudo ifup wlan0`

`sudo service dnsmasq start`

# On the remote PC
Connect to the Turtlebot 3 wifi
Make an SSH connection to the raspberry pi with putty (IP: 192.168.42.1) or with the following terminal command:
`ssh rosberrypi@192.168.42.1`

Initialize a ROS master and the neccesary tutlebot nodes:

`roslaunch turtlebot3_bringup turtlebot3_robot.launch`