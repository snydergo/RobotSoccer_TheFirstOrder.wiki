# Welcome to the The First Order wiki!
---
## ECEN 2016 Senior Project: Robot Soccer

This wiki will hopefully serve as a record of our team's technical development, design process, observations, and meeting notes. This project builds heavily off of the ECEN junior core and provides an opportunity to combine many different disciplines in a single project. For this project the responsibilities have been divided into roughly four different categories.

### Division of Labor

[[Mechanical Systems|Mechanical Systems]]   
[[Motion Control|Motion Control]]   
[[Vision & State Estimation|Vision]]   
[[System Architecture & Artificial Intelligence Strategies|Architecture & Strategy]]   

### running executables
- run vision: rosrun robot_soccer RobotVision src/robot_soccer/vision/robot_vision/param.json
- run AI: rosrun robot_soccer MainControl
- run controller: rosrun robot_soccer subscriber_CtrlMsg.py
- connect to odroid: ssh odroid@192.168.1.34
- run Gazebo: roslaunch walle soccer.launch
-- if it Gazebo doesn't work you may need to restart the terminal

### Team Development Documentation

[[Functional Design Specifications|FSD]]   
[[Concept Selection|Concept Selection]]   

### Important Links
* Odroid
  - [layout](http://dn.odroid.com/5422/ODROID-XU3/Schematics/XU4_HIGHTOPSILK.png)
  - [Block Diagram and Schematic](http://odroid.com/dokuwiki/doku.php?id=en:xu4_hardware)
* Logic Converters
  - [Layout](http://cdn.sparkfun.com/datasheets/BreakoutBoards/Logic_Level_Bidirectional.pdf)
  - [Lookup Guide](https://learn.sparkfun.com/tutorials/bi-directional-logic-level-converter-hookup-guide)
* RoboClaw
  - [User Manual](http://www.rhydolabz.com/documents/roboclaw_user_manual.pdf)
  - [Other Resources](http://www.rhydolabz.com/index.php?main_page=product_info&products_id=2084)
* Faulhaber Motors
  - [User Manual](https://fmcc.faulhaber.com/resources/img/EN_IE2-1024_DFF.PDF)
  - [Technical Info](https://fmcc.faulhaber.com/resources/img/EN_TECHNICAL_INFORMATION.PDF)
  - [Main Page](https://fmcc.faulhaber.com/details/overview/PGR_4745_13831/PGR_13831_13812/en/GLOBAL/)
* Step-Down voltage Regulators
  - [Main Page](https://www.pololu.com/product/2110)
  - [Data Sheet](http://www.robotshop.com/media/files/pdf/datasheet-2110.pdf)