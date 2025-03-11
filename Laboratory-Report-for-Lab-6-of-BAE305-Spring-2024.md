# Laboratory Report for Lab 6 of BAE305 Spring 2025
# Lab 6 - Moving with Purpose: Sensing and Mobility
* By: Mia Larned and Cooper Correa 
* March 12,2025


# Summary


# Materials
One Redboard, One Ultrasonic Sensor, Two Motors, One Motor Driver, One Computer Running Arduino IDE

# Assembly Procedures

1) The RedBoard, Arduino IDE, 330Ω resistor, LED, and wires are utilized to blink the LED.

1.1) The RedBoard and breadboard are screwed and taped, respectively, to the sparkfun base.

1.2) The RedBoard is then connected to the computer via the usb cable from the sparkfun kit. Arduino IDE is downloaded and running on the connected computer.

1.3) In Arduino IDE, the Arduino UNO is selected using the correct COM port. 

1.4) In Arduino IDE, the blink file is open under the files, examples tab and downloaded.

1.5) A 330Ω resistor and LED are connected in series to pin 13 on the RedBoard. The resistor is connected to pin 13, the long end of the LED is attached to the resistor, and the short end of the LED is attached to ground.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2113.jpg)

<p align="center">

*This image shows the circuit described above*

1.6) In Arduino IDE, the code is rewritten to decrease the delay of the blinking of the LED until the LED appears to stay constantly illuminated.

2) The RedBoard, Arduino IDE, 330Ω resistor, LED, potentiometer, and wires are utilized to control the LED with the potentiometer.

2.1) The previous circuit is left as is. The potentiometer is connected to the RedBoard by connecting it the the 5V and Ground pins, and the variable resistance pin is connected to A0.
 
![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2114.jpg)

<p align="center">

*This image shows the circuit described above*

2.2) In Arduino IDE, AnalogReadSerial is utilized to view the serial monitor outputs. The Baud Rate on the monitor is set to 9600bps.

2.3) The code from Part 1 is combined with the AnalogReadSerial code to be able to control the LED blinking. In the code, the blinking time is set to be the value read from the potentiometer.

3) The RedBoard, Arduino IDE, 330Ω resistor, 10kΩ resistor, LED, photoresistor, and wires are utilized to control the LED with the photoresistor.

3.1) The previous circuit is left as is. The potentiometer is removed from the RedBoard and replaced by the phot resistor in series to with the 10kΩ resistor. The 5V pin is now connected to the photoresistor, the resistor is connected to ground, and a wire connects the node between the photoresistor and resistor to pin A0.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2116.jpg)

<p align="center">

*This image shows the circuit described above*

3.2) Different objects are tested on their ability to block light from the photoresistor.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2117.jpg)

<p align="center">

*This image shows a hand using to block light from the photoresistor*

3.3) In Arduino IDE, and if else statement is used so that the LED will only turn on when the brightness sensed by the photoresistor is low.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2118.jpg)

<p align="center">

*This image shows the code described above*

4) The RedBoard, Arduino IDE, 330Ω resistor, LED, potentiometer, oscilloscope, and wires are utilized to control the LED with the potentiometer.

4.1) The circuit from Part 2 is utilized. The LED pin is now connected to a pin that is PWM capable.

4.2) In Arduino IDE, the voltage from the potentiometer is read and mapped, switching from a value from 0 to 1023 to a value from 0 to 255 using the function "map(value, fromLow, fromHigh, toLow, toHigh)". This mapped value is written to the LED pin using the function "analogWrite(pin, mappedvalue).

4.3) The oscilloscope is connected to the circuit through the LED pin. In Arduino IDE, the signal is monitored, and, on the breadboard, the brightness of the LED is monitored.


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

As we connected the circuit to the oscilloscope, we observed the relationship between the potentiometer's value and the display of the oscilloscope. The image below illustrates the output display generated when we turned the potentiometer knob, increasing it's value:

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2120.jpg)

<p align="center">

*This image shows a larger pulse displayed on the oscilloscope, as the potentiometer knob was turned, increasing it's value.*

The image below illustrates the output display generated when we turned the potentiometer knob, decreasing it's value:

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2119.jpg)

<p align="center">

*This image shows a narrow pulse displayed on the oscilloscope, as the potentiometer was turned, decreasing it's value.*


# Discussion
Part 1-
a. What is the resolution of this sensing system?
b. Try to move your obstacle by a millimeter and determine qualitatively how precise it is
Part 2- 
What is the minimum speed number for the motors to move forward?

# Conclusion
