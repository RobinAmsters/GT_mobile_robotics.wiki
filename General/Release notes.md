## Release notes

Current version: v1.2

**02-04-2020** (v1.2):

- Add simulator examples

**31-10-2019** (v1.1):

- Add/fix exercises mobile robotics

**10-5-2019** (v1.0):

- Add Gazebo simulation files
- uupdate wiki
- return time with velocities
- add get_imu

**12-11-2018** (v0.3):

- Improved documentation of functions
- Added script to export documentation to pdf

**27-02-2018** (v0.22): 

- Improvements: 
  - Return ROS timestamp in get_encoder_counts for more consistent speed calculations. 
  - Limit speed setting functions to maximum speed. Raise warning and saturate if maximum speed is exceeded.

**22-02-2018** (v0.21): 

- Bug fixes: 
  - files in common/turtlebot3_msgs are now in sync with the files on the Turtlebot. New message generation with the script *generate_messages.m* is required. The functions 'get_battery_voltage' and 'get_encoder_counts' will then work.

**13-02-2018** (v0.2): Updated for Embedded control systems

**30-11-2017** (v0.11): Added Kalman filter and path planning session files

**11-09-2017** (v0.1): Initial version for mobile robotics