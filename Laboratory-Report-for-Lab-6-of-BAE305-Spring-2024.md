# Laboratory Report for Lab 6 of BAE305 Spring 2025
# Lab 6 - Moving with Purpose: Sensing and Mobility
* By: Mia Larned and Cooper Correa 
* March 12,2025


# Summary


# Materials
One Redboard, One Ultrasonic Sensor, Two Motors, One Motor Driver, One Computer Running Arduino IDE

# Assembly Procedures

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2168.jpg)


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2169.jpg)


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2170.jpg)

# Test Results
1. Part 1 is represented through the following code. The code turns an LED on for one second, then off for one second, repeatedly:

~~~void setup() 

{

pinMode(LED_BUILTIN, OUTPUT);

}

<p align="center">

*The above portion of code is responsible setting up the function once you press reset or power the board. It also initializes the digital pin LED_BUILTIN as an output.*


void loop() 

{
  
  digitalWrite(LED_BUILTIN, HIGH);  
  delay(1000);                      
  digitalWrite(LED_BUILTIN, LOW);   
delay(1000);   
                   
}

<p align="center">

*The above portion of code begins by creating a loop function which ensures that the code with run over and over again forever. The code begins by turning the LED on at a high voltage, then waits a second, turns the LED on again but at a low voltage, and finally waits another second. This loop will repeat indefinitely.*


2. In Part 2, we controlled the LED using the potentiometer. The following code was used to read the analog input and print it into the Serial Monitor, as a preliminary step. 


void setup() 

{

  Serial.begin(9600);

}

*The first part of this code is responsible for starting the code when reset or power is pressed on the board. It also initializes serial communication at 9600 bits per second.*

void loop() 

{
 
int sensorValue = analogRead(A0);
  Serial.println(sensorValue);
delay(1);

}

*The above portion of code begins by creating a loop function which ensures that the code with run over and over again forever. It defines the integer variable "sensorValue" as the value read at analog pin 0. It then prints the value read into the Serial Monitor Window and stops for 1 second.*

Running the above code allowed us to ensure that the program was operating properly. This was indicated by the output value appearing in the Serial Monitor window and demonstrating the expected maximum value of 1023. The image below depicts this: 
![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2115.jpg)

<p align="center">

*This image shows the Serial Monitor window running the previous code.*

After ensuring that the program was operating as expected, we added the following code in order to control the LED using the potentiometer: 



3. In Part 3, we controlled the LED using the photoresistor. The following code turns on the LED when the photoresistor senses that the brightness of the area surrounding is low.

void setup() 

{

  pinMode(LED_BUILTIN, OUTPUT);

  Serial.begin(9600);

}

*The first part of this code is responsible for starting the code when reset or power is pressed on the board. It also initializes the digital pin LED_BUILT_IN as an output and initializes serial communication at 9600 bits per second.*

void loop() 

{

int sensorValue = analogRead(A0);

  Serial.println(sensorValue);

delay(1);

*The above portion of code begins by creating a loop function which ensures that the code with run over and over again forever. It defines the integer variable "sensorValue" as the value read at analog pin 0. It then prints the value read in the Serial Monitor window and stops for 1 second.*

if(analogRead(A0) <= 10) 

{

digitalWrite(LED_BUILTIN, HIGH);

}

else

{

  digitalWrite(LED_BUILTIN, LOW);

}
}

*This final portion of the code is an if-else statement that turns the LED on when the sensorValue, collected by the photoresistor, is less than or equal to 10 and otherwise keeps the LED off. The on and off functions are fostered through the utilization of digital commands, rather than analog.*

4. In Part 4, we used Pulse Width Modulation to alter the brightness of the LED. We monitored the output display on the oscilloscope to determine the effect of the potentiometer's value on the pulse width and brightness of the LED. The following code is representative of how we fostered our observations.

void setup() 

{

  Serial.begin(9600);

}

*The first part of this code is responsible for starting the code when reset or power is pressed on the board. It also initializes serial communication at 9600 bits per second.*
 

void loop() 

{ 

  int sensorValue = analogRead(A0);
  
  Serial.println(sensorValue);
delay(1);        

*The above portion of code begins by creating a loop function which ensures that the code with run over and over again forever. It defines the integer variable "sensorValue" as the value read at analog pin 0. It then prints the value read in the Serial Monitor window and stops for 1 second.*
 
int mappedValue =  map(sensorValue, 0, 1023, 0, 255);  

analogWrite(11, mappedValue);
Serial.println(sensorValue);
delay(1);   
     
}
~~~
*The final portion of code identifies a variable, "mappedValue," to transition "sensorValue" to be between a range of 0 and 255 instead of 0 and 1023. This value is printed in the Serial Monitor window and a delay is initiated between reads to maintain stability.*


# Discussion
Part 1-
a. What is the resolution of this sensing system?
b. Try to move your obstacle by a millimeter and determine qualitatively how precise it is
Part 2- 
What is the minimum speed number for the motors to move forward?

# Conclusion
