ECS

# Embedded Control Systems: Experiences

## Contents

1. [Guidelines](#Guidelines)  
2. [Instructions per session](#Sessions)  
3. [Assignment](#Assignment)  
   1. [Milestone 1: Vehicle model identification](#M1)  
   2. [Milestone 2: Vehicle control](#M2)  
   3. [Milestone 3: State estimator](#M4)  
   4. [Milestone 4: Autonomous navigation](#M5)  


<a name="Guidelines"></a>

## Guidelines

- Be careful with the robots. These are quite new and a lot of time has gone into getting them ready for teaching. Accidents happen of course, but notify the lab responsible when these happen.
- Shutdown the robots properly after use. See the [getting started page](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/Getting-started#shutdown) for shutdown instructions.
- Make sure the robots are charging after use. Otherwise the next group might not be able use them. Charging instructions are on the [getting started](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/Getting-started#Charging) page as well.


<a name="Sessions"></a>

## Instructions per session

During most sessions, you will be working on the [assignment](#Assignment) of the experiences. However, the first session is reserved for exercises that will help you get familiar with the robots.

- [Session 1: Introduction](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/Session_1)

<a name="Assignment"></a>

## Assignment

The overall assignment of the experiences is to follow the spiral at campus Group T with your Turtlebot. The robot should keep a constant distance relative to the wall whilst it is driving. This assignment should be performed in groups of 3.

Grading is based on a milestone system. This means that the overall assignment is broken up into parts, each of which can grant a percentage of your total grade. After completing one of these parts, the teacher will check your progress, and give a pass/fail on the current milestone. A pass allows you to progress to the next milestone, a fail means that your current work is not sufficient yet, and you should spend some more time on the current milestone. 

The overall control loop is shown in the figure below, the following sections will explain the different parts in more detail. 

![control loop](images/control_loop.png) 

<a name="M1"></a>

### Milestone 1: Vehicle model identification (10%)

The Turtlebot is a differential-drive robot, which means it has two independently driven wheels on either side of the robot, and one caster wheel for stabilization. The servo motors have a built-in PID controller, which can regulate the speed of each individual wheel. These wheel speeds can be translated to a forward speed (v) and rotational speed (w) of the robot. In this milestone you will derive a model for the vehicle. To this end, you must first record the step response, from which a model (e.g. a transfer function) can be derived.

<a name="M2"></a>

### Milestone 2: Vehicle control (30%)

#### 2.1 SISO controller (10 %)
Using the vehicle model from [M1](#M1), you can now design a controller. Initially, you can build a Single Input Single Output (SISO) controller. It should control the heading angle of the robot (theta) by applying a rotational speed. The forward speed can be kept constant. 

#### 2.2 MIMO controller (10 %)
In a second stage, you will expand the SISO controller to a Multiple Input Multiple Output (MIMO) controller. The wheel speed is no longer constant, and should follow a given reference as well. 

<!-- <a name="M3"></a> -->

#### 2.3: Simulated distance control (10 %)
The final part of the overall control loop is a controller that allows your robot to drive at a constant distance relative to the wall of the spiral. It will take LIDAR measurements as an input (which may have to be processed first) and return a forward and a rotational speed as an output. These speeds are then used as an input for the vehicle controller. Initially, system response can be simulated based on the vehicle model identified in [M1](#M1).

<a name="M3"></a>

### Milestone 3: State estimator - Kalman filtering (40%)
You can control the robot with just encoder measurements. However, sensors are not perfect. Inaccuracies can be reduced by including an estimator into your control loop. An estimator can filter noisy sensor values and include multiple sources of information, thus improving accuracy and robustness.

#### 3.1 Discretization and encoder estimastor (20%)
The Turtlebot gives data at discrete timesteps. At low speeds the sampling rate may be high enough that a continuous time model provides a satisfactory approximation. However, your controller will likely perform better with a discrete time model. By means of implementing the state estimator, a comparison can be made in terms of accuracy between previous methods and new resullts and consequently provide insights on Kalman filtering use cases.

#### 3.2 Fusion with LiDAR (20%)
Additionaly, the state estimator is extended with LiDAR data. As such, both encoder measurements and LiDAR measurements will be used to determine the estimated state of the vehicle.

<a name="M4"></a>

### Milestone 4: Autonomous navigation (20%)
At this point, you should have a robot that is capable of following the spiral walkway. This can be expanded further, to a robot drives autonomously from the ground floor to desired location. Different levels of autonomy are possible:
- The robot could always start at the entry of the spiral, could always start near the reception, or could start anywhere on the ground floor.
- The robot could stop only at a module, or any given room. 
- You could assume that no obstacles are present on the path, or you could try to implement some obstacle avoidance capabilities.


