# Contents
1. [Introduction](#Introduction)  
2. [Getting started](#Start)  
   1. [Downloading the files](#Download)  
   2. [Installing the software](#Install)  
   3. [Establishing connection](#Connect)  
3. [Shutdown](#Shutdown)  
4. [Charging the battery](#Charging)  

<a name="Introduction"/>

# Introduction

## Turtlebot 3
The robots that used at group T are Turtlebots. This is the flagship robot for the Robotic Operating System (ROS). We use the third iteration of this platform, more specifically the burger model. It is comprised of a few main components:

- **LIDAR** : on the very top of the Turlebot, you will find a 360° laser scanner. This sensor transmits a rotating laser, which reflects of nearby obstacles. By using the reflection time, the distance to obstacles can be obtained. These distances can be used to, for example, build a map of the environment.
- **Raspberry Pi**: underneath the LIDAR you will find a Raspberry Pi 3. This credit card-sized computer runs a special version of ubuntu linux. Since its introduction a few years ago, the Raspberry Pi has gained incredible popularity among hobbyists and researchers due to its small size, low cost and power use. It is most usefull in applications that need a computer, but not a large amount of processing power. On the Turtlebot, its job is to read data from the sensors and communicate this with a 'master' pc, which does the actual computations.
- **OpenCR**: just above the battery and the motors, you will find the hardware control board. It contains an onboard IMU with a three axis accelerometer, gyroscope and magnetometer. Its main function is to connect the raspberry pi to the motors and the sensors, and to provide power to the components.
  <img src="images/TB3_burger.png" width="750" />

The Turtlebot 3 is a very new platform. Pre orders started shipping in june of 2017. As such there might still be a few bugs that have to be worked out. If you have any problems, take a look at the [frequently asked questions](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/FAQ). This documentation is kept brief, but you can find much more information on the [official wiki](http://turtlebot3.robotis.com/en/latest/). If none of your questions were answered, you can always ask the lab responsible or you can [submit an issue](https://github.com/RobinAmsters/GT_mobile_robotics/issues).

## ROS
The Turtlebot is powered by the [robotic operating system](http://www.ros.org/).  ROS is an open-source, meta-operating system used in robotics research and industry. It combines the efforts of researchers around the world, so that others have to spend less time 'reinventing the wheel'. It provides functionality like hardware abstraction, localization, navigation, visualization and much more in a communication infrastructure that is easy to scale. ROS is truly a godsend for research and teaching. Prior to it's introduction, researchers and teachers had to first select hardware, build a robot, write drivers for the sensors and motors before they could even begin to think about higher level applications such as navigation. An enormous amount of time was spent solving the same problems. Today, one can simply buy one of the many [ROS-enabled robots](http://robots.ros.org/) and get started right away! ROS is often used in robotics research, but also has a branch that is focused on [industrial robots](http://rosindustrial.org/). In these courses you will therefore learn skills that can help you in your future robotics career.

ROS works via a publisher-subscriber interface. Programs are broken up into smaller units called '*nodes*'. Example functionalities of a node are: reading data from a sensor, computing a trajectory or estimating a location. Nodes communicate with each other trough '*topics*'. A node can make information available by '*publishing*' it on a topic. This information is made available in the form of a '*message*' (which is what the data formats in ROS are called). Another node can then '*subscribe*'. Publishing nodes don't care if anyone subscribes to the topic, they just make the information available. Likewise a subscribing node doesn't necessarily know if anything has been published. This approach allows for a modular buildup of your program and abstraction of a number of layers. The connections between different nodes can be visualized in a graph. Nodes are drawn as ellipses, and topics are drawn as rectangles.

![](images/publish_subscribe_concept.png) 



## Software setup

The mobile robotics courses at Group T are too limited to make use of a full ROS installation. This would require learning the basics of Linux, python or c++ and finally ROS itself. To reduce this steep learning curve, some abstraction layers have been built on top of ROS.

![](images/TB_GT_software.png) 

Both your computer and the raspberry pi on the Turtlebot have an operating system (OS). In the case of your PC, this is most likely windows, although Linux is supported in our courses as well. macOS is not supported, but experience learns us that it can work as well. The OS of the raspberry pi is a lightweight distribution of Linux, which is required to run ROS. 

The [Robotics System Toolbox](https://nl.mathworks.com/products/robotics.html) together with the [Turtlebot Support Package](https://www.mathworks.com/hardware-support/turtlebot.html) enables you to write control programs for the Turtlebot with MATLAB. In the background, MATLAB will run a process similar to a  '*roscore*' (central process that manages nodes and topics) on your pc. This roscore will connect to the roscore on the pi, which acts as a slave. One additional layer has been built on top of the Robotics System Toolbox, which is tailor made for Group T courses. This layer is called TB_tools, and documentation can be found on [the wiki](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/Turtlebot_GT).

After booting the raspberry pi, you need to start a '*roscore*' once before you can connect to it on your PC, as this does not happen automatically. You will need a special program that lets you execute terminal commands on the pi from your PC (this process is explained in more detail in the next section).

Finally, there exists also a toolbox which we will only use for simulation purposes. This toolbox is called *rvctools*, and is used extensively in the book *robotics vision and control* by Peter Corke. Some of the exercises and lectures for the mobile robotics course are also based on this book. 

<a name="Start"/>

# Getting started

<a name="Download"/>

## Downloading the files
The latest version of all code and documentation can be found on this repository. You can download all the files in this repository as a .zip file. Periodically, copies will be uploaded to Toledo as well.

![](images/download_files.jpg)

Alternatively, you can clone this repository with the following git command (linux or mac after [installing git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)):

`git clone https://github.com/RobinAmsters/GT_mobile_robotics`

You can clone all submodules with the --recursive option:

`git clone --recursive https://github.com/RobinAmsters/GT_mobile_robotics` 

This will download the wiki as well, which might be useful as you will not be able to access the internet while you are connected to the Turtlebot. The documentation is written as markdown files, which you can view offline with a markdown viewer such as [typora](https://typora.io/).

<a name="Install"/>

## Installing the software

Because of the many abstraction layers, some setup is required before you can get started with the robots. Besides the toolboxes that you can download from the repository or on Toledo, the following software is required :

- **MATLAB**. If you do not already have this installed then follow the instructions on the [ICTS page](https://icts.kuleuven.be/sc/software/matlab). 

- **'Robotics System Toolbox'**: To install this when your MATLAB install is already complete, go to the tab 'apps', select 'get more apps' and look for the robotics system toolbox in the search bar. Deselect all options in 'Filter by Type' on the left hand side if you cannot find it:

  ​

   ![](images/filter_by_type.jpg)

  ​

  Verify that you still have a license if you installed the toolbox a while ago (for example together with your MATLAB install last year). You can use the following code in your command window to verify this:

  ```matlab
  license('checkout','Robotics_System_Toolbox')
  ```

  If the result is 1, then your installation is ok. If not, you have to renew your license. To do this, go to your 'home' tab and select 'help'. From the dropdown menu, select 'licensing' -> 'update current licenses'. Click the 'update' button in the dialog window that appears and click 'yes' when asked to  override the existing license.

- **'Robotics System Toolbox Support Package for TurtleBot based Robots'.** Installation is similar to the Robotics System Toolbox.

- '**Robotics System Toolbox Interface for ROS Custom Messages**': Installation is initially similar to the other two MATLAB toolboxes. After installing the toolbox itself, you need to generate some MATLAB files that will allow you to process the non-standard ROS messages from the Turtlebot. You only need to do this process once.

  ![](images/msg_gen.jpg)

  1. Make sure all files from the 'common' directory located in the 'GT_mobile_robotics' folder are on you MATLAB search path (right click in the folder navigation window on the left -> add to path -> selected folders and subfolders)
  2. Run the file 'generate_messages.m' located in the 'common' folder. You will get some orange warnings, this is normal and you can ignore them.
  3. Follow the steps in the MATLAB command window:
     1. Edit the javaclasspath.txt file (you can open it by clicking on the name in the command window) and add the file location printed below the first step.
     2. Add the custom message folder to the MATLAB path (permanently) by executing the two commands below the second step.
     3. Restart MATLAB and verify that you can use the custom messages.  If the command `rosmsg('show','turtlebot3_msgs/SensorState')` does not give an error, then you did everything correctly.

  To check if installation of the built-in toolboxes was done correctly, go to apps -> more apps and search for 'robotics system toolbox'. If you see a green arrow with the word 'installed' at the toolbox picture, then installation was successful. 

  ![](images/toolboxes.jpg)


- Finally, if you are using windows as your operating system, you will also need the program **[putty](http://www.putty.org/)** to establish an SSH connection.

When starting MATLAB, check that the required files that you downloaded on github or Toledo (TB_tools, exercise templates and possibly rvc_tools) are on your MATLAB search path. Navigate to the top most directory by using the folder view on the right -> right click -> add to path -> selected folders and subfolders.  

<a name="Connect"/>

## Establishing connection
Before you can make your robot do anything, you must first establish a connection between your computer and the raspberry pi of the Turtlebot.  In this scenario, your computer will be the 'master' or 'remote' pc, and the Turtlebot computer will be the 'slave'.  

1. Slide a battery between the wheels and connect it to the OpenCR board.
2. Flip the switch at the back of the Turtlebot to turn it on. 
3. On the remote PC (master) connect to the Turtlebot 3 wifi (password = groupRBP)
4. Make an SSH connection:
   1. Open a putty window and connect to IP address 192.168.42.1
   2. username: rosberrypi
   3. password: groupRBP
5. Start a rosmaster on the pi by typing the following command in the putty window: `bringup`
6. You can test your connection by running a launchtest file. See the [TB_tools](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/Turtlebot_GT) documentation for more information. 


<a name="Shutdown"/>

# Shutdown

It is very important that you shutdown the Turtlebots correctly!  Failing to do so might cause the SD card to become corrupted. Which means you can't use the robot for at least an hour (and will greatly annoy your lab responsible). Fortunately, shutting down your robot properly is quite easy:

1. Shutdown any processes that might be running in any putty windows. Don't just close the window! You first need to shutdown the process by pressing control+C. When your cursor is blinking, you will know that you have properly stopped the proces. You can then close all windows except one.

2. In the putty window that is still open, type the command below. If you are asked for a password, type **groupRBP**. Mind the capital letters! You will not see any stars appearing when you start typing like you may be used to. Your keys are being registered though, so just type the password and press enter.

   `sudo shutdown now` 

3. A few seconds after the LIDAR stops spinning, it is safe to turn off the robot with the switch at the back.

<a name="Charging"/>

# Charging

## How to charge the battery
The robot will make a warning sound when the battery is low. Use the included charger mounted on the side of the Turtlebot to charge the battery.

Alternatively, you can keep using the Turtlebot by connecting the power supply directly to the robot. If you'll be using the robot mostly stationary for a while, its advised to use this method, as the batteries don't last very long.
<img src="images/direct_power.jpg" width="350" />

## How to remove the battery
Should you need to remove the battery, disconnect it form the robot first. Then, pull out the bracket and take the battery out.
![](images/battery_removal.jpg)

The battery has two connectors. One for the robot, and one for the charger.
![](images/battery_connectors.jpg)


