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
4. Write down the non-linear prediction model for a mobile robot with states x, y and theta.
5. Write down the non-linear measurement model for a mobile robot with range and angle measurements.

## Exercise 1
We want to design a Kalman filter that tracks the position/velocity of a truck on infinitely long straight rails. Initially the truck is stationary at position , then it starts moving with an unknown acceleration. 
We measure the position of the truck every  = 0,1 seconds, but these measurements are imprecise; we want to obtain an estimate of where the truck is and what its velocity is. 
We assume that between every time-step the truck undergoes a constant acceleration of  a = 0,1 [m/s²] . The process model uncertainty is normally distributed, with mean [0,0]  and standard deviations of 0,2 [m] and 0,1[m/s]  
At each time step, a noisy measurement of the true position of the truck is made. Let us suppose the measurement noise is also normally distributed, with mean 0 and standard deviation 0,05 [m].

1. Write down the prediction and measurement equations
2. Determine all the relevant matrices for the Kalman filter design: F, H, Q, R, x\_0, P\_0
3. Simulate the Kalman filter behavior using the template file “[ExerciseSession2_1.m](https://github.com/RobinAmsters/GT_mobile_robotics/blob/master/mobile_robotics/Session%202/ExerciseSession2_1.m)” The input signal and the measurements are specified in the template. Try changing the noise matrices, the initial conditions and make a comparison to dead reckoning.

## Exercise 2
We want to track the position and altitude of an aircraft flying over a military base, using a ground-based radar. Radars work by emitting radio waves or microwaves. Anything in the beam's path will reflect some of the signal back to the radar. By timing how long it takes for the reflected signal to return it can compute the slant distance to the target. Slant distance is the straight line distance from the radar to the object. 20 times per second, we get a measurement from this sensor, which is normally distributed with a standard deviation of 5 meters. Planes passing the compound, generally have an altitude of around 1000 meters, and fly by at speeds around 270 km/h.

For the process model uncertainties, assume a standard deviation of 0.05 on position and/or velocities. A standard deviation of 0.1 meters applies to altitudes.

1. Write down the prediction and measurement equations
2. Design an extended Kalman filter to estimate the state of the system. Add the measurement model to the file "[radar_model.m](https://github.com/RobinAmsters/GT_mobile_robotics/blob/master/mobile_robotics/Session%202/radar_model.m)"
3. Simulate the Kalman filter behavior using the template file “[ExerciseSession2_2.m](https://github.com/RobinAmsters/GT_mobile_robotics/blob/master/mobile_robotics/Session%202/ExerciseSession2_2.m)” The input signal and the measurements are specified in the template. Try changing the noise matrices and the initial conditions.



## Exercise 3
Edit the file “[ExerciseSession2_3.m](https://github.com/RobinAmsters/GT_mobile_robotics/blob/master/mobile_robotics/Session%202/ExerciseSession2_3.m)” to simulate a deadreckoning mobile robot with initial uncertainty on the positions of 1cm standard deviation and on the heading angle of 0,1 radians standard deviation.

1. Takes as initial state estimate on the position x=0,1 [m], y=0,5 [m] and the heading angle theta = 0,1 [rad].
2. Save the figure.

## Exercise 4
Edit the file “[ExerciseSession2_3.m](https://github.com/RobinAmsters/GT_mobile_robotics/blob/master/mobile_robotics/Session%202/ExerciseSession2_3.m)” to simulate a prediction-correction Kalman filter for a mobile robot with:

1. The initial state estimate of the previous exercise
2. The uncertainty on the distance and bearing angle are 0,1 [cm] and 0,1 [rad].
3. Save the figure and compare it to the previous one.
