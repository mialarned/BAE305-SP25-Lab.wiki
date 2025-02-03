Welcome to the BAE305-SP25-Lab wiki!
# Laboratory Report for Lab 1 of BAE305 Spring 2024
# Lab 1 – Knowing Your Instruments
* By: Mia Larned and Cooper Correa 
* February 3,2025

# Summary
The goal of this lab is to learn to use a variety of lab equipment and measuring devices. We became familiar with the Oscilloscope, Function Generator, D.C. Power Supply, and the digital multimeter. Additionally, we were introduced to GitHub, the lab report formatting application that will be utilized for the remainder of the semester. We measured resistances of a variety of resistors using the multimeter. We also measured the capacitance of four different capacitors using the multimeter. Then, we measured the output voltages of the D.C. Power Supply through attaching the leads to the multimeter and comparing our results to that of the display of the power supply. We, then, connected a resistor to the function generator and recorded the amplitude and frequency of the sinusoidal wave shown on the oscilloscope. We observed these parameters using four different methods: "counting squares," using the oscilloscope's cursor, using measurement features on the oscilloscope, and using the multimeter. Finally, we participated in an introductory course to learn about GitHub and created a repository within our accounts to store the lab reports. This report is stored in this repository as a wiki. While measuring the resistors and capacitors, we found that their expected values were consistent with what we had measured. We also found that the D.C. Power Supply produced the output voltage that it was expected to. As we used each of the four methods to find amplitude and frequency of the sine wave, we found that the visual methods were the least accurate and yielded significant error. This reinforced our usage of the systems' features in order to collect representative data. 

# Materials
4 Different Resistors,One 10K&Omega; Resistor, 4 Different Capacitors

# Assembly Procedures

1. We measure the resistance of each of the 4 resistors.

-We connected the multimeter's leads to either side of the resistor, as the picture below shows. 

-We ensured that the multimeter was on the appropriate setting to measure resistance in Ohms.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_1877.jpeg)
<p align="center">
*This picture illustrates how we measured the resistance of a resistor.*

2. We measure the capacitance of each of the 4 capacitors.

-We connected the multimeter's leads to either side of the capacitor, as the picture below shows. 

-We ensured that the multimeter was on the appropriate setting to measure capacitance in Farads.


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_1880.jpeg)
<p align="center">
*This image shows how we measured capacitance across the capacitor*

-In order to account for polarity, we also recorded the capacitance with the following orientation and noted any difference in value.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_1879.jpeg)
<p align="center">
*This image shows an alternative way we measured capacitance so we could understand if the difference would affect our results*

3. We measure the output voltage of the DC Power Supply.

-We connect the leads of the DC Power Supply to the leads of the multimeter.

-We ensure that the settings of the multimeter aligned with the value we were measuring, voltage.

-We use the knob of the power supply to obtain desired voltage output (1.5V, 7V, 12V) and record the corresponding voltage measured by the multimeter.

-We repeat this process with each different auxiliary port, 12V and 3.33/5V, and record the data. 

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_1878.jpeg)"
<p align="center">
*This image shows us measuring the output voltage of the DC power supply of the 3.3/5 V auxiliary port*

4. We determine the amplitude and frequency of the sine wave on the oscilloscope display.

-From the previous set up, we connect the 10k&Omega; Resistor to the output of the function generator.

-We adjust the function generator's settings to produce 2kHz sine wave of maximum amplitude.

-For the first method, we count the squares, on the grid of the oscilloscope, horizontally between the two maximum points. We record this number as the frequency. Then, we count the squares vertically, from the axis to the maximum point. We record this number as the amplitude.

-We record the dimensions of the squares, so we can estimate both values.

-For the second method, we used the position knob on the oscilloscope to scroll and find the horizontal difference between the maximum points on the wave. We recorded the initial position and final position and subtracted the values to obtain the frequency. We used the same knob and changed the setting to scroll about the y-axis to determine the amplitude.

-For the third method, alter Cursor 1 to measure frequency. Record Value. Alter Cursor 1 to Max in order to record the amplitude.

-For the fourth method, connect the DMM and utilize to the range and min max button to collect the frequency and amplitude values.



# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. DC Power Supply

# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.

# Test Results
1. The results obtained for step 1.1 of this lab are shown in the table below.

**Resistor Values Table**
|Color Code|Expected Value(&Omega;)|Maximum Resistance(&Omega;)|Minimum Resistance (&Omega;)|Measured Value (&Omega;)|Within Tolerance|
|----------|----------|----------|----------|----------|----------|
|Red,red,gold,gold|2.2|2.31|2.09|2.3|Yes|
|Brown,green,brown,gold|150|157.5|142.5|149.8|Yes|
|Orange,orange,red,gold|3300|3465|3135|3294|Yes|
|Brown,black,blue,gold|10M|10.5M|9.5M|10.13M|Yes|
   
2. The results obtained for step 1.2 of this lab are shown in the table below.

**Capacitor Values Table**
|Capacitor Type|Expected Value (F)|Maximum Value (F)|Minimum Value (F)|Measured Value (F)|Measured Linearly (F)|Within Tolerance|
|----------|----------|----------|----------|----------|----------|----------|
|Electrolytic|1 &mu;|1.2 &mu;|0.8 &mu;|1.11 &mu;|1.11 &mu;|Yes|
|Electrolytic|10 &mu;|12 &mu;|8 &mu;|10.5 &mu;|10.5 &mu;|Yes|
|Ceramic|1 n|1.1 n|0.9 n|1.38 n|1.38 n|No|
|Ceramic|0.3 n|0.315 n|0.285 n|0.32 n|0.31 n|Yes|

3. The results obtained for step 1.3 for this lab are shown in the table below.

**DC Power Supply Outputs of Main Port**
|Displayed Output (V)|Measured Output (V)|
|----------|----------|
|1.5|1.5|
|7|7|
|12|12.01|

**DC Power Supply Outputs of 12V Auxiliary Port**
|Displayed Output (V)|Measured Output (V)|
|----------|----------|
|1.5|11.85|
|7|11.85|
|12|11.85|

**DC Power Supply Outputs of 3.3/5V Auxiliary Port**
|Displayed Output (V)|Measured Output (V)|
|----------|----------|
|1.5|3.388|
|7|3.388|
|12|3.388|

4. The results obtained for step 1.4 for this lab are shown in the table below.

**Amplitude and Frequency of Sine Wave of 10K&Omega; Resistor Connected to Function Generator**
|Method|Frequency (kHz)|Amplitude (mV)|
|----------|----------|----------|
|"Counting Squares"|5|500|
|Moveable Oscilloscope Cursor|5.102|512|
|Oscilloscope Measurement Features|4.931|488|
|DM Multimeter|4.926|345.2|

# Discussion
Answer every the lab questions in this section. You should do it within a written paragraph like the next one.

We were able to measure all the resistors and found out that only R5's value was not whithin the tolerance as shown in table X

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

Do the instruments agree with the expected value?
Does polarity affect the measurement of the electrolytic capacitor?
Discussion Question 1: Do the instruments agree with each other? Why?
Discussion Question 2: Do the instruments agree? Why?

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.