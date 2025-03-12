# Laboratory Report for Lab 6 of BAE305 Spring 2025
# Lab 6 - Moving with Purpose: Sensing and Mobility
* By: Mia Larned and Cooper Correa 
* March 12,2025


# Summary
The purpose of this lab was to explore the use of the ultrasonic sensor for object detection and distance measurement. Additionally, we worked toward integrating the sensor with a motor driver to develop a system capable of avoiding collisions. In this lab, we worked with both analog and digital sensors, particularly focusing on the ultrasonic sensor, which uses echolocation to measure distance. We also used a motor driver and the Arduino platform to control the movement of the robot’s motors. The lab began with learning how to interface the ultrasonic sensor to measure distances. We, then, tested the system to understand its resolution and precision. Next, we developed code to control the movement of two motors, using a motor driver to control speed and direction. Finally, we worked toward constructing a code to halt the motors' motion when an obstacle was detected within a specified distance, simulating collision prevention. However after multiple attempts, we were unable to develop a functioning code that fulfilled the lab report's expectations. This hands-on exercise provided insight into how sensors can be utilized, especially in collision avoidance applications.

# Materials
One Redboard, One Ultrasonic Sensor, Two Motors, One Motor Driver, One Computer Running Arduino IDE

# Assembly Procedures

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2168.jpg)


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2169.jpg)


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2170.jpg)

# Test Results
1.In Part 1 of our lab we measured distance using the Ultrasonic Sensor. The following code reads the distance value and prints it into the Serial Window:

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

# Discussion
Using the provided ruler, the algorithm was tested to evaluate its performance. The resolution of the sensing system, which refers to the minimum difference it can accurately detect, was found to be 1 meter. The system could measure distances between 4 cm and 100 cm, with no further accuracy beyond these limits. In an attempt to test the system's precision, the obstacle was moved by 1 millimeter. At a starting position of 24 cm, after the 1 mm adjustment, the measured value was 23.82 cm instead of the expected 23.9 cm. While the variation was slight, the system showed minimal deviation from the expected result, indicating that it is quite precise and accurate.

In Part 2 of the lab, we were tasked with determining the minimum speed number required for the motors to move forward. After conducting tests and adjusting the motor speed settings, we found that the minimum speed number for the motors to move forward was 28. This value represents the threshold at which the motors began to move, ensuring that the robot could move forward without stalling or lacking enough power.

# Conclusion
In conclusion, this lab provided valuable hands-on experience with using ultrasonic sensors for distance measurement and collision avoidance. We successfully interfaced the ultrasonic sensor with the Arduino, measured distances, and developed code to control the sensor and motor movements. Through our testing, we determined the sensor's resolution and precision, confirming its ability to accurately measure distances with minimal deviation. Although we encountered challenges in creating a fully functional collision avoidance system, the lab highlighted the importance of integrating sensors and motors to enable autonomous movement. This exercise deepened our understanding of sensor-based applications and enriched our view on our upcoming project as it was highly applicable to the goals of which we hope to achieve.
