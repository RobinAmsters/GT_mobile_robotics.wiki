This page contains various bits of extra material. This is mostly meant as a reference for the maintainers of the robots.

# Modifications

A number of modifications have been made to the platform to make it more accessible to students:

1. The raspberry pi functions as an access point. The previous configuration was to have a central access point or to connect the robots to the KU leuven network. Due to slow and unstable connections, students now log onto the robots themselves. The robots show up as a wireless connection (like eduroam or campusroam). Each robot has a unique name for its access point (this can be changed in the file /etc/hostapd/hostapd.conf). When connected to the robot wifi, an SSH connection can be establised on the IP address '192.168.42.1'.  The computer itself will be assigned the IP address '192.168.42.4'. This was achieved by using [this guide](https://medium.com/@edoardo849/turn-a-raspberrypi-3-into-a-wifi-router-hotspot-41b03500080e) and [this guide](https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/ ).
2. The /etc/rc.local file was edited so that on boot:
   1. The access point services are started on boot
   2. A git pull is initiated for the full repository (in the root directory) and the core turtlebot3_GT (in the catkin workspace) repository
3. The turtlebot3_GT_bringup.launch file is started on boot with the robot_upstart package. Installation is easiest with package manager: `sudo apt-get install ros-kinetic-robot-upstart`
4. The raspberrypi boots without graphical interface by default. This can be changes with the raspi-config command. To start the graphical interface, use the command `startx`. 

## Aliases 

- eb='gedit ~/.bashrc'
- nb='sudo nano ~/.bashrc'
- sb='source ~/.bashrc'
- gs='git status'
- gp='git pull'
- cw='cd ~/catkin_ws'
- cs='cd ~/catkin_ws/src'
- cm='cd ~/catkin_ws && catkin_make'
- teleop='roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch'
- bringup='roslaunch turtlebot3_bringup turtlebot3_robot.launch'


## Removed packages

These were removed by the script: 'remove_packages.sh' (the user has to accept removal for each package)

- libreoffice
- minecraftpi
- scratch
- pluma 


- shotwell 
- thunderbird 
- hexchat 
- pidgin 
- youtube-dl 
- mate-dictionary 
- atril 
- sonic-pi 
- brasero 
- cheese 
- qjackctl 
- rhythmbox 
- vlc* 
- sense_* 


# Other

[Complete documentation by the manufacturer](http://turtlebot3.robotis.com/en/latest/)

[Complete assembly manual](https://drive.google.com/file/d/0B8u1-N9yBAQoOVZDZGI4dDNPdjQ/view)