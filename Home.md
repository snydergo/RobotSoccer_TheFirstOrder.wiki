# Welcome to the The First Order wiki!
---
## ECEN 2016 Senior Project: Robot Soccer

This wiki will hopefully serve as a record of our team's technical development, design process, observations, and meeting notes. This project builds heavily off of the ECEN junior core and provides an opportunity to combine many different disciplines in a single project. For this project the responsibilities have been divided into roughly four different categories.

### Division of Labor

[[Mechanical Systems|Mechanical Systems]]   
[[Motion Control|Motion Control]]   
[[Vision & State Estimation|Vision]]   
[[System Architecture & Artificial Intelligence Strategies|Architecture & Strategy]]   

### Team Meeting Minutes

[[Week 1: Orientation|Week 1]]      
[[Week 2: Initialization|Week 2]]   
[[Week 3: Simulation|Week 3]]   
[[Week 4: Prototyping|Week 4]]   

### Important Links
* Odroid
  - [layout](http://dn.odroid.com/5422/ODROID-XU3/Schematics/XU4_HIGHTOPSILK.png)
  - [Block Diagram and Schematic](http://odroid.com/dokuwiki/doku.php?id=en:xu4_hardware)
* Logic Converters
  - [Layout](http://cdn.sparkfun.com/datasheets/BreakoutBoards/Logic_Level_Bidirectional.pdf)
  - [Lookup Guide](https://learn.sparkfun.com/tutorials/bi-directional-logic-level-converter-hookup-guide)
* RoboClaw Motors
  - [User Manual](http://www.rhydolabz.com/documents/roboclaw_user_manual.pdf)
  - [Other Resources](http://www.rhydolabz.com/index.php?main_page=product_info&products_id=2084)

### Architecture Notes

  1) strategies will be chosen/changed depending upon the state of field, score, what positions the other teams bots play this will all be wrapped in a class called GameStatus which will be receiving a lot of input from vision code.
  
  2) Then depending on the GameStatus class that will be checked periodically (maybe each time a goal is scored) will decide whether it needs to switch the current strategy. Ej. We are ahead by a few points strategy changes to guarding goal and kicking ball to other side or when down taking a more aggressive strategy where both are attacking, etc.


Classes to implement

**Vision Folder Classes**
* VisionData - class that grabs info from the Camera and translates it into userful information to send to Robot Code
* VisionCommunicator - class that handles handshakes and conveying of info to the Robot

**Robot Folder Classes**
* Control
* Calibrate - Class that makes sure the max speed for robot is calibrated correctly for better control of Robot
* MotorControl - actual control of motors and the communication between motors and Odroid. 
* GameStatus - Data Structure that contains all needed information about the field and opponent positions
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




