*Under construction*

# Embedded Control Systems: Experiences

## Contents

1. [Guidelines](#Guidelines)  
2. [Instructions per session](#Sessions)  
3. [Assignment](#Assignment)  
   1. [Milestone 1: motor model identification](#M1)  
   2. [Milestone 2: speed control](#M2)  
   3. [Milestone 3: Distance control](#M3)  
   4. [Milestone 4: State estimator](#M4)  



<a name="Guidelines"/>

## Guidelines

- Be careful with the robots. These are brand new and a lot of time has gone into getting them ready for teaching. Accidents happen of course, but notify the lab responsible when these happen.
- Shutdown the robots properly after use. See the [getting started page](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/Getting-started#shutdown) for shutdown instructions.
- Make sure the robots are charging after use. Otherwise the next group might not be able use them. Charging instructions are on the [getting started](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/Getting-started#Charging) page as well.



<a name="Sessions"/>

## Instructions per session

During most sessions, you will be working on the [assignment](#Assignment) of the experiences. However, some sessions may be reserved for exercises that will help you gain insight in the necessary concepts.

- [Session 1: Introduction](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/Session_1)

<a name="Assignment"/>

## Assignment

The overall assignment of the experiences is to follow the spiral at campus Group T with your Turtlebot. The robot should keep a constant distance relative to the wall whilst it is driving. This assignment should be performed in groups of 2. In case the group of students is an odd number, then a group of 1 or 3 is allowed depending on the available number of robots. Grading will be slightly different larger / smaller group sizes.

Grading is based on a milestone system. This means that the overall assignment is broken up into parts, each of which can grant a percentage of your total grade. After completing one of these parts, the teacher will check your progress, and give a pass/fail on the current milestone. A pass allows you to progress to the next milestone, a fail means that your current work is not sufficient yet, and you should spend some more time on the current milestone. At the and of the project, you will present your work with a demonstration. Additionally, you are required to turn in a report.

The overall control loop is shown in the figure below, the following sections will explain the different parts in more detail.

![](../images/control_loop.png) 



<a name="M1"/>

### Milestone 1: Motor model identification

The Turtlebot is a differential-drive robot, which means it has two independently driven wheels on either side of the robot, and one caster wheel for stabilization. The servo motors have a built-in PID controller, which can regulate the speed of each individual wheel. Unfortunately, its response is not very good. It is therefore your job to improve it.

The very first sub-assignment consist of identifying a model for the DC motors + PID controllers on the robot, which you will consider as a single system. You will apply a step input and record the response of the system. From the step response, you can then derive the transfer function.

<a name="M2"/>

### Milestone 2: Speed control

#### 2.1 Wheel speed control

Once you have identified the transfer function of the motors, you can use it to design a controller. This controller takes as an input the speed of either the left or the right wheel, and outputs an actuator command such that the wheel speed follows the given reference. The next step is to translate this to a forward speed (v) and a rotational speed (w) of the robot. Your controller will then take v and w as an input, and internally translate this to commands to the left and right wheel. 

<a name="M3"/>

### Milestone 3: Distance control

The final part of the overall control loop is a controller that allows your robot to drive at a constant distance relative to the wall of the spiral. It will take LIDAR measurements as an input (which may have to be processed first) and return a forward and a rotational speed as an output. These speeds are then used as an input for the speed controller.

<a name="M4"/>

### Milestone 4: State estimator

You can control the speed of your motor based on just encoder measurements. However, sensors are not perfect. Inaccuracies can be reduced by including an estimator into your control loop. An estimator can filter noisy sensor values and include multiple sources of information, thus improving accuracy and robustness.

You can build the estimator either directly after implementing the speed controller, or at the end of the project. When including it at the end, you will control the distance based on odometry measurements only.

