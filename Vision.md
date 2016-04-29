# Vision & State Estimation
___

The vision code uses simple color segmentation to find the ball and both of the robots on field. The code is too slow unless it is multithreaded. There is a file called gamecontrol.cpp which has a control class that publishes parameters to the vision code. This allows us to dynamically change color of our jerseys and our field position without having to restart any code. That gives us an advantage over other teams that have to restart their code every time it changes. The ball and robots are detected by their colors which gives a potential for false positives. 

There is an options that can be get with the game controller that allows you to listen to the commands being issued the robots and draw them on the screen. I can not overemphasize the usefulness of this for debugging. You can also dynamically change the wether or not the picture is shown which may help with latency. However since we multithreaded the code latency has not been an issue. 

In order to calibrate the vision code you need use CenterField and CalibrateField. 
- CalibrateField will look for two green objects on the field and give you the distance in pixels. Your job is to measure the distance in cm and then put that in the parameters.cpp file under the pcmPerPixelConversionFactor variable. 
- CenterField just returns the center of the field based on the circle detection and displays it in pixels. This is also put in the parameters.cpp file under the fieldCenter_px variable.
