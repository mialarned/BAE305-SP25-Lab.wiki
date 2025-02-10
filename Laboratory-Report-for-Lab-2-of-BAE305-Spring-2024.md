Welcome to the BAE305-SP25-Lab wiki!
# Laboratory Report for Lab 2 of BAE305 Spring 2024
# Lab 2 - For Good Measure: Basic Circuits
* By: Mia Larned and Cooper Correa 
* February 10,2025

# Summary
The goal of this lab is to learn to use a variety of lab equipment and measuring devices. We became familiar with the Oscilloscope, Function Generator, D.C. Power Supply, and the digital multimeter. Additionally, we were introduced to GitHub, the lab report formatting application that will be utilized for the remainder of the semester. We measured resistances of a variety of resistors using the multimeter. We also measured the capacitance of four different capacitors using the multimeter. Then, we measured the output voltages of the D.C. Power Supply through attaching the leads to the multimeter and comparing our results to that of the display of the power supply. We, then, connected a resistor to the function generator and recorded the amplitude and frequency of the sinusoidal wave shown on the oscilloscope. We observed these parameters using four different methods: "counting squares," using the oscilloscope's cursor, using measurement features on the oscilloscope, and using the multimeter. Finally, we participated in an introductory course to learn about GitHub and created a repository within our accounts to store the lab reports. This report is stored in this repository as a wiki. While measuring the resistors and capacitors, we found that their expected values were consistent with what we had measured. We also found that the D.C. Power Supply produced the output voltage that it was expected to. As we used each of the four methods to find amplitude and frequency of the sine wave, we found that the visual methods were the least accurate and yielded significant error. This reinforced our usage of the systems' features in order to collect representative data. 

# Materials
Solder Protoboard, Solder, One Soldering Station, One 1K&Omega; Resistor, Two 2.2K&Omega; Resistor, One 5.1K&Omega; Resistor, One 4.7K&Omega; Resistor, One 6.8K&Omega; Resistor, One 15K&Omega; Resistor, One 220K&Omega; Resistor

# Assembly Procedures

1. a) Verify the three resistor values in the series circuit Using the DMM.

-The multimeter's leads is connected to both sides of each resistor, as the picture below shows. 

-It is ensured that the multimeter was on the appropriate setting to measure resistance in Ohms.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_1877.jpeg)
<p align="center">
*This picture illustrates how we measured the resistance of a resistor.*

1. b) The series circuit is built by soldering resistors and wires in place in a solder protoboard.

-One 1K&Omega resistor, one 2.2K&Omega resistor, and one 5.1K&Omega resistor are connected in series on the protoboard with the majority of their ends leading out the back of the protoboard.

-The beginning of the 2.2K&Omega resistor is connected to the positive labeled lane of the protoboard and the end of the 5.1K&Omega is connected to the negative labeled lane of the protoboard.

-One set of wires stick out of the positive and negative labeled lanes on the protoboard to allow connection to the DC power supply.

-The ends of the resistors and wires that stick out of the back of the protoboard are then soldered in place using the soldering station and solder.

1.1 The created series circuit is measured for voltage drop and current.

-The DMM is used to measure voltage drop across resistors by placing the leads at the ends of each resistor. 

-The DMM is connected in series in the circuit by connecting one lead to the end of one wire sticking out of the board and the other lead to the DC power supply to measure current.

2. Verify the five resistor values in the series circuit Using the DMM.

-The multimeter's leads is connected to both sides of each resistor.

-It is ensured that the multimeter was on the appropriate setting to measure resistance in Ohms.

2.1




# Test Equipment
1. Fluke 87 V DMM
4. DC Power Supply


# Test Results
1. The table below shows the verification of resistor values using the DMM for Part 1.

**Resistor Values Table for Part 1**
|Expected Value(K&Omega;)|Measured Value (K&Omega;)|
|----------|----------|
|1|0.989|
|2.2|2.171|
|5.1|5.03|
   
2. The results obtained for Part 1.1 of this lab are shown in the table below.

**Voltage Drop Across Resistors in Series Table**
|Resistor|Measured Voltage Drop (V)|Current (mA)|
|----------|----------|----------|
|R1|1.21|1.24|
|R2|2.655|1.24|
|R3|6.14|1.24|

3. The table below shows the verification of resistor values using the DMM for Part 2.

**Resistor Values Table for Part 2**
|Expected Value(K&Omega;)|Measured Value (K&Omega;)|
|----------|----------|
|4.7|4.68|
|6.8|6.74|
|15|14.64|
|220|216.4|
|2.2|2.153|

4. The results obtained for Part 2.1 for this lab are shown in the table below.

**Current Through Resistors in Parallel Circuit**
|Current Label|Measured Value (A)|
|----------|----------|
|I1|1.84 m|
|I2/3|0.19 m|
|14|16.5 &mu;|
|15/IL|1.66 m|

5. The results obtained for Part 2.2 for this lab are shown in the table below.

**Voltage Drop Across Resistors in Parallel Circuit**
|Voltage|Measured Voltage Drop (V)|Calculated Voltages (V)|
|----------|----------|----------|
|V1|8.48|8.6112|
|V2|1.105|1.2806|
|V3|2.403|2.7816|
|V4|3.508|3.706|

6. The results obtained for Part 2.3 for this lab are shown in the table below.

**Thevenin-Norton Equivalents in Parallel Circuit**
| |Measured|Calculated|
|----------|----------|----------|
|VTH|9.66 V|9.701 V|
|IN|2.58 mA|2.553 mA|
|RTH/RN|3.777 K&Omega;|3.799 K&Omega;|


# Discussion
Discussion Question 1: Are the measured currents in agreement with Kirchhoff’s Current Law?
Discussion Question 2: Compare the measured values and the calculated values. Are these in
agreement with Kirchhoff’s Voltage Law?
Discussion Question 3: Calculate the power delivered by the power supply and the power
dissipated by every resistor. Is the power delivered by the power supply equal to the total power
dissipated?
Discussion Question 4: Using circuit analysis, calculate RTH, IN, and VTH, and compare them with
the measured values. Are the calculated values in agreement with the measured values?


# Conclusion
This lab allows for the completion of several tasks to utilize electronic testing equipment, understanding units, values, and tolerances of electronic equipment, and discovering capabilities and limits of the instruments and equipment. Testing found that resistors used were in tolerance, instruments agreed with each other with little discrepancy, and that there are different techniques that can cause slight variance in the readings of the measurements from the instruments. Overall, this lab proved to be useful in learning the important instruments and electrical components provided in a circuits lab, allowing this team to be successful in future lab endeavors. 
