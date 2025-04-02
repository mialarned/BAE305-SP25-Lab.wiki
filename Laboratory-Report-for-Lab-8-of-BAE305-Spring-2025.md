# Laboratory Report for Lab 8 of BAE305 Spring 2025
# Lab 8 - There's an App for That: App Development 
* By: Mia Larned and Cooper Correa 
* April 2,2025


# Summary
The purpose of this lab was to 

# Materials
One Redboard, One Ultrasonic Sensor, Two Motors, One Motor Driver, One Battery Pack, 3 Triple A Batteries, One Computer Running Arduino IDE, One Android Smartphone, One Cable to Connect Smartphone to Redboard, MIT App Inventor Application, Velcro, One Binder Clip, Two Wheels

# Assembly Procedures

1) The circuit from Lab 6 is developed to control both motors and measure distance using the Ultrasonic Sensor.

1.1 The circuit is built as follows: the ultrasonic sensor pins are inputted in 6 and 7. The motor driver is connected by connecting VM to VIN, VCC to 5V, GND to GND, A01 to the red wire of a motor, A02 to the black, B02 to a black of the other motor, and B01 to the red, PWMA to pin 11, AI2 to pin 12, AI1 to pin 13, STBY to 5V, BI1 to pin 8, BI2 to pin 9, and PWMB to pin 10.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2170.jpg)

<p align="center">

*This image shows the circuit described above.*

1.2 Connect the both motors to either corner of the bottom of the Arduino board using velcro on both the board and the tops of the motors. Ensure that the motors moving dowels are facing outward.  

1.3 Insert the batteries into the battery pack. 

1.4 Connect the battery pack to the center of the bottom of the Arduino board securing with velcro on both the board and the bottom of the pack.

1.5 Place the wheels into the motors moving dowels.

1.6 Secure the binder clip to the Arduino board at the opposite end of the motors.



1.2 The RedBoard is connected to a computer running Arduino IDE.


# Test Results
1. In Part 1 of our lab we were tasked with building the robot. This required both the construction of the appropriate circuit and the physical robot. Once we developed it, we had to ensure that the robot moved forwards, backwards, to the right, and to the left according to the commands inputted by the user. The given code by Dr. Carlos Jarro was utilized to fulfill these requirements. Using this we were able to measure the speed value required to make the entire car move. 

2. 

~~~const int trigPin = 9;
const int echoPin = 10;

float duration, distance;
~~~
*In the first part of this code, both the Trig and Echo, connections to the Ultrasonic Sensor, are defined as the pins of which they are connected to. Additionally, "duration" and "distance" are declared as floats.*

# Discussion

In Lab 6, we determined that the minimum speed required to activate the motors was 28. However, when considering the minimum speed to move the complete car, we found that it was higher, at 100. While a speed of 28 was sufficient to make the motors run, it did not provide enough force to move the car itself. At a speed of 100, the motors generate enough power to overcome the resistance and allow the car to begin moving. This distinction highlights the importance of considering both motor activation and the overall movement of the car when determining the appropriate speed settings for optimal performance.

# Conclusion
