Welcome to the BAE305-SP25-Lab wiki!
# Laboratory Report for Lab 1 of BAE305 Spring 2024
# Lab 1 – Knowing Your Instruments
* By: Mia Larned and Cooper Correa 
* February 3,2025

# Summary
The goal of this lab is to learn to use a variety of lab equipment and measuring devices. We became familiar with the Oscilloscope, Function Generator, D.C. Power Supply, and the digital multimeter. Additionally, we were introduced to GitHub, the lab report formatting application that will be utilized for the remainder of the semester. We measured resistances of a variety of resistors using the multimeter. We also measured the capacitance of four different capacitors using the multimeter. Then, we measured the output voltages of the D.C. Power Supply through attaching the leads to the multimeter and comparing our results to that of the display of the power supply. We, then, connected a resistor to the function generator and recorded the amplitude and frequency of the sinusoidal wave shown on the oscilloscope. We observed these parameters using four different methods: "counting squares," using the oscilloscope's cursor, using measurement features on the oscilloscope, and using the multimeter. Finally, we participated in an introductory course to learn about GitHub and created a repository within our accounts to store the lab reports. This report is stored in this repository as a wiki. While measuring the resistors and capacitors, we found that their expected values were consistent with what we had measured. We also found that the D.C. Power Supply produced the output voltage that it was expected to. As we used each of the four methods to find amplitude and frequency of the sine wave, we found that the visual methods were the least accurate and yielded significant error. This reinforced our usage of the systems' features in order to collect representative data. 

# Materials
4 Different Resistors, 4 Different Capacitors

# Assembly Procedures
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.

1. What *YOU* did. How *YOU* did it.
2. We solder the resistors to a solder bread board.
- We set the temperature of the soldering iron to 700 &deg;C.
- We tinned the soldering iron.
- We made contact of the soldering iron, the component to be soldered, and some solder. Below is a picture.

![A test image](https://github.com/cjarro-uky/BAE305-SP24-Lab1/blob/main/Cable.jpg)
*Caption goes here*

Or perhaps a nicer smaller, centered image like this (using html):
<p align="center">
<img width=50% src="https://github.com/cjarro-uky/BAE305-Lab-Template/blob/main/LED.jpg">
</p>
<p align="center">
  <em>Caption goes here too</em>
</p>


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
The results obtained for step 1.1 of this lab are shown in the table below.

**Resistor Values Table**
|Expected Value (&Omega;)|Measured Value (&Omega;)|Within Tolerance|
|----------|----------|----------|
|100K|99.89K|Yes|
|21|45|No|
   
2. The results obtained for step 1.2 of this lab are shown in the table below.

**Capacitor Values Table**
|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|1|1.05|Yes|
|0.0002|0.032|No|

3. The code we wrote had several bugs but with some help we made it work. The values displayed for the sensor measurement were XX.XX for a physical distance of XX.XX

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