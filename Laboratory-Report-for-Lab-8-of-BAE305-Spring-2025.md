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
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code

  Modified by:
  Carlos Jarro for University of Kentucky's BAE305 Lab 6
  02/28/2024
*/
#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int trigPin = 6;        //trigger pin for distance snesor
const int echoPin = 7;        //echo pin for distance sensor
//const int RED = 5;
//const int GREEN = 4;


String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String motorSpeedStr;

int motorSpeed;               //speed integer for the motors
float duration, distance;     //duration and distance for the distance sensor

int counter = 0;

/********************************************************************************/
void setup()
{
  
  mySerial.begin(9600);       //Default Baud Rate for software serial communications

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);
  
  //set the distance sensor trigger pin as output and the echo pin as input
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);



  Serial.begin(9600);           //begin serial communication with the computer
  //prompt the user to enter a command
  Serial.println("Enter a direction followed by speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left, s = stop");
  Serial.println("Example command: f 50 or s 0");
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*340/10000)/2; // Units are cm
  counter = counter + 1;

myPID.Compute();
  
  if (counter%200 == 0) 
  {
    mySerial.print("Distance: ");
    mySerial.println(distance);
    Serial.print("Distance: ");
    Serial.println(distance);
     Serial.print("Setpoint: "); 
    delayMicroseconds(500);
  }




 if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
  {
    botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
    motorSpeedStr = Serial.readStringUntil('\n');           //read the characters in the command until you reach the second space
    motorSpeed = motorSpeedStr.toInt();
    Serial.print(botDirection);
    Serial.print(" ");
    Serial.println(motorSpeedStr);
  }

 recvWithEndMarker();
  if (newData == true)
  {
    strcpy(tempChars, receivedChars);
    parseData();
    botDirection = botDir;
    motorSpeed = botSpeed;
    newData = false;
    Serial.println(botDirection);
    Serial.println(motorSpeed);
  }

  
 if (distance > 10)
  {                                                     //if the switch is in the ON position
   if (botDirection == "b")                         //if the entered direction is backward
    {
      rightMotor(-motorSpeed);                                //drive the right wheel forward
      leftMotor(motorSpeed);                                 //drive the left wheel forward

    }
    else if (botDirection == "f")                    //if the entered direction is forward
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward

    }
    else if (botDirection == "l")                     //if the entered direction is left
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(motorSpeed);                                 //drive the left wheel forward

    }
    else if (botDirection == "r")                   //if the entered direction is right
    {
      rightMotor(-motorSpeed);                                //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward

    }
    else if (botDirection == "s")
    {
      rightMotor(0);
      leftMotor(0);

    }
  }
  else if (distance < 10)
  {
    if (botDirection == "b")
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
    }
    else
    {
      Serial.print("Object Detected at ");
      Serial.print(distance);
      Serial.println(" cm");
      rightMotor(0);                                  //turn the right motor off
      leftMotor(0);                                   //turn the left motor off
    }
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false){
      rc = mySerial.read();
      if (rc != endMarker) {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars){
          ndx = numChars - 1;
        }
      }
      else {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index
    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, " "); // this continues where the previous call left off
    //strcpy(botSpeed, strtokIndx); // Use this line for sending speed as text
    botSpeed = atoi(strtokIndx);     // Use this line for sending sepeed as an integer

}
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
