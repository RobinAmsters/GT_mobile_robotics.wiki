## Frequently occurring problems

### Cannot connect to ROS master
```
Error using Turtlebot_GT (line xx)
Cannot connect to ROS master at http://192.168.42.1:11311. Check the specified address or hostname.
```
This error signifies that MATLAB cannot connect to the ROS master on the turtlebot. Check that:
- You are connected to Turtlebot_xx wifi
- You typed 'bringup' via SSH or putty 
- The bringup command is still running (no cursor in terminal)

If all of the above solutions fail, try stopping (CTRL+C) and restarting the ROS master on the Turtlebot.

### Undefined function or variable 

```
Undefined function or variable 'xxx'
```

Make sure that:

- All variables are declared before they are called in your code
- All required files are on your MATLAB search path path


### Getter functions work, but not setter functions
If you are able to receive data with the get_xxx functions (e.g. get_battery_voltage()) but you can't send data to the robot with the set_xxx functions (e.g. set_wheel_speeds), try turning of your firewall. If you have a full installation of ROS on your computer, then make sure the environment variables ROS_HOSTNAME and ROS_MASTER_URI are not set to localhost. It is recommended to set these to 192.168.42.4. Also make sure that in your ipv4 settings, the method is set to 'automatic (DHCP)'.


### Other problems

If you encounter a problem which has not been answered here, you can [submit an issue](https://github.com/RobinAmsters/GT_mobile_robotics/issues).