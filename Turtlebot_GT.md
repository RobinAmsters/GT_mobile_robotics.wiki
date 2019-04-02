# Contents

1. [Introduction](#Introduction)  
2. [Launchtest](#Launchtest)  
3. [stop_robot](#Stop)  
4. [Turtlebot_GT](#TB_GT)  
   - <a href="#get_battery_voltage">get_battery_voltage</a>
   - <a href="#get_encoder_counts">get_encoder_counts</a>
   - <a href="#get_linear_angular_velocity">get_linear_angular_velocity</a>
   - <a href="#get_imu">get_imu</a>
   - <a href="#get_odometry">get_odometry</a>
   - <a href="#get_scan">get_scan</a>
   - <a href="#set_wheel_speeds">set_wheel_speeds</a>
   - <a href="#set_linear_angular_velocity">set_linear_angular_velocity</a>
   - <a href="#set_linear_velocity_radius">set_linear_velocity_radius</a>
   - <a href="#drive_straight">drive_straight</a>
   - <a href="#drive_straight">drive_arc</a>
   - <a href="#turn_angle">turn_angle</a>
   - <a href="#stop">stop</a>



<a name="Introduction" />

# Introduction

The MATLAB Robotics System Toolbox already lowers the barrier to entry for robotics programming considerably. It enables communication to ROS-based robots without the need for a full installation of ROS on your computer. This means that you don't need a separate partition, and don't have to learn Linux. However, it still requires knowledge of ROS, which can take a while to master. Therefore, an additional MATLAB toolbox was developed for this course called '*TB_tools*'. This toolbox sits on top of the Robotics System Toolbox, and provides an additional layer of abstraction. With this abstraction comes some restriction though, as functionality is much more limited. However, it contains everything you need for the courses at group T. Below you will find documentation for the files in the toolbox. It is good practice to end your program with:

```matlab
rosshutdown
```

This will properly shutdown the ROS master on your PC.

<a name="Launchtest" />

# Launchtest files

Inside the toolbox you will find two files to test the configuration of your robot. The file '*launchtest_robot.m*' will check if communication between MATLAB, the raspberry pi and the motors of the robot is working properly. Your robot will drive forwards for a number of seconds, so make sure it is in a safe location !  The file '*launchtest_LIDAR.m*' will test if you can communicate with the LIDAR sensor. The robot will not drive this time. Instead, you will see the distance measurements in a plot.

<a name="Stop" />

# stop_robot

Sometimes your program will encounter an error while your robot is still driving. Should the program be stuck in an infinite loop, you can stop its execution by pressing control+c is the command window (you might have to do this a few times or hold the keys down for a while). Then, you can type stop_robot in the command window to set all the speeds of the robot to 0. 

<a name="TB_GT" />

# Turtlebot_GT

The main functionality of the toolbox is contained inside this class definition. You can make a new Turtlebot object with the following lines of code:
```matlab
ip = '192.168.42.1';            % IP addres of the turlebot
turtlebot = Turtlebot_GT(ip);
```

Below you will find documentation for the different functions. This documentation can also be accessed with the MATLAB help function. For example:

```matlab
help turtlebot.drive_straight
```

will show documentation for the drive_straigth function. 

<a name="Properties" />

## Properties

The Turlebot_GT class has a number of useful properties:

- ip: IP address of the robot. By default this should be 192.168.42.1
- turtlebot: turtlebot object from the MATLAB ROS toolbox. You can use this to access the functions from the Turtlebot Support Package, but you will rarely need those.
- vel_pub: publisher object for the ''/cmd_vel' topic
- vel_msg:  Twist message that gets published by the velocity publisher
- odom_prev: Previous position
- sensor_sub: Subscriber to sensor state
- timeout: Number of seconds to wait for ros messages
- R: Wheel radius [m], default = 0.033 m
- B: Wheelbase [m], default = 0.16 m
- tick_to_rad: Conversion factor for ticks to radians [rad/tick], default = 0.001533981 rad/tick
- w_max: maximum rotational speed [rad/s], default = 2.5 rad/s. Requesting a higher speed will result in the output being saturated and a warning being raised. 
- v_max: maximum forward speed [m/s], default = 0.2 m/s. Requesting a higher speed will result in the output being saturated and a warning being raised.

You can access any of these properties after making a Turtlebot_GT object. For example to access the wheel radius:

```matlab
ip = '192.168.42.1';          
turtlebot = Turtlebot_GT(ip);
R = turtlebot.R
```

<a name="Functions" />

## Functions 

Besides properties, the Turtlebot_GT class also comes with a number of built in functions that you can use to send or receive data to and from the robot.

<a name="get_battery_voltage" />

###  get_battery_voltage

Return battery voltage of the Turtlebot

**Usage**: V_battery = turtlebot.get_battery_voltage()

**Inputs**:

- None

**Outputs**:

- V_battery = battery voltage [V]

<a name="get_encoder_counts" />

### get_encoder_counts

Returns left and right encoder counter values with timestamp. This timestamp is expressed in [UNIX time](https://en.wikipedia.org/wiki/Unix_time).   WARNING: occasionally this value, which is an 12 bit integer, overflows. Causing very large discontinuities in wheel speed calculations

**Usage**: [enc_left, enc_right, time] = turtlebot.get_encoder_counts()

**Inputs**:

- None

**Outputs**:

- enc_left = left encoder counter value [tics]
- enc_right = right encoder counter value [tics]
- time = message timestamp converted to UNIX time [s]

<a name="get_imu" />

### get_imu
Returns the angle as measured by the gyroscope

**Usage**: [theta] = turtlebot.get_imu(turtle)

**Inputs**:

- None

**Outputs**:
- theta = heading angle [rad]

<a name="get_odometry" />

### get_odometry

Return distance driven and angle turned since the last call to this function. 

**Usage:** [ds,dth] = turtlebot.get_odometry()

**Inputs**:
   - None

**Outputs:**
   - ds = Distance driven since the last function call in meters. This is defined as: $ds = \sqrt{dx^2 + dy^2}$. With $dx$ and $dy$ the distance traveled along the x- and y-axes, respectively.
   - dth = Angle turned around the vertical axis since the last function call in radians.


<a name="get_linear_angular_velocity" />

### get_linear_angular_velocity

Return measured linear and angular velocity (based on encoder tics)

**Usage:** [v, w, time] = turtlebot.get_linear_angular_velocity()

**Inputs**:
   - None

**Outputs**:

   - v = forward velocity along direction of turtlebot [m/s]
   - w = angular velocity around vertical [rad/s]
      	- time = message timestamp converted to UNIX time [s]

<a name="get_scan" />

### get_scan

Get data from laser scanner.

**Usage:** [scan] = turtlebot.get_scan()

**Inputs**:
- None

**Outputs:**
- scan = Laser scan measurements in a struct with fields 'Ranges' [360×1 double] and 'Angles' [360×1 double]. Ranges are expressed in meters, Angles are expressed in radians.

**Example**:
```matlab
scan = turtlebot.get_scan();                % Get LIDAR scan data
[x,y]=pol2cart(scan.Angles,scan.Ranges);    % Convert to Carthesian coordinates
scatter(x,y);                               % Plot coordinates
```

<a name="set_wheel_speeds" />

### set_wheel_speeds

Set the rotational speed of the left and right wheel

**Usage:** turtlebot.set_wheel_speeds(W_R, W_L)

**Inputs:**

- W_R = rotational speed of right wheel [rad/s]. A positive value results in clockwise rotation. A negative value results in counterclockwise rotation.

- W_L = rotational speed of left wheel [rad/s]. A positive value results in clockwise rotation. A negative value results in counterclockwise rotation.

**Outputs:**

- None

<a name="set_linear_angular_velocity" />

### set_linear_angular_velocity

Moves robot by setting a forward velocity and an angular velocity.

**Usage:** turtlebot.set_linear_angular_velocity(v,w)

**Inputs:**
- v = linear velocity along the X-axis of the robot in meters per second. A positive velocity makes the robot drive forwards. A negative velocity makes the robot drive backwards. Maximum speed is 0.2 m/s.
- w = angular velocity around the Z-axis of the robot in radians per second. A positive velocity makes the robot turn counterclockwise. A negative velocity makes the robot turn clockwise.

**Outputs:**
- None

<a name="set_linear_velocity_radius" />

### set_linear_velocity_radius

Moves robot by setting a forward velocity and a turning radius.

**Usage:** turtlebot.set_linear_velocity_radius(v, r)

**Inputs:**
- v = linear velocity along the X-axis of the robot in meters per second. A positive velocity makes the robot drive forwards. A negative velocity makes the robot drive backwards. Maximum speed is 0.2 m/s.
- r = turning radius around the Z-axis of the robot in meters. A  positive radius makes the robot turn counterclockwise.  A negative radius makes the robot turn clockwise. 

**Outputs:**
- None

<a name="drive_straight" />

### drive_straight

Let the robot drive a fixed distance in a straight line at a certain speed.

**Usage:** turtlebot.drive_straight(distance, speed)

**Inputs:**
- distance = distance to travel in meters.
- speed = speed at which to drive in meters per second. A positive velocity makes the robot drive
  forwards. A negative velocity makes the robot drive backwards. Maximum speed is 0.2 m/s.

**Outputs:**
- None

<a name="drive_arc" />

### drive_arc

Let the robot drive a fixed arc segment at a certain speed.

**Usage:** turtlebot.drive_arc(speed, angle, r)

**Inputs:**
- speed = speed at which to drive in meters per second. A positive velocity makes the robot drive forwards. A negative velocity makes the robot drive backwards. Maximum speed is 0.2 m/s.
- angle = angle of arc segment to turn in radians
- r = radius of the arc in meters. A positive radius makes the robot turn counterclockwise. A negative radius makes the robot turn clockwise.

**Outputs:**
- None

<a name="turn_angle" />

### turn_angle

Let the robot turn a fixed angle at a certain angular speed

**Usage**: turn_angle(turtle, angle, angular_speed)

**Inputs**:

- angle = angle to turn in radians
- angular_speed = speed at which to turn in radians per second. A positive velocity makes the robot turn counterclockwise. A negative velocity makes the robot turn clockwise.

**Outputs:**

- None

<a name="stop" />

### stop

Set all speeds of the robot to zero. 

**Usage:** turtlebot.stop()

**Inputs:**
- None

**Outputs:**
- None
