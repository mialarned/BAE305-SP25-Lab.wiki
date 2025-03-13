# Laboratory Report for Lab 6 of BAE305 Spring 2025
# Lab 6 - Moving with Purpose: Sensing and Mobility
* By: Mia Larned and Cooper Correa 
* March 12,2025


# Summary
The purpose of this lab was to explore the use of the ultrasonic sensor for object detection and distance measurement. Additionally, we worked toward integrating the sensor with a motor driver to develop a system capable of avoiding collisions. In this lab, we worked with both analog and digital sensors, particularly focusing on the ultrasonic sensor, which uses echolocation to measure distance. We also used a motor driver and the Arduino platform to control the movement of the robot’s motors. The lab began with learning how to interface the ultrasonic sensor to measure distances. We, then, tested the system to understand its resolution and precision. Next, we developed code to control the movement of two motors, using a motor driver to control speed and direction. Finally, we worked toward constructing a code to halt the motors' motion when an obstacle was detected within a specified distance, simulating collision prevention. However after multiple attempts, we were unable to develop a functioning code that fulfilled the lab report's expectations. This hands-on exercise provided insight into how sensors can be utilized, especially in collision avoidance applications.

# Materials
One Redboard, One Ultrasonic Sensor, Two Motors, One Motor Driver, One Computer Running Arduino IDE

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
~~~
void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
}
~~~
*Next, the setup shows the Trig is defined as an output and the Echo is defined as an input. We also begin serial communication.*
~~~
void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
~~~
*This code is sending a signal to the ultrasonic sensor to trigger it. It sets the trigPin to LOW for 2 microseconds, then briefly sets it to HIGH for 10 microseconds to send a pulse, and finally sets it back to LOW. This pulse causes the sensor to emit an ultrasonic wave to measure distance.*
~~~
  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
~~~
*This code measures the time it takes for the ultrasonic pulse to return to the sensor. The pulseIn() function reads the duration of the HIGH signal from the echoPin. Then, the distance is calculated by multiplying the duration by 0.0343 (the speed of sound in cm per microsecond) and dividing by 2 to account for the round-trip travel time of the sound wave. This gives the distance to the object in centimeters.*
~~~
  Serial.print("Distance: ");
  Serial.println(distance);
  delay(100);
}
‘]]
]]]
~~~
*This code sends the calculated distance value to the serial monitor. It first prints the label "Distance: ", then prints the actual distance value. After that, it pauses for 100 milliseconds before repeating the process. This allows you to view the updated distance measurement at regular intervals.*

2. In Part 2 of our lab we developed code to run motors at three different speeds, slow, medium, and fast, and simultaneously measured distance using the Ultrasonic Sensor. Utilizing the sensor and its measurement, we attempted to make the motors stop whatever movement they had in progress once the distance was detected as less than 10 centimeters. Additionally, independent of the speed, the motors were programmed to be able to turn, move forward, and backward. We constructed the following code to fulfill these goals: 
~~~
//the right motor will be controlled by the motor A pins on the motor driver 
const int AIN1 = 13; 
//control pin 1 on the motor driver for the right motor 
const int AIN2 = 12; 
//control pin 2 on the motor driver for the right motor 
const int PWMA = 11; 
//speed control pin on the motor driver for the right motor
//the left motor will be controlled by the motor B pins on the motor driver 
const int PWMB = 10; 
//speed control pin on the motor driver for the left motor const int BIN2 = 9; 
//control pin 2 on the motor driver for the left motor 
const int BIN1 = 8; 
//control pin 1 on the motor driver for the left motor
~~~
*This code defines the pin assignments for controlling two motors through a motor driver. For the right motor, the control pins are set to AIN1 (pin 13) for control pin 1, AIN2 (pin 12) for control pin 2, and PWMA (pin 11) for speed control. For the left motor, the speed control is assigned to PWMB (pin 10), while BIN2 (pin 9) and BIN1 (pin 8) are used as control pins 2 and 1, respectively. These pin assignments allow the code to manage both the direction and speed of the left and right motors.*

~~~
const int driveTime = 20; 
const int turnTime = 8; 
~~~
*This code defines two variables: "driveTime" and "turnTime," which are used to control the movement of the robot. The "driveTime" variable is set to 20 milliseconds, representing the time it takes for the robot to drive 1 inch. This value is calibrated so that if the robot is instructed to move forward 25 units, it will travel approximately 25 inches. The "turnTime" variable is set to 8 milliseconds, which is the time it takes for the robot to turn 1 degree. This value ensures that when the robot is commanded to turn right by 90 units, it will rotate about 90 degrees.*

~~~
const int trigPin = 6; 
const int echoPin = 7; 
float duration, dist;
String botDirection; //the direction that the robot will drive in (this change which direction the two motors spin in) 
String distance; //the distance to travel in each direction 
String botSpeed; 
int S;
~~~

*In the first part of this code, both the Trig and Echo, connections to the Ultrasonic Sensor, are defined as the pins of which they are connected to. Additionally, "duration" and "dist" are declared as floats. The "duration" and "dist" variables store the time it takes for the ultrasonic pulse to return and the calculated distance. The "botDirection" variable holds the direction in which the robot will drive, influencing the motor's spin direction. The "distance" variable stores the distance the robot needs to travel in each direction. The "botSpeed" variable represents the speed at which the robot will move. Finally, the variable "S" is defined as an integer.*

~~~
 void setup() 
{ 
pinMode(trigPin, OUTPUT); 
pinMode(echoPin, INPUT); 
Serial.begin(9600);
//set the motor control pins as outputs pinMode(AIN1, OUTPUT); 
pinMode(AIN2, OUTPUT); 
pinMode(PWMA, OUTPUT);
pinMode(BIN1, OUTPUT); 
pinMode(BIN2, OUTPUT); 
pinMode(PWMB, OUTPUT);
Serial.begin(9600); //begin serial communication with the computer
~~~
*Next, the setup shows the Trig is defined as an output and the Echo is defined as an input. We also begin serial communication. For the motor control system, the motor control pins (AIN1, AIN2, PWMA, BIN1, BIN2, PWMB) are set as outputs, allowing the microcontroller to control the direction and speed of both motors. Finally, Serial.begin(9600) is called again to ensure serial communication is properly initialized.*
~~~
//prompt the user to enter a command 
Serial.println("Enter a direction followed by a distance followed by a speed."); 
Serial.println("f = forward, b = backward, r = turn right, l = turn left"); 
Serial.println("fast = fast, medium = medium, slow = slow"); 
Serial.println("Example command: f 50 fast"); 
}
~~~

*This code tells the user what command to enter. It explains that the user should give a direction (forward, backward, turn right, or turn left), a distance, and a speed (fast, medium, or slow). Finally, It shows an example command.*
~~~
 void loop() 
{ digitalWrite(trigPin, LOW); 
delayMicroseconds(2); 
digitalWrite(trigPin, HIGH); 
delayMicroseconds(10); 
digitalWrite(trigPin, LOW);
duration = pulseIn(echoPin, HIGH); 
dist = (duration*.0343)/2; Serial.print("Dist: "); 
Serial.println(dist); 
delay(100); 
~~~
*This code repeatedly measures the distance using the ultrasonic sensor. It sends a signal to the ultrasonic sensor to trigger it. It sets the trigPin to LOW for 2 microseconds, then briefly sets it to HIGH for 10 microseconds to send a pulse, and finally sets it back to LOW. This pulse causes the sensor to emit an ultrasonic wave to measure distance. The distance is printed out on the serial monitor, and the whole process repeats every 100 milliseconds.*

~~~
if (digitalRead(7) == LOW)
{ 
//if the user has sent a command to the RedBoard 
{ 
botDirection = Serial.readStringUntil(' '); 
//read the characters in the command until you reach the first space 
distance = Serial.readStringUntil(' '); 
//read the characters in the command until you reach the second space 
botSpeed = Serial.readStringUntil(' '); 
//read the characters in the command until you reach the third space 
//print the command that was just received in the serial monitor 
Serial.print(botDirection); 
Serial.print(" "); Serial.println(distance.toInt()); 
Serial.print(" "); 
Serial.print(botSpeed); 
Serial.print(" ");
~~~
*This code checks if the signal on pin 7 is LOW. If it is, it reads a command sent to the RedBoard through the serial monitor. The command is split into three parts: botDirection (the direction), distance (how far to go), and botSpeed (how fast to move). It reads each part of the command until it reaches a space. After that, it prints the direction, distance, and speed on the serial monitor.*
~~~
if (botSpeed == "fast") 
{ S = 3; } 
else if (botSpeed == "medium") 
{ S = 2; } 
else if (botSpeed == "slow") 
{ S = 1; } 
~~~
*This code checks the value of "botSpeed." If the speed is set to "fast," it sets S to 3. If the speed is "medium," it sets S to 2. If the speed is "slow," it sets S to 1.*
~~~
if (dist > 10) 
{
 if (botDirection == "f")                         //if the entered direction is forward
  {
    rightMotor(200 * S);                                //drive the right wheel forward
    leftMotor(200 * S);                                 //drive the left wheel forward
  //  delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
   // rightMotor(0);                                  //turn the right motor off
   // leftMotor(0);                                   //turn the left motor off
  }
  else if (botDirection == "b")                    //if the entered direction is backward
  {
    rightMotor(-200 * S);                               //drive the right wheel forward
    leftMotor(-200 * S);                                //drive the left wheel forward
   // delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
   // rightMotor(0);                                  //turn the right motor off
   // leftMotor(0);                                   //turn the left motor off
  }
  else if (botDirection == "r")                     //if the entered direction is right
  {
    rightMotor(-200 * S);                               //drive the right wheel forward
    leftMotor(255 * S);                                 //drive the left wheel forward
   // delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
  //  rightMotor(0);                                  //turn the right motor off
  // leftMotor(0);                                   //turn the left motor off
  }
  else if (botDirection == "l")                   //if the entered direction is left
  {
    rightMotor(255 * S);                                //drive the right wheel forward
    leftMotor(-200 * S);                                //drive the left wheel forward
  //  delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
   // rightMotor(0);                                  //turn the right motor off
   // leftMotor(0);                                   //turn the left motor off
  }
}
~~~
*This code checks if the distance measured by the sensor is greater than 10. If it is, it then checks the direction and moves the motors accordingly. If the direction is "f," it drives both the right and left motors forward at a speed of 200 * S. If the direction is "b," it drives both motors backward at a speed of -200 * S. If the direction is "r," it drives the right motor backward at -200 * S and the left motor forward at 255 * S to turn the robot right. If the direction is "l," it drives the right motor forward at 255 * S and the left motor backward at -200 * S to turn the robot left.*
~~~
} } else
rightMotor(0);                                  //turn the right motor off
leftMotor(0);                                   //turn the left motor off
 
} }
~~~
*This code turns off both motors if the distance measured by the sensor is less than or equal to 10 centimeters.*

Although this code was developed with the intent to stop the motors regardless of their commands when the measured distance was less than or equal to 10 centimeters, we kept running into the same problem. Our system would run the given command and would read distance, however, it would not stop the motors while carrying out the command. The distance was measured and displayed throughout the entire command, but if we moved the sensor within 10 centimeters of the obstacle during the motors' movements, it would not stop. However, if we started the system while it was within this distance, the command would not begin at all and the movement would seize immediately once the distance was recognized after the command had been carried out. Unfortunately, given the limited time period, we were unable to fix this problem.

# Discussion
Using the provided ruler, the algorithm was tested to evaluate its performance. The resolution of the sensing system, which refers to the minimum difference it can accurately detect, was found to be 1 meter. The system could measure distances between 4 cm and 100 cm, with no further accuracy beyond these limits. In an attempt to test the system's precision, the obstacle was moved by 1 millimeter. At a starting position of 24 cm, after the 1 mm adjustment, the measured value was 23.82 cm instead of the expected 23.9 cm. While the variation was slight, the system showed minimal deviation from the expected result, indicating that it is quite precise and accurate.

In Part 2 of the lab, we were tasked with determining the minimum speed number required for the motors to move forward. After conducting tests and adjusting the motor speed settings, we found that the minimum speed number for the motors to move forward was 28. This value represents the threshold at which the motors began to move, ensuring that the robot could move forward without stalling or lacking enough power.

# Conclusion
In conclusion, this lab provided valuable hands-on experience with using ultrasonic sensors for distance measurement and collision avoidance. We successfully interfaced the ultrasonic sensor with the Arduino, measured distances, and developed code to control the sensor and motor movements. Through our testing, we determined the sensor's resolution and precision, confirming its ability to accurately measure distances with minimal deviation. Although we encountered challenges in creating a fully functional collision avoidance system, the lab highlighted the importance of integrating sensors and motors to enable autonomous movement. This exercise deepened our understanding of sensor-based applications and enriched our view on our upcoming project as it was highly applicable to the goals of which we hope to achieve.
