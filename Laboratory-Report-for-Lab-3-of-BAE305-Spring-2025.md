Welcome to the BAE305-SP25-Lab wiki!
# Laboratory Report for Lab 3 of BAE305 Spring 2025
# Lab 3 - Let's Switch: Transistors as Switches
* By: Mia Larned and Cooper Correa 
* February 17,2025

# Summary


# Materials
One 1K&Omega; Resistor, One 2.2&Omega; Resistor, One 270&Omega; Resistor, One LED, One sliding switch, One electric motor, One NTE 125 diode, One 1K&Omega; trimmer potentiometer, One TIP31C transistor

# Assembly Procedures

1. a) Verify the three resistor values in the series circuit Using the DMM.

-The multimeter's leads is connected to both sides of each resistor.

-It is ensured that the multimeter was on the appropriate setting to measure resistance in Ohms.

1. b) The series circuit is built by soldering resistors and wires in place in a solder protoboard.

(![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2012.HEIC))
<p align="center">
*This image shows *

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2013.HEIC)
<p align="center">
*This image shows *

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2014.HEIC)
<p align="center">
*This image shows *

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2015.HEIC)
<p align="center">
*This image shows *

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2016.HEIC)
<p align="center">
*This image shows *




-One 1KΩ resistor, one 2.2KΩ resistor, and one 5.1KΩ resistor are connected in series on the protoboard with the majority of their ends leading out the back of the protoboard.

-The beginning of the 2.2KΩ resistor is connected to the positive labeled lane of the protoboard and the end of the 5.1KΩ is connected to the negative labeled lane of the protoboard.

-One set of wires stick out of the positive and negative labeled lanes on the protoboard to allow connection to the DC power supply.

-The ends of the resistors and wires that stick out of the back of the protoboard are then soldered in place using the soldering station and solder.

![]()
<p align="center">
*This image shows our series circuit from our Lab 2 Manual written by Carlos Jarro*

1.1. The created series circuit is measured for voltage drop and current.

-The DMM is used to measure voltage drop across resistors by placing the leads at the ends of each resistor. 

-The DMM is connected in series in the circuit by connecting one lead to the end of one wire sticking out of the board and the other lead to the DC power supply to measure current.

2. a) Verify the five resistor values in the series circuit Using the DMM.

-The multimeter's leads is connected to both sides of each resistor.

-It is ensured that the multimeter was on the appropriate setting to measure resistance in Ohms.

2. b) The parallel circuit is built by placing wires and resistors in a prototyping breadboard.

-One 4.7KΩ resistor is placed at the beginning node of the 6.8KΩ and 15KΩ resistor that are in series with one another and in parallel with one 220KΩ resistor and one 2.2KΩ resistor.

-The beginning of the 4.7KΩ resistor is connected to the positive labeled lane of the breadboard and the lane of the end of the 15KΩ resistor is connected to the negative labeled lane of the breadboard via wire.

-One set of wires stick out of the positive and negative labeled lanes on the breadboard that are connected to the resistors to allow connection to the DC power supply.

![]()
<p align="center">
*This image shows our parallel circuit, from our Lab 2 Manual written by Carlos Jarro*

2.1 The currents of the different labels on the circuit are measured.

-The DC power supply is connected to the DMM to verify that the DCPS is within .1V of the stated voltage.

![]()
<p align="center">
*This image shows the DC power supply being within 0.1V of the DMM measurement*

-The DMM is connected in series between each of the nodes to measure the current at that label in the circuit.

2.2 The voltage drops across the resistors in the circuit are measured.

-The leads of the DMM are connected to the ends of each resistor in the circuit to measure their voltage drop.

2.3 Remove R5 and replace the DCPS with one wire to join the end of R1 with the end of R3 to measure Norton equivalent current.

-The DMM is switched to become an Ohm meter to measure the equivalent resistance for the whole circuit.

# Test Equipment
1. Fluke 87 V DMM
2. DC Power Supply

# Test Results
1. The table below shows the verification of resistor values using the DMM for Part 1.

**Table 1: Real Values of the Resistors for Part 1**
|Resistor (Nominal Value)|Actual Value (&Omega;)|
|----------|----------|
|2.2 &Omega;|2.7|
|270 &Omega;|267.7|
|1000 &Omega;|992|
   
2. The results obtained for Part 1.1 of this lab are shown in the table below.

**Table 2: Measurements in a Circuit with an LED Directly Connected to a Switch**
|Test Point|Voltage (Switch On)|Voltage (Switch Off)|
|----------|----------|----------|
|T1|5 V|5 V|
|T2|1.87 V|5 V|
|T3|0 V|3.7 V|
|T4|0 V|0 V|
|Component|Voltage Across (Switch On)|Voltage Across (Switch Off)|
|R1|3.12 V|0 V|
|LED1|1.878 V|0 V|
|S1|0 V|0 V|
| |Current Through (Switch On)|Current Through (Switch Off)|
|LED1|11.68 mA|0.2 &mu;A|

3. The results obtained for Part 1.2 for this lab are shown in the table below.

**Table 3: Measurements in a Circuit with an LED Connected Through a Transistor**
|Test Point|Voltage (Switch On)|Voltage (Switch Off)|
|----------|----------|----------|
|T1|5 V|5 V|
|T2|1.894 V|5 V|
|T3|0.016 V|3.69 V|
|T4|0 V|0 V|
|T5|0.696 V|0 V|
|T6|4.99 V|0 V|
|T7|5 V|5 V|
|Component|Voltage Across (Switch On)|Voltage Across (Switch Off)|
|R1|3.094 V|0 V|
|LED1|1.876 V|6.8 mV|
|R2|4.31 V|0 V|
|S1|0 V|4.52 V|
| |Current Through (Switch On)|Current Through (Switch Off)|
|LED1 (IC)|11.5 mA|0.2 &mu;A|
|R2 (IB)|4.34 mA|0.2 &mu;A|

4. The results obtained for Part 1.3 for this lab are shown in the table below.

**Table 4: Controlling LED Current Using a Transistor**
|Test Point|Voltage (Dim LED)|Voltage (Midpoint 1)|Voltage (Midpoint 2)|Voltage (Bright LED)|
|----------|----------|----------|----------|----------|
|T2|4.74 V|4.62 V|4.20 V|2.18 V|
|T3 (VCE)|2.935 V|2.755 V|2.28 V|0.143 V|
|T5 (VBE)|0.564 V|0.576 V|0.596 V|0.631 V|
|T6|0.577 V|0.593 V|0.628 V|0.741 V|
|Component|Voltage Across (Dim LED)|Voltage Across (Midpoint 1)|Voltage Across (Midpoint 2)|Voltage Across (Bright LED)|
|R1|0.244 V|0.381 V|0.798 V|2.84 V|
|LED1|1.833 V|1.861 V|1.909 V|2.033 V|
|R2|0 V|0.017 V|0.032 V|0.121 V|
| |Current Through (Dim LED)|Current Through (Midpoint 1)|Current Through (Midpoint 2)|Current Through (Bright LED)|
|LED1 (IC)|0.94 mA|1.43 mA|2.93 mA|10.6 mA|
|R2 (IB)|11.2 &mu;A|16.2 &mu;A|31.6 &mu;A|112.7 &mu;A|
|Gain (IC/IB)| | | | |

5. The results obtained for Part 1.4 for this lab are shown in the table below.

**Table 5: Controlling Motor Current and Speed using a Transistor**
|Test Point|Voltage (Slow Motor)|Voltage (Midpoint 1)|Voltage (Midpoint 2)|Voltage (Fast Motor)|
|----------|----------|----------|----------|----------|
|T2|4.82 V|4.84 V|4.80 V|4.77 V|
|T3 (VCE)|4.082 V|2.388 V|1.609 V|0.263 V|
|T5 (VBE)|0.644 V|0.663 V|0.675 V|0.681 V|
|T6|1.169 V|1.156 V|1.26 V|1.57 V|
|Component|Voltage Across (Slow Motor)|Voltage Across (Midpoint 1)|Voltage Across (Midpoint 2)|Voltage Across (Fast Motor)|
|R1|0.163 V|0.145 V|0.17 V|0.214 V|
|M1|0.733 V|2.788 V|3.52 V|4.5 V|
|R2|0.518 V|0.489 V|0.581 V|0.891 V|
| |Current Through (Dim LED)|Current Through (Midpoint 1)|Current Through (Midpoint 2)|Current Through (Bright LED)|
|M1 (IC)|72.3 mA|64 mA|77.8 mA|100.9 mA|
|R2 (IB)|0.52 mA|0.5 mA|0.59 mA|0.9 mA|
|Gain (IC/IB)| | | | |


# Discussion
Discussion Question 1: How does the current through the LED compare between circuits
1 and 2?
Discussion Question 2: The datasheet mentions a maximum voltage drop (VCE) of 1.2V at
saturation. We would like a much smaller value, such as the fraction of a volt that you
measured in the first circuit across the switch, S1, when it is on. How does your
measured VCE compare to the one listed in the datasheet? Do you think we are
operating this transistor in the saturation region?

Discussion Question 1: What is the voltage drop (VCE) across the transistor (Q1) when
the motor is in the Fast setting? How does this compare with the circuit that drove the
LED?
Discussion Question 2: How much current is going through the motor in the Fast
setting? How does this compare to the current that the LED circuit used? If the switch
was only just barely able to meet the current requirements of the LED, could it support
the motor directly or would the transistor switch be required?

# Conclusion
  
