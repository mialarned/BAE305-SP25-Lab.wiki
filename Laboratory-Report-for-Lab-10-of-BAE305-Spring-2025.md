# Laboratory Report for Lab 10 of BAE305 Spring 2025
# Lab 10 - Python and AI: Surrender Your Data to Our Future AI Helpers 
* By: Mia Larned and Cooper Correa 
* April 23,2025


# Summary
The purpose of Lab 10 

# Materials
One Redboard, One Ultrasonic Sensor, Two Motors, One Motor Driver, One Battery Pack, 3 Triple A Batteries, One Computer Running Arduino IDE, Velcro, One Binder Clip, Two Wheels

# Assembly Procedures

1) The robot/car circuit remains assembled from the last lab, and Arduino IDE is opened and PID_v2 Library is installed.

1.1 In Arduino IDE, Library Manager is opened and PID_v2 is downloaded. 

2) The robot sketch used in the previous labs is opened and modified.

2.1 The PID_v2 library is included in the code using "#include <PID_V2.h>".

2.2 The setpoint, measurement, output, Kp, Ki, and Kd variables are defined as type double. 

2.3 The PID distance is created by using the line "PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);" before the setup function.

2.4 The PID is initialized by including the lines "myPID.SetTunings(Kp, Ki, Kd);
myPID.SetMode(AUTOMATIC);" in the setup function.

2.5 The PID is run by including the line "myPID.Compute();" after the distance is obtained within the loop function. 

2.6 The setpoint, measurement, and output values are coded to written in the serial port.

2.7 The code is verified through testing and resolving errors if any.

3) A function is written to tell the robot to move back or forward depending on the measured distance from an object found by the ultrasonic sensor. 

3.1 The map function "map(variable, minValue, maxValue, newminValue, newmaxValue)" is utilized to assign the speed of the motors a value between -255 to 255. 

3.2 A line utilizing the sum of the setpoint minus the measured distance is used to inform the robot if it is required to advance or reverse.

3.3 The code is tuned to not run into the object being measured for distance or too far from said object by adjusting the Kp, Ki, and Kd values.

# Test Results
1. In Part 1 of our lab we implemented a PID controller into our code from Lab 7. We added the following components to our code in order to use the distance detected by the ultrasonic sensor to manage the operations of the controller.

# Discussion



# Conclusion

