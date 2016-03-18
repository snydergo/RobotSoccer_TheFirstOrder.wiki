# System Architecture and Artificial Intelligence Strategies
___
### Architecture Notes

  1) strategies will be chosen/changed depending upon the state of field, score, what positions the other teams bots play this will all be wrapped in a class called GameStatus which will be receiving a lot of input from vision code.
  
  2) Then depending on the GameStatus class that will be checked periodically (maybe each time a goal is scored) will decide whether it needs to switch the current strategy. Ej. We are ahead by a few points strategy changes to guarding goal and kicking ball to other side or when down taking a more aggressive strategy where both are attacking, etc.


### Classes to implement

**Vision Folder Classes**
* VisionData - class that grabs info from the Camera and translates it into userful information to send to Robot Code
* VisionCommunicator - class that handles handshakes and conveying of info to the Robot

**Robot Folder Classes**
* Control
* Calibrate - Class that makes sure the max speed for robot is calibrated correctly for better control of Robot
* MotorControl - actual control of motors and the communication between motors and Odroid. 
* GameStatus - Data Structure that contains all needed information about the field and opponent positions, This might need have two variables two variables to account for camera latency.
* Strategy - Contains class that represents strategies which implement multiple plays and positions
* Play - Plays that are made up of combination of skills to accomplish a task
* Skill - abilities of robot that use a variety of utility controls, ej dribble, shoot, pass, etc
* Utility - actual input and control that is put into the robot, ej turn, move forward, disengage kicker etc.

**Simulation Folder**
* All simulations grabbed from previous years.
* our actual simulation
* Current Strategies defense strategy 1stBot2ndBot_1stBot2ndBot offense strategy 
  - GoalAttackBall_BothSplitAttackGoal
  - GoalAttackBall_PassShoot
  - GoalAttackBall_ShootScreen
  - SplitGoal_GoalAttackBall
  - etc

### Implementation of ROS

### Path Planning

[Kapal path planning library](https://github.com/elben/kapal) for Python

### DEBUG OPTION FOR MAINCONTROL
 I added a debug option for maincontrol that you run in the cmd line that allows the user to input specific commands to the robot and see how the robot responds.

  1) when wanting to run MainControl put debug as argument param

       * rosrun robot_soccer MainControl debug 

  2) You need to start the subscriber that allows user input. You run this by running the debug subscriber. run the command that is below

       * rosrun robot_soccer debug

  3) The window that you ran the debug subscriber in will prompt you and ask you for the CMDTYPE and then the arguments that apply. If you want to exit the program you need to type q or quit in the CMDTYPE prompt