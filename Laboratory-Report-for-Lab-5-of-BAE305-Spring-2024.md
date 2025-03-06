# Laboratory Report for Lab 5 of BAE305 Spring 2025
# Lab 5 - The Brain: Microcontrollers
* By: Mia Larned and Cooper Correa 
* March 5,2025


# Summary

The purpose of this lab was to learn the basics of operating and integrating microcontrollers into circuits. We utilized an Arduino, as the microcontroller, to practice its applications. While becoming familiar with Arduino and its associated computer system, we controlled an LED with both digital and analog inputs, observed the functionality of photoresistors and potentiometers, practiced developing code with them, and simulated analog signals using pulse width modulation. Through each variable circuit used to alter the brightness or duration of blinking of the LED, we monitored the different ways in which each component could be utilized to develop applicable functions. We also visually observed the potentiometer's value on both brightness of the LED and pulse width modulation of the oscilloscope display. 

# Materials
One 330&Omega; Resistor, One 10k&Omega; Resistor, One Computer Running Arduino IDE, One 10K&Omega; trimmer potentiometer, One Redboard, One Photoresistor, One LED

# Assembly Procedures

1) The RedBoard, Arduino IDE, 330Ω resistor, LED, and wires are utilized to blink the LED.

1.1) The RedBoard and breadboard are screwed and taped, respectively, to the sparkfun base.

1.2) The RedBoard is then connected to the computer via the usb cable from the sparkfun kit. Arduino IDE is downloaded and running on the connected computer.

1.3) In Arduino IDE, the Arduino UNO is selected using the correct COM port. 

1.4) In Arduino IDE, the blink file is open under the files, examples tab and downloaded.

1.5) A 330Ω resistor and LED are connected in series to pin 13 on the RedBoard. The resistor is connected to pin 13, the long end of the LED is attached to the resistor, and the short end of the LED is attached to ground.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2113.jpg)

<p align="center">

*This image shows the circuit described above*

1.6) In Arduino IDE, the code is rewritten to decrease the delay of the blinking of the LED until the LED appears to stay constantly illuminated.

2) The RedBoard, Arduino IDE, 330Ω resistor, LED, potentiometer, and wires are utilized to control the LED with the potentiometer.

2.1) The previous circuit is left as is. The potentiometer is connected to the RedBoard by connecting it the the 5V and Ground pins, and the variable resistance pin is connected to A0.
 
![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2114.jpg)

<p align="center">

*This image shows the circuit described above*

2.2) In Arduino IDE, AnalogReadSerial is utilized to view the serial monitor outputs. The Baud Rate on the monitor is set to 9600bps.

2.3) The code from Part 1 is combined with the AnalogReadSerial code to be able to control the LED blinking. In the code, the blinking time is set to be the value read from the potentiometer.

3) The RedBoard, Arduino IDE, 330Ω resistor, 10kΩ resistor, LED, photoresistor, and wires are utilized to control the LED with the photoresistor.

3.1) The previous circuit is left as is. The potentiometer is removed from the RedBoard and replaced by the phot resistor in series to with the 10kΩ resistor. The 5V pin is now connected to the photoresistor, the resistor is connected to ground, and a wire connects the node between the photoresistor and resistor to pin A0.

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

4) The RedBoard, Arduino IDE, 330Ω resistor, LED, potentiometer, oscilloscope, and wires are utilized to control the LED with the potentiometer.

4.1) The circuit from Part 2 is utilized. The LED pin is now connected to a pin that is PWM capable.

4.2) In Arduino IDE, the voltage from the potentiometer is read and mapped, switching from a value from 0 to 1023 to a value from 0 to 255 using the function "map(value, fromLow, fromHigh, toLow, toHigh)". This mapped value is written to the LED pin using the function "analogWrite(pin, mappedvalue).

4.3) The oscilloscope is connected to the circuit through the LED pin. In Arduino IDE, the signal is monitored, and, on the breadboard, the brightness of the LED is monitored.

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

After decreasing the delay between the write instructions, the LED continued to blink but appeared to stay constantly illuminated when the delay value was reduced to 10 milliseconds. This phenomenon, known as "persistence of vision," plays a significant role in fields like displays and animation, where rapidly changing images or frames per second create the illusion of continuous motion or a static image. This effect is essential in technologies such as television screens, computer monitors, and movie projectors, where rapid flashing of light at high frequencies tricks the human eye into perceiving a smooth, uninterrupted visual output.

An analog signal is a continuous signal that varies smoothly over time, providing an infinite number of data values. In contrast, a digital signal is discrete, using binary states to represent information. Real-world examples of analog signals include sound waves, temperature readings, and the position of a moving object. On the other hand, digital signals convey information using two distinct states, such as "on" or "off.". When using a potentiometer to control the LED blinking time in an experiment, the Serial Monitor's refresh rate changes depending on the blinking speed. As the blinking slows down, the refresh rate increases, with the value nearing 1023 as the LED blinks at longer intervals. Conversely, when the blinking speeds up, the refresh rate decreases, approaching 0 when the LED appears almost continuously on.

When testing different objects to block the light on the photoresistor, we observe that the minimum and maximum analog values detected by the circuit are 3 and 955, respectively. The LED does turn on immediately after blocking the light because the photoresistor's resistance increases in the absence of light, triggering the LED. Similarly, when the object is removed and light hits the photoresistor again, the LED turns off immediately. This happens because the change in light causes the photoresistor's resistance to decrease, quickly altering the voltage and turning off the LED. The immediate response is due to the real-time measurement and adjustment of the analog values being continuously monitored by the circuit. Additionally, the values in our code are measured values, therefore they are designed to trigger the correct response based on the value that we know is accurate to the resistor. 

When the oscilloscope is connected to the LED pin and the potentiometer knob is adjusted, we observe the effects of Pulse Width Modulation on the LED. As the potentiometer value increases, the width of the PWM signal also increases, which causes the LED to become brighter. This happens because a larger pulse width means the LED is "on" for a longer portion of the cycle, allowing more current to flow and increasing its brightness. Conversely, when the potentiometer value decreases, the pulse width becomes narrower, causing the LED to dim. In this case, the LED stays "on" for a shorter amount of time during each cycle, reducing the overall brightness.

# Conclusion
In conclusion, this lab provided valuable hands-on experience with microcontrollers, specifically the Arduino, and their applications in controlling various components like LEDs. We explored the functionality of photoresistors and potentiometers, utilizing them to adjust LED brightness and blinking patterns. By experimenting with Pulse Width Modulation, we observed how varying the potentiometer's value affected the duty cycle and, consequently, the LED’s brightness. Additionally, we learned the importance of real-time signal measurement, as evidenced by the immediate response of the LED when blocking or removing light from the photoresistor. Through these exercises, we gained a deeper understanding of how microcontrollers can process analog signals and create digital outputs. This hands-on approach not only reinforced theoretical concepts but also allowed us to directly observe the impact of coding and hardware interaction.