****
# Exercise session 2 - Kalman filter
The goal of this exercise session is to look at some practical applications of a Kalman filter. In the first part, you will design a linear filter. You will also take a look at an Extended Kalman filter in the context of mobile robot localization.

## Preparation
In order to be productive during this exercise session, you will have to:

- Watch and understand the video lecture movies of lecture 2 and 3 provided on Toledo.
- Know and understand the multi-dimensional Kalman filter equations as described in the lecture
- Read the text about nonlinear Kalman filtering provided on Toledo.
- Install the MATLAB toolbox “rvctools” provided on Toledo.

### Questions to hand in at the beginning of the lab
1. Write down the Kalman filter equations, both the prediction and the measurement step.
2. Write down the covariance matrix of the noise on the position and velocity prediction step, knowing that the standard deviation is 0,1 [m] and 0,5 [m/s].
3. What is the dimension of the H matrix in the Kalman filter equations when there are 3 states, 2 measurement and 1 input ?
4. Write down the non-linear prediction model equation for a mobile robot with states x, y and theta.
5. Write down the non-linear measurement model equation for a mobile robot with range and angle measurements.

## Exercise 1
We want to design a Kalman filter that tracks the position/velocity of a truck on infinitely long straight rails. Initially the truck is stationary at position , then it starts moving with an unknown acceleration. 
We measure the position of the truck every  = 0,1 seconds, but these measurements are imprecise; we want to obtain an estimate of where the truck is and what its velocity is. 
We assume that between every time-step the truck undergoes a constant acceleration of  a = 0,1 [m/s²] . The process model uncertainty is normally distributed, with mean [0,0]  and standard deviations of 0,2 [m] and 0,1[m/s]  
At each time step, a noisy measurement of the true position of the truck is made. Let us suppose the measurement noise is also normally distributed, with mean 0 and standard deviation 0,05 [m/s].

1. Write down the prediction and measurement equations
2. Determine all the relevant matrices for the Kalman filter design: F, H, Q, R, x\_0, P\_0

## Exercise 2
Simulate the Kalman filter behavior using the template file “[ExerciseSession2_1.m](https://github.com/RobinAmsters/GT_mobile_robotics/blob/master/Mobile%20robotics%20-%20exercise%20sessions/Session%202/ExerciseSession2_1.m)” The input signal and the measurements are specified in the template. Try changing the measurement noise and make a comparison to dead reckoning.

## Exercise 3
Edit the file “[ExerciseSession2_2.m](https://github.com/RobinAmsters/GT_mobile_robotics/blob/master/Mobile%20robotics%20-%20exercise%20sessions/Session%202/ExerciseSession2_2.m)” to simulate a deadreckoning mobile robot with initial uncertainty on the positions of 1cm standard deviation and on the heading angle of 0,1 radians standard deviation.

1. Takes as initial state estimate on the position x=0,1 [m], y=0,5 [m] and the heading angle theta = 0,1 [rad].
2. Save the figure.

## Exercise 4
Edit the file “[ExerciseSession2_2.m](https://github.com/RobinAmsters/GT_mobile_robotics/blob/master/Mobile%20robotics%20-%20exercise%20sessions/Session%202/ExerciseSession2_2.m)” to simulate a prediction-correction Kalman filter for a mobile robot with:

1. The initial state estimate of the previous exercise
2. The uncertainty on the distance and bearing angle are 0,1 [cm] and 0,1 [rad].
3. Save the figure and compare it to the previous one.

## Exercise 5

In this final exercise we will use the Rurtlebot to build a map, and then localize ourselves on this map with a Kalman filter. The prediction step is based on odometry values, if we only used the prediction step, then this would be the same as dead reckoning. In the update step, laser scans are matched to the previously built map. This is done by a particle filter (more specifically, an adaptive monte carlo filter). In some regards it is similar to the Kalman filter, but for the purpose of this exercise session, you can look at it as a GPS. The pose values (position and orientation) from both odometry and particle filter are fused by a Kalman filter. In order 

1. Place your robot in an initial position that you can easily (approximately) remember and where you have some space to drive around.
2. Run the file 'build_map.m'. This will make your robot drive a square and map the environment. The map will be saved in your working directory as 'map.mat' You can change the size depending on the amount of free space you have.
3. Run the file 'KF_localization.m'. Should the map not be found, then you can either move it to the current working directory, or manually navigate to it and load it in your workspace.

Take a look at the output and compare the position estimates of dead reckoning, particle filter and Kalman filter. Try changing the parameters of the filter to see how the behaviour changes.

