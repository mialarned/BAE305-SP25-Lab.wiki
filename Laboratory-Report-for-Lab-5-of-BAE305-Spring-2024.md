# Laboratory Report for Lab 5 of BAE305 Spring 2025
# Lab 5 - The Brain: Microcontrollers
* By: Mia Larned and Cooper Correa 
* March 5,2025


# Summary

The purpose of this lab was to learn the basics of operating and integrating microcontrollers into circuits. We utilized an Arduino, as the microcontroller, to practice its applications. While becoming familiar with Arduino and its associated computer system, we controlled an LED with both digital and analog inputs, observed the functionality of photoresistors, practiced developing code with them, and simulated analog signals using pulse width modulation. 

# Materials
One 330&Omega; Resistor, One 10k&Omega; Resistor, One Computer Running Arduino IDE, One 10K&Omega; trimmer potentiometer, One Redboard, One Photoresistor, One LED

# Assembly Procedures

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2113.jpg)

<p align="center">

*This image shows *


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2114.jpg)

<p align="center">

*This image shows *


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2115.jpg)

<p align="center">

*This image shows *


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2116.jpg)

<p align="center">

*This image shows *

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2117.jpg)

<p align="center">

*This image shows *

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2118.jpg)

<p align="center">

*This image shows *

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2119.jpg)

<p align="center">

*This image shows *

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2120.jpg)

<p align="center">

*This image shows *

# Test Equipment
1. Oscilloscope

# Test Results
1. Part 1 is represented through the following code. The code turns an LED on for one second, then off for one second, repeatedly:

void setup() 
{
  pinMode(LED_BUILTIN, OUTPUT);
}

<p align="center">

*The above portion of code is responsible setting up the function once you press reset or power the board. It also initializes the digital pin LED_BUILTIN as an output.*


void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  
  delay(1000);                      
  digitalWrite(LED_BUILTIN, LOW);   
  delay(1000);                      
}

<p align="center">

*The above portion of code begins by creating a loop function which ensures that the code with run over and over again forever. The code begins by turning the LED on at a high voltage, then waits a second, turns the LED on again but at a low voltage, and finally waits another second. This loop will repeat indefinitely.*

2. 



# Discussion

After decreasing the delay between the write instructions, the LED continued to blink but appeared to stay constantly illuminated when the delay value was reduced to 10 milliseconds. This phenomenon, known as "persistence of vision," plays a significant role in fields like displays and animation, where rapidly changing images or frames per second create the illusion of continuous motion or a static image. This effect is essential in technologies such as television screens, computer monitors, and movie projectors, where rapid flashing of light at high frequencies tricks the human eye into perceiving a smooth, uninterrupted visual output.

Part 2:
a. What is the difference between an analog and a digital signal?
b. In your lab report, list a few examples of real-world examples that can be described by an analog
signal. Likewise, what are the two states which can be conveyed by a digital signal?
c. What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED
blinking time?

Part 3: 
Does the LED turn on immediately after blocking the light? What about when you remove the object
blocking the light, does the LED turn off immediately? Why?

Part 4:
Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED
brightness when you turn the knob of the potentiometer.

# Conclusion
In this lab, we gained practical experience with Arduino programming and microcontroller systems. We learned how to control an LED with both digital and analog inputs, simulate analog signals using PWM, and use sensors like potentiometers and photoresistors to interact with our circuits. The hands-on experience with Arduino provided valuable insights into microcontroller programming and its real-world applications.

