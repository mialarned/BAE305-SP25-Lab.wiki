# Laboratory Report for Lab 9 of BAE305 Spring 2025
# Lab 9 - Take Control: The PID Feedback Controller 
* By: Mia Larned and Cooper Correa 
* April 9,2025


# Summary
The purpose of Lab 9 was to implement a feedback control system using a Proportional-Integral-Derivative (PID) controller to maintain a robot at a fixed distance from an obstacle. By utilizing an ultrasonic sensor for distance measurement and motors for movement, the robot was programmed to respond dynamically to its surroundings. The PID controller calculated the error between a set target distance and the actual measured distance, using this error to determine how the robot should move to maintain the desired spacing. The lab focused on integrating the PID library into an Arduino sketch, tuning the controller parameters, and testing the robot's behavior in a real-world scenario.

# Materials
One Redboard, One Ultrasonic Sensor, Two Motors, One Motor Driver, One Battery Pack, 3 Triple A Batteries, One Computer Running Arduino IDE, Velcro, One Binder Clip, Two Wheels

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
1. In Part 1 of our lab we implemented a PID controller into our code from Lab 7. We added the following components to our code in order to use the distance detected by the ultrasonic sensor to manage the operations of the controller.

~~~
#include <SoftwareSerial.h> #include <PID_v2.h>
double setpoint = 25; 
double measurement = 0.0; 
double output = 0.0; 
double Kp = 0.1; 
double Ki = 0; 
double Kd = 0;
PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);
~~~
We included this code prior to the setup function. It is responsible for setting up the PID controller using the PID_v2 library in an Arduino environment. The controller is configured to maintain a setpoint, of 25, with an initial measurement of 0.0. Only the proportional gain (Kp) is used, set to 0.1, while the integral (Ki) and derivative (Kd) gains are both set to 0. The PID object is initialized to calculate an output based on the difference between the setpoint and the measurement, which can then be used to control the motor. The SoftwareSerial library is also included but is not used in this specific snippet.

~~~
myPID.SetTunings(Kp, Ki, Kd); 
myPID.SetMode(AUTOMATIC);
~~~
Within the setup loop, we included the above code.This portion of code configures and activates the PID controller. The SetTunings function is used to apply the previously defined PID gain values (Kp, Ki, Kd) to the controller. SetMode(AUTOMATIC) sets the PID controller to automatic mode, enabling it to begin calculating output values based on the current measurement and setpoint.

~~~
myPID.Compute();
~~~
The myPID.Compute() function runs the PID algorithm and calculates a new output value based on the current measurement and setpoint. We placed it inside the loop function so it is called regularly to continuously adjust the output and bring the system closer to the desired setpoint.

~~~
Serial.print("Setpoint: "); 
Serial.println(setpoint); 
Serial.print("Measurement: "); 
Serial.println(measurement); 
Serial.print("newSpeed: "); 
Serial.println(newSpeed); 
Serial.print("Kp: "); 
Serial.println(Kp); 
Serial.print("Ki: "); 
Serial.println(Ki); 
Serial.print("Kd: "); 
Serial.println(Kd); 
~~~

Also within the loop function, this section of the code prints information to the Serial Monitor. It displays the current setpoint, measurement, and calculated output value (referred to as newSpeed), along with the PID tuning parameters: Kp, Ki, and Kd. 2. 

2. In Part 2 of our lab, we utilized the PID controller to ensure that the robot could move forward and backward to maintain the desired distance. We accomplished this by incorporating the following components into our code. 

~~~
int error;
int newSpeed;
~~~
Before calling any functions, at the very beginning of our code, before the setup function, we initialized new variables, error and newSpeed, in order to be able to utilize them later on.

~~~
error = setpoint - distance;
~~~
Within the loop function, we defined the error variable as the difference between the set point and distance measured by the ultrasonic sensor.

~~~
newSpeed = map(output, 0, 255, 100, 255);
~~~
This line, included after the loop function, maps the PID output value, which ranges from 0 to 255, to a new range between 100 and 255 and assigns it to newSpeed. This is done to ensure that the motor operates within a specific range, avoiding very low speeds that might be ineffective.

~~~
if (error > 0) 
{ 
rightMotor(-newSpeed); 
leftMotor(newSpeed); 
} 
if (error < 0) 
{ 
rightMotor(newSpeed); 
leftMotor(-newSpeed); 
}
~~~
This section, included after the previous, controls the direction and speed of two motors based on the sign of the error. If the error is positive, the robot will move forward, as indicated by each motors' movement. If the error is negative, the robot will move backward.

# Discussion

The goal of this lab was to get the robot to keep a steady distance from an object, in this case, a wall. To do that, we used a PID controller, which stands for Proportional, Integral, and Derivative. These three parts work together to help the robot make smart decisions about how to move, based on how far away it is from the wall. The PID controller relies heavily on the "error," which is just the difference between where we want the robot to be (the setpoint) and where it actually is (the measurement from the ultrasonic sensor). If the robot is too far or too close, there’s an error, and the PID controller uses that to figure out how to adjust the motors. The proportional part (Kp) tells the robot to react based on how big the error is. So, the further it is from the target distance, the stronger the reaction. If the robot is just a little bit off, it moves slowly; if it's far off, it moves faster. This is why we saw the robot speeding up and slowing down depending on its distance from the wall. The integral part (Ki) helps fix small, steady errors over time. Whereas the derivative part (Kd) looks at how quickly the error is changing. It helps smooth things out and prevents the robot from reacting too suddenly or overshooting the target.

Once the PID controller was integrated and the code uploaded to the Arduino, the robot successfully began responding to distance changes. The ultrasonic sensor provided continuous distance readings, which were used as input to the PID algorithm. As the robot moved closer to or further from the wall, it adjusted its speed and direction accordingly. The output was mapped to avoid very low motor speeds, ensuring consistent and responsive movement. During testing, the robot moved forward when it was too far from the wall and backward when it was too close, oscillating around the setpoint. Although there was some back-and-forth movement, the variation in speed showed that the PID controller was actively adjusting based on the magnitude of the error. With further tuning of the Kp, Ki, and Kd values, the system could potentially achieve smoother, more stable behavior.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2843.jpg)
*This image shows how the robot was oriented towards the wall.*


# Conclusion

In this lab, we successfully used a PID controller to help our robot keep a set distance from a wall. By using the ultrasonic sensor to measure how far the robot was from the wall, and adjusting the motor speeds based on that distance, the robot was able to move forward and backward as needed. This lab helped us understand how feedback control works and gave us hands-on experience with using sensors and motors to solve a real-world problem.