# TB_tools documentation

The MATLAB Robotics System Toolbox already lowers the barrier to entry for robotics programming considerably. It enables communication to ROS-based robots without the need for a full installation of ROS on your computer. This means that you don't need a separate partition, and don't have to learn Linux. However, it still requires knowledge of ROS, which can take a while to master. Seeing there are only three lab sessions in the mobile robotics course, an additional MATLAB toolbox was developed for this course called '*TB_tools*'. This toolbox sits on top of the Robotics System Toolbox, and provides an additional layer of abstraction. With this abstraction comes some restriction, though, as functionality is much more limited. However, it contains everything you need for this course. Below you will find documentation for the files in the toolbox. It is good practice to end your program with:

```matlab
rosshutdown
```

This will properly shutdown the ROS master on your PC.

## Launchtest files

Inside the toolbox you will find two files to test the configuration of your robot. The file '*launchtest_robot.m*' will check if communication between MATLAB, the raspberry pi and the motors of the robot is working properly. Your robot will drive forwards for a number of seconds, so make sure it is in a safe location !  The file '*launchtest_LIDAR.m*' will test if you can communicate with the LIDAR sensor. The robot will not drive this time. Instead, you will see the distance measurements in a plot.

## stop_robot

Sometimes your program will encounter an error while your robot is still driving. Should the program be stuck in an infinite loop, you can stop its execution by pressing control+c is the command window (you might have to do this a few times or hold the keys down for a while). Then, you can type stop_robot in the command window to set all the speeds of the robot to 0. 

## Turtlebot_GT

The main functionality of the toolbox is contained in this class definition. You can make a new turtlebot object by:
```matlab
ip = '192.168.42.1';            % IP addres of the turlebot
turtlebot = Turtlebot_GT(ip);
```

Below you will find documentation for the different functions.

- <a href="#get_odometry">get_odometry</a>
- <a href="#get_scan">get_scan</a>
- <a href="#set_linear_angular_velocity">set_linear_angular_velocity</a>
- <a href="#set_linear_velocity_radius">set_linear_velocity_radius</a>
- <a href="#drive_straight">drive_straight</a>
- <a href="#drive_straight">drive_arc</a>
- <a href="#stop">stop</a>

<a name="get_odometry" />

### <u>get_odometry</u>

Return distance driven and angle turned since the last call to this function.

**Usage:**
[ds,dth] = turtlebot.get_Odometry()

**Inputs**:
   - None

**Outputs:**
   - ds = Distance driven since the last function call. This
         is defined as: ds = sqrt(dx^2 + dy^2). With dx and
         dy the distance traveled along the x- and y-axes,
         respectively.
   - dth = Angle turned around the vertical axis since the
         last function call.
        <a name="get_scan" />

### <u>get_scan</u>

Get data from laser scanner.

**Usage:**
[scan] = turtlebot.get_scan()

**Inputs**:
- None

**Outputs:**
- scan = Laser scan measurements in a struct with field
  'Ranges' [360×1 double] and 'Angles' [360×1 double].

**Example**:
```matlab
scan = turtlebot.get_scan();                % Get LIDAR scan data
[x,y]=pol2cart(scan.Angles,scan.Ranges);    % Convert to Carthesian coordinates
scatter(x,y);                               % Plot coordinates
```
<a name="set_linear_angular_velocity" />

### <u>set_linear_angular_velocity</u>

Function to apply a linear and angular velocity to the robot

**Usage:**
turtlebot.set_linear_angular_velocity(v,w)

**Inputs:**
- v = linear velocity along the X axis of the robot [m/s].
  A positive velocity makes the robot drive forwards. A
  negative velocity makes the robot drive backwards.
  Maximum speed is 0.2 m/s.
- w = angular velocity around the Z axis of the robot
  [rad/s]. A positive velocity makes the robot turn
  counterclockwise. A negative velocity makes the robot
  turn clockwise.

**Outputs:**
- None

<a name="set_linear_velocity_radius" />

### <u>set_linear_velocity_radius</u>

Moves robot by setting a forward velocity and turning radius.

**Usage:**
turtlebot.set_linear_velocity_radius(v, r)

**Inputs:**
- v = linear velocity along the X axis of the robot [m/s].
  A positive velocity makes the robot drive forwards. A
  negative velocity makes the robot drive backwards.
  Maximum speed is 0.2 m/s.
- r = turning radius around the Z axis of the robot [m]. A 
  positive radius makes the robot turn counterclockwise. 
  A negative radius makes the robot turn clockwise. 

**Outputs:**
- None

<a name="drive_straight" />

### <u>drive_straight</u>

Let the robot drive a fixed distance at a certain speed

**Usage:**
turtlebot.drive_straight(distance, speed)

**Inputs:**
- distance = distance to travel in meters.
- speed = speed at which to drive in meters per second.
  A positive velocity makes the robot drive
  forwards. A negative velocity makes the robot
  drive backwards. Maximum speed is 0.2 m/s.

**Outputs:**
- None

<a name="drive_arc" />

### <u>drive_arc</u>

Let the robot drive a fixed distance at a certain speed.

**Usage:**
turtlebot.drive_arc(speed, angle, r)

**Inputs:**
- speed = speed at which to drive in meters per second.
  A positive velocity makes the robot drive
  forwards. A negative velocity makes the robot
  drive backwards. Maximum speed is 0.2 m/s.
- angle = angle of arc segment to turn in radians
- r = radius of the arc in meters. A positive radius makes
  the robot turn counterclockwise. A negative radius
  makes the robot turn clockwise.

**Outputs:**
- None

<a name="stop" />

### <u>stop</u>

Set all speeds of the robot to zero

**Usage:**
turtlebot.stop()

**Inputs:**

- None

**Outputs:**

- None