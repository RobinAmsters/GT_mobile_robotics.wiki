# Exercise session 1 - Introduction and Dead Reckoning
This exercise session is comprised of two parts. The goal of the first part is to familiarize you with the hardware and software that we will be using for the exercise sessions. Next, we'll take a look at one of the very first (and most basic) localization methods: dead reckoning.  Your goal is to learn what this method actually is, what its limitations are and where we can or can’t use this method. You will also learn more about “error ellipses” and how to understand them.

## Preparation
In order to be productive during this exercise session, you will have to:

- Read the [getting started page](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/Getting-started)
- Read the [turtlebot toolbox documentation](https://github.com/RobinAmsters/GT_mobile_robotics/wiki/Turtlebot_GT)
- Study the part of “dead reckoning” of your course. Understanding the concept of error ellipses is important for this exercise session. An introductory text can be found on Toledo.
- Understand the basics of MATLAB functions and their difference compared to scripts
- Learn/revise the syntax in MATLAB: functions, if-statements, for-loops and while loops.

You can look at the [MATLAB documentation](http://nl.mathworks.com/help/)  for more information on the syntax. Just enter in the search field (top left corner, enter the name of the function you would like to get help for).

### Questions to hand in at the beginning of the lab
1.  What is the difference between a function and a script (regular MATLAB-file)?
2.  What function will you use to find out how far your robot has driven ?
3.  Draw the graph for an example ROS program. The goal of this program is to get data from an accelerometer, and record the times at which a collision occurs (i.e. the acceleration exceeds a certain threshold). Use the conventions for drawing a ROS graph.
4.  Let’s assume a 1D movement: you are moving at 1m/s and every second, you know that you have an error of +/- 0.1m. 
  1.  Draw the error “ellipses” of 3 steps (1 second between each step), starting from a certain intial position. 
  2.  Are these still error ellipses (Or are they something else) ?  
  3.  What can you conclude about your position after those 3 steps? And after 10 steps (no drawing required).

## Exercise 1
The first exercise is to make your Turtlebot drive for 2 meters in a straight line, after which it has to stop. You are not allowed to use the function *drive_straight*. You thus need two functions to fulfill this first task: you will need one to control the actuators of the robot (go straight forward or stop) and one to check the distance you have traveled. The general scheme will be something like this:

```matlab
s = 0;			% start distance is 0m
???				% Find the function to make the robot start driving
while s <= 2
	ds = ???	% check the distance the robot has driven
	s = s+ds; 	% add displacement to the total distance
end
???	     		% find the function to make the robot stop
```
You can find this skeleton code in the MATLAB file: *[Exercise\_1\_1.m](https://github.com/RobinAmsters/GT_mobile_robotics/blob/master/mobile_robotics/Session%201/Excercise_1_1.m)*.

## Exercise 2

Your next assignment is to write a control program for the robot to follow the pattern shown in figure below. You will certainly have to use the structure of the code you have developed in Exercise 1. Try to break down this pattern in different parts that are executed in order.

![](https://imgur.com/WizI4x9.png)

You can again find some skeleton code in the MATLAB file: *[Exercise\_1\_2.m](https://github.com/RobinAmsters/GT_mobile_robotics/blob/master/mobile_robotics/Session%201/Excercise_1_2.m)*.

## Exercise 3

In the first two exercises you made your robot follow a certain trajectory. Now we will take a look at how position estimates can evolve when using dead reckoning. Simulate different robot configurations with the file *[startup_config.m](https://github.com/RobinAmsters/GT_mobile_robotics/blob/master/mobile_robotics/Session%201/startup_config.m)*. This can be done by changing the variable *config\_ID* (a number from 1 to 3). What kind of errors do you see ? What is the difference between the different configurations ? Be sure to run the same configuration a few times (can be done by changing *n_loops*).

## Exercise 4
You now have a better idea of how dead reckoning introduces localization errors. The objective is now to make an estimate of the robot’s position, when the “error” (standard deviation) of your sensor is known. This enables you to track how uncertain your position estimate becomes over time. The final exercise is now to see the evolution of error ellipses when dead reckoning.

By executing *[startup_DeadReckoning](https://github.com/RobinAmsters/GT_mobile_robotics/blob/master/mobile_robotics/Session%201/startup_DeadReckoning.m)* at the same level then the toolbox folders, you will have a first impression of the error ellipses. By changing  the process noise matrix **V**, the shape of the current error ellipses will change.

![](https://imgur.com/ITIazSS.png) 

1. Why is the ellipse shifting in orientation with the default values?
2. Now take a really small variance on the angle, and change nothing to variance on the distance. Initially, the ellipse is nearly just an interval (no width, only heigth, like your preparation in 1D). Why is this not the case after the first turn?
