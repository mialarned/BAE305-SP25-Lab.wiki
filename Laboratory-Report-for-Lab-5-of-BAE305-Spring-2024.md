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


2. In Part 2, we controlled the LED using the potentiometer. The following code was used to read the analog input and print it into the Serial Monitor. This was a preliminary 

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability
}


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2115.jpg)

<p align="center">

*This image shows the Serial Monitor as we slowed down the blinking of the LED.*

3. In Part 3, we controlled the LED using the photoresistor. The following code turns on the LED when the photoresistor senses that the brightness of the area surrounding is low.

void setup() 

{
  pinMode(LED_BUILTIN, OUTPUT);

  Serial.begin(9600);
}

*The first part of this code is responsible for starting the code when reset or power is pressed on the board. It also initializes the digital pin LED_BUILT_IN as an output and initializes serial communication at 9600 bits per second.*

void loop() 

{int sensorValue = analogRead(A0);

  Serial.println(sensorValue);
  delay(1)

*The above portion of code begins by creating a loop function which ensures that the code with run over and over again forever. It defines the integer variable "sensorValue" as the value read at analog pin 0. It then prints the value read and stops for 1 second.*

;if(analogRead(A0) <= 10) 

{digitalWrite(LED_BUILTIN, HIGH);}

else
{
  digitalWrite(LED_BUILTIN, LOW)
;}}

*This final portion of the code is an if-else statement that turns the LED on when the sensorValue, collected by the photoresistor, is less than or equal to 10 and otherwise keeps the LED off. The on and off functions are fostered through the utilization of digital commands, rather than analog.*

4. In Part 4, we used Pulse Width Modulation to alter the brightness of the LED. 



# Discussion

After decreasing the delay between the write instructions, the LED continued to blink but appeared to stay constantly illuminated when the delay value was reduced to 10 milliseconds. This phenomenon, known as "persistence of vision," plays a significant role in fields like displays and animation, where rapidly changing images or frames per second create the illusion of continuous motion or a static image. This effect is essential in technologies such as television screens, computer monitors, and movie projectors, where rapid flashing of light at high frequencies tricks the human eye into perceiving a smooth, uninterrupted visual output.

An analog signal is a continuous signal that varies smoothly over time, providing an infinite number of data values. In contrast, a digital signal is discrete, using binary states to represent information. Real-world examples of analog signals include sound waves, temperature readings, and the position of a moving object. On the other hand, digital signals convey information using two distinct states, such as "on" or "off.". When using a potentiometer to control the LED blinking time in an experiment, the Serial Monitor's refresh rate changes depending on the blinking speed. As the blinking slows down, the refresh rate increases, with the value nearing 1023 as the LED blinks at longer intervals. Conversely, when the blinking speeds up, the refresh rate decreases, approaching 0 when the LED appears almost continuously on.

When testing different objects to block the light on the photoresistor, we observe that the minimum and maximum analog values detected by the circuit are 3 and 955, respectively. The LED does turn on immediately after blocking the light because the photoresistor's resistance increases in the absence of light, triggering the LED. Similarly, when the object is removed and light hits the photoresistor again, the LED turns off immediately. This happens because the change in light causes the photoresistor's resistance to decrease, quickly altering the voltage and turning off the LED. The immediate response is due to the real-time measurement and adjustment of the analog values being continuously monitored by the circuit. Additionally, the values in our code are measured values, therefore they are designed to trigger the correct response based on the value that we know is accurate to the resistor. 

When the oscilloscope is connected to the LED pin and the potentiometer knob is adjusted, we observe the effects of Pulse Width Modulation on the LED. As the potentiometer value increases, the width of the PWM signal also increases, which causes the LED to become brighter. This happens because a larger pulse width means the LED is "on" for a longer portion of the cycle, allowing more current to flow and increasing its brightness. Conversely, when the potentiometer value decreases, the pulse width becomes narrower, causing the LED to dim. In this case, the LED stays "on" for a shorter amount of time during each cycle, reducing the overall brightness.

# Conclusion
In this lab, we gained practical experience with Arduino programming and microcontroller systems. We learned how to control an LED with both digital and analog inputs, simulate analog signals using PWM, and use sensors like potentiometers and photoresistors to interact with our circuits. The hands-on experience with Arduino provided valuable insights into microcontroller programming and its real-world applications.

