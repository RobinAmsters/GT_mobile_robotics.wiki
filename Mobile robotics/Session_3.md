**Under construction**
# Exercise session 3 - Path planning + Reactive navigation
The goal of the firsy part of this exercise session is to quickly see the differences between 4 popular path planning methods: Bug2, distance transform, Voronoi Diagram and D* (Dstar). Each of those path planners have their advantages and disadvantages in different situation. After this session, you should be capable of differentiating the 4 path planning methods and know their applications.

In the second part you will implement a robust planning algorithm for a robot to complete a simple task: follow a wall. This can be done without the knowledge of the location of the robot and without a map of the environment. The robot is programmed in such a way that it can react when certain events takes place, for example a collision with the wall.

## Preparation
In order to be productive during this exercise session, you will have to:

- Read in the specific part of theory in the added document (Navigation_Corke.pdf).
	- 5 – intro
	- 5.1 Reactive Navigation
	- 5.2 Map-Based Planning (not 5.2.4)
- Have the Toolbox ‘rvctools’ available on your computer
- Learn / rehearse the Finite-state machine programming method
- Learn the syntax in MATLAB for: switch cases and Boolean operations (or, and)

### Questions to hand in at the beginning of the lab
1. Given the map shown in the figure below. Try to implement the 4 different path planning algorithms.
a. Which algorithm will take this terrain change into account ?
b. Try to find different scenarios were the “roughness” of this terrain plays a role.
c. Which of these path planning methods will result in the longest/shortest path?

![](../images/environment_preparation_session_3.png) 

1. Write a simple case switcher which as result will display every second the numbers 1 to 3. The display command for each number should of course be in the 3 different cases.
2. Draw the simple Finite State Machine of a vending machine. The machine should at least expect coins before giving a soda! 

## Exercise 1
This first exercise consist of experimenting with each path planner individually. Try to use the same start and destination position to enhance the different strategies of each path planner. Follow the instructions on the pop up messages and command window, those interfaces will help you through the different parts of the MATLAB program. Note that at the end of each path planner, you will get computational time and the length of the calculated paths. Do not close any window !
The time lapse given after each path planning computation should not be compared between each other, the simple reason is that they are not written in the same language. 
startup_PathPlanning is located in rvctools (Corke simulation library). Run it to start !
### Bug2
1. Try a few different start and destination position with the Bug2 path planning. Try to formulate the simple strategy that this path planning uses.
### Distance transform
2. Use the distance transform algorithm. What is the strategy behind this path planning? Also, examine the 3D plot that is given to you at the end. How could you interpret the z-axis of this plot? Can you also determine from this the strategy of this path planning algorithm? 
### Voronoi
3. Use the Voronoi Diagram algorithm. What is the strategy behind this path planning?
#### D*
4. Finally, try out the D* algorithm. This algorithm is a bit more complex, because you can put different cost of crossing a unit square in this planner. If you take the default values of a terrain crossing cost, this planner will give you exactly the same path as the distance transform. But this algorithm becomes more interesting when you can recalculate a planning, given a change in the terrain cost.
a. Try making a large change in the map. Make a rectangle on the current path a high cost value, or a rectangle outside the path a small so that it can potentially change the optimal path. Note that you will have to charge the path planner again if you want to undue a change in terrain cost, all changes are added and saved until you quite a specific path planner. What can you conclude on the path planning time?
b. Try making a small modification (negligible impact on the current optimal path, extreme example, set cost to default!). What can you conclude on the path planning time?

## Exercise 2
Now that you have analyzed the individual path planner and understand their basic strategy, let’s take a step further and compare them in a real life situation!
1. Compare the Voronoi, D* and Distance transform path planning. Analyze their “behavior” with the known obstacles. What potential dangerous situation (with respect to the obstacles) could take place? Could you think of a solution to overcome this problem? Is there one of the 3 path planner which isn’t influenced by this problem? 
2. What possible dangerous situation could take place using the Voronoi diagram during localization ? (Tip: think about the sensors needed for localization, in a large room)
3. The Distance transform and the D* algorithm generally have the same path as output. Can you imagine a situation where using the D* algorithm becomes more interesting than the distance transform? Which capability should the robot have to apply this?

## Exercise 3
A security firm has hired you as main engineer to develop a new security robot. This robot has to guard a certain perimeter, by following a continuous wall. It has to be capable to find a wall and then just keep following it. Because this robot has to be able to be used at different places, you can’t program a certain path. The only thing you can be sure of is that there are no walls or obstacles inside the perimeter you have to guard. Because this is merely a test phase, this security firm has given you an iRobot Roomba, which the CEO used until now as a vacuum cleaner for his office. 
A programmer has already written a new set of functions for you, available in MATLAB code 1.  It is your job now to combine these functions, in a state machine (the switch case in MATLAB) and to find the logical relationship between all those function, to achieve this desired wall following behavior. Each functions represents a state in which the robot can enter. All states should be used.

''' MATLAB
function finite_state_machine(Roomba)
%% Parameters
currentState='findWall';
v=$;
r=$;
omega=$;
while true
    $$$ % update all needed sensors
    pause(0.015);
    switch currentState
        
        case 'findWall'
             $$$
             
             if $$$                     
                currentState=$$$; % if true, apply this state next cycle
             else
                currentState=$$$; % else, apply this state next cycle
             end
        
        case 'turnCCW'
             $$$
             if ???
                currentState='???';
             else
                currentState='???';
             end
        
        case 'goForward'
            $$$
            if ???
                currentState='???';
            elseif ???
                currentState='???';
            else
               currentState='???';
            end
            
        case 'lostWall'
            $$$
            if ???
                currentState='???';
            elseif ???
                currentState='???';
            else
                currentState='???';
            end
            
        otherwise
            setFwdVelRadius(Roomba,0,inf)
            disp('error, unknown state, break'); % this will never happen...
            break;
    end
end
end
'''

## Exercise 4
The last assignment of this exercise session, is to implement the control program you have written in Exercise 1 on the real Roomba, using the RoombaCommunicationToolbox. You will have to add a few lines of code to make your control program work. See the manual for the RoombaCommunicationToolbox for more information about the difference between those two toolboxes.