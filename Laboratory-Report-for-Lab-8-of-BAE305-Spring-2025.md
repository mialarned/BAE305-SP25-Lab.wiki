# Laboratory Report for Lab 8 of BAE305 Spring 2025
# Lab 8 - There's an App for That: App Development 
* By: Mia Larned and Cooper Correa 
* April 2,2025


# Summary
The purpose of this lab was to 

# Materials
One Redboard, One Ultrasonic Sensor, Two Motors, One Motor Driver, One Battery Pack, 3 Triple A Batteries, One Computer Running Arduino IDE, One Android Smartphone, One Cable to Connect Smartphone to Redboard, MIT App Inventor Application 

# Assembly Procedures

1) The ultrasonic sensor is connected to the RedBoard and used to sense detect distance through use of Arduino IDE.

1.1 The circuit is built in the RedBoard as follows: Vcc to 5V, Trig to pin 11, Echo to pin 12, and Gnd to GND.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2168.jpg)

<p align="center">

*This image shows the circuit described above*

1.2 The RedBoard is connected to a computer running Arduino IDE.

1.3 Code from "https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1" to utilize the sensor to read the distance from the sensor and display it constantly on the computer.

1.4 A ruler is used to test the accuracy of the sensor. It is most recommended to test the sensor by having it face a stationary object, such as a wall, to decrease discrepancies.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2169.jpg)

<p align="center">

*This image shows the sensor being tested for accuracy using a ruler*

2) Motors are connected to the RedBoard with the ultrasonic sensor using a motor driver. The circuit is used to turn the motors until the sensor detects a certain distance.

2.1 The circuit is constructed as follows: the ultrasonic sensor pins are moved to 6 and 7 from 11 and 12. The motor driver is connected by connecting VM to VIN, VCC to 5V, GND to GND, A01 to the red wire of a motor, A02 to the black, B02 to a black of the other motor, and B01 to the red, PWMA to pin 11, AI2 to pin 12, AI1 to pin 13, STBY to 5V, BI1 to pin 8, BI2 to pin 9, and PWMB to pin 10.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2170.jpg)

<p align="center">

*This image shows the circuit described above*

2.2 Code the circuit to move both of the motors using code from "https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot". 

2.3 Re-write the code to have the motors turn at three different speeds depending on the users input.

2.4 Test the motors to ensure they are still able to "turn directionally" while including the changes in speed.

2.5 Combine the code from Part 1 to make the motors stop when the distance sensor measures a distance less than 10cm. The motors need to be able to run and then stop once the distance is detected. 

# Test Results
1. In Part 1 of our lab we measured distance using the Ultrasonic Sensor. The following code reads the distance value and prints it into the Serial Window:

~~~const int trigPin = 9;
const int echoPin = 10;

float duration, distance;
~~~
*In the first part of this code, both the Trig and Echo, connections to the Ultrasonic Sensor, are defined as the pins of which they are connected to. Additionally, "duration" and "distance" are declared as floats.*

# Discussion

# Conclusion
