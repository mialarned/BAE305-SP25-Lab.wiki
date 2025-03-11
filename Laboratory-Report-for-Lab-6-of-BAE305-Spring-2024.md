# Laboratory Report for Lab 6 of BAE305 Spring 2025
# Lab 6 - Moving with Purpose: Sensing and Mobility
* By: Mia Larned and Cooper Correa 
* March 12,2025


# Summary
The purpose of this lab was to explore the use of the ultrasonic sensor for object detection and distance measurement. Additionally, we worked toward integrating the sensor with a motor driver to develop a system capable of avoiding collisions. In this lab, we worked with both analog and digital sensors, particularly focusing on the ultrasonic sensor, which uses echolocation to measure distance. We also used a motor driver and the Arduino platform to control the movement of the robot’s motors. The lab began with learning how to interface the ultrasonic sensor to measure distances. We, then, tested the system to understand its resolution and precision. Next, we developed code to control the movement of two motors, using a motor driver to control speed and direction. Finally, we worked toward constructing a code to halt the motors' motion when an obstacle was detected within a specified distance, simulating collision prevention. This hands-on exercise provided insight into how sensors can be utilized, especially in collision avoidance applications.

# Materials
One Redboard, One Ultrasonic Sensor, Two Motors, One Motor Driver, One Computer Running Arduino IDE

# Assembly Procedures

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2168.jpg)


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2169.jpg)


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2170.jpg)

# Test Results
1.

# Discussion
Using the provided ruler, the algorithm was tested to evaluate its performance. The resolution of the sensing system, which refers to the minimum difference it can accurately detect, was found to be 1 meter. The system could measure distances between 4 cm and 100 cm, with no further accuracy beyond these limits. In an attempt to test the system's precision, the obstacle was moved by 1 millimeter. At a starting position of 24 cm, after the 1 mm adjustment, the measured value was 23.82 cm instead of the expected 23.9 cm. While the variation was slight, the system showed minimal deviation from the expected result, indicating that it is quite precise and accurate.

Part 2- 
What is the minimum speed number for the motors to move forward?

# Conclusion
