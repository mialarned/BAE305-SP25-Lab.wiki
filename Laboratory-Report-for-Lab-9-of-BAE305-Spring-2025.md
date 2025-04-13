# Laboratory Report for Lab 9 of BAE305 Spring 2025
# Lab 9 - Take Control: The PID Feedback Controller 
* By: Mia Larned and Cooper Correa 
* April 9,2025


# Summary
The purpose of Lab 9 was to implement a feedback control system using a Proportional-Integral-Derivative (PID) controller to maintain a robot at a fixed distance from an obstacle. By utilizing an ultrasonic sensor for distance measurement and motors for movement, the robot was programmed to respond dynamically to its surroundings. The PID controller calculated the error between a set target distance and the actual measured distance, using this error to determine how the robot should move to maintain the desired spacing. The lab focused on integrating the PID library into an Arduino sketch, tuning the controller parameters, and testing the robot's behavior in a real-world scenario.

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