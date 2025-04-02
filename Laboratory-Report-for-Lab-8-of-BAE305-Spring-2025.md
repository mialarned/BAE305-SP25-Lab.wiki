# Laboratory Report for Lab 8 of BAE305 Spring 2025
# Lab 8 - There's an App for That: App Development 
* By: Mia Larned and Cooper Correa 
* April 2,2025


# Summary
The purpose of Lab 8 was to explore the process of app development by creating an application to control a robot. In this lab, we built a robot using a Redboard, motors, an ultrasonic sensor, and a motor driver to move the robot in different directions while simultaneously measuring distance. We also developed an app using MIT App Inventor to control the robot's movements via a smartphone. This lab provided hands-on experience in both hardware assembly and software development, allowing us to bridge the gap between physical robotics and mobile application programming.

# Materials
One Redboard, One Ultrasonic Sensor, Two Motors, One Motor Driver, One Battery Pack, 3 Triple A Batteries, One Computer Running Arduino IDE, One Android Smartphone, One Cable to Connect Smartphone to Redboard, MIT App Inventor Application, Velcro, One Binder Clip, Two Wheels

# Assembly Procedures

1) We assemble both the circuit and robot, and test it works as expected.

1.1 The circuit from Lab 6 is developed to control both motors and measure distance using the Ultrasonic Sensor. The circuit is built as follows: the ultrasonic sensor pins are inputted in 6 and 7. The motor driver is connected by connecting VM to VIN, VCC to 5V, GND to GND, A01 to the red wire of a motor, A02 to the black, B02 to a black of the other motor, and B01 to the red, PWMA to pin 11, AI2 to pin 12, AI1 to pin 13, STBY to 5V, BI1 to pin 8, BI2 to pin 9, and PWMB to pin 10.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2170.jpg)

<p align="center">

*This image shows the circuit described above.*

1.2 Both motors are connected to either corner of the bottom of the Arduino board using velcro on both the board and the tops of the motors. Ensure that the motors moving dowels are facing outward.  

1.3 The batteries are inserted into the battery pack. 

1.4 The Battery pack is connected to the center of the bottom of the Arduino board securing with velcro on both the board and the bottom of the pack.

1.5 The wheels are placed into the motors moving dowels.

1.6 The binder clip is secured to the Arduino board at the opposite end of the motors.


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2725.jpg)

<p align="center">

*This image shows the robot as described above.*

1.7 The RedBoard is connected to a computer running Arduino IDE.

1.8 The following code developed by Dr. Carlos Jarro was run, to ensure that the robot moved forward, backward, right, left, while also simultaneously measured distance with the Ultrasonic Sensor.

~~~
COULD YOU PASTE THE CODE HE GAVE HERE! I can't find it anywhere lol
~~~
2) The initial app is developed.

2.1 An account was created on the web-based application, "App Inventor 2."

2.2 A new project was created titled, "Mia and Cooper Robot."

2.3 Under the Designer window, a button to initialize serial communication was inserted by dragging a button onto the screen in the orientation desired and naming it appropriately. 

2.4 A label to display any communication string detected by the Arduino was inserted by dragging a label onto the screen and naming it appropriately.

2.5 From the Connectivity section, Serial was clicked to insert a serial component.

2.6 From the Sensors section, Clock was clicked to insert a clock component. 

2.7 Under the Blocks window, the following blocks were inserted.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2726.jpg)

*The exact orientation of these blocks was constructed by Dr. Jarro.*


# Test Results
1. In Part 1 of our lab we were tasked with building the robot. This required both the construction of the appropriate circuit and the physical robot. Once we developed it, we had to ensure that the robot moved forwards, backwards, to the right, and to the left according to the commands inputted by the user. The given code by Dr. Carlos Jarro was utilized to fulfill these requirements. Using this we were able to measure the speed value required to make the entire car move. 

2. In Part 2 of our lab we were responsible for developing an app that could control each of the robot's functions on a smartphone.

We found that the easiest way for the user to select speed and direction, was to have buttons for each of the directions associated with each particular speed. The following image shows our final app from the users' point of view. 

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2729.jpg)

*This is the designer window outlook of the app, which gives an approximate view of what the user would see while using our app.*

In order for these buttons to do their expected tasks, we inserted these blocks into the Block window in addition to the initial blocks detailed in the Assembly Procedures.


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2727.jpg)


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2728.jpg)

*These blocks specify that when each button is clicked the robot will move that specific direction, "l," "r," "f," or "b," and that specific speed, 75, 100, or 200.*


# Discussion

In Lab 6, we determined that the minimum speed required to activate the motors was 28. However, when considering the minimum speed to move the complete car, we found that it was higher, at 100. While a speed of 28 was sufficient to make the motors run, it did not provide enough force to move the car itself. At a speed of 100, the motors generate enough power to overcome the resistance and allow the car to begin moving. This distinction highlights the importance of considering both motor activation and the overall movement of the car when determining the appropriate speed settings for optimal performance.

# Conclusion
In conclusion, Lab 8 successfully demonstrated the integration of hardware and software to control a robot using a smartphone app. By constructing the robot and ensuring it could move in multiple directions, we achieved the goal of controlling its movement based on user input. Additionally, the app developed in MIT App Inventor allowed us to interact with the robot remotely, specifying directions and speeds. This lab provided valuable insights into both the practical application of robotics and the development of mobile applications.
