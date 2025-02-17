Welcome to the BAE305-SP25-Lab wiki!
# Laboratory Report for Lab 3 of BAE305 Spring 2025
# Lab 3 - Let's Switch: Transistors as Switches
* By: Mia Larned and Cooper Correa 
* February 17,2025


# Summary
The goal of this lab is to better understand the role of diodes and transistors within a circuit. We observed how different orientations and incorporations of components altered the voltage and current of several circuits. We utilized a sliding switch, an LED, an electric motor, a diode, a transistor, and a potentiometer in order to draw conclusions about the expected behavior of each component in certain circumstances. We measured voltage at different terminals and voltage and current across components. These measurements allowed us to monitor the current, gain, and voltage with respect to voltage at different brightness and speed levels. Based on our measurements, we verified that when an LED was connected directly to a switch, its current was solely determined by the switch's state. However, by introducing a transistor, we observed that adjusting the base current allowed us to control the LED’s brightness and the motor’s speed, highlighting the transistor’s function as both an amplifier and a switch.
Additionally, we were able to see that the transistor gain increased or remained relatively constant at different brightness and speeds, whereas the collector-emitter voltage output decreased as brightness and speed increased. 

# Materials
One 1K&Omega; Resistor, One 2.2&Omega; Resistor, One 270&Omega; Resistor, One LED, One sliding switch, One electric motor, One NTE 125 diode, One 1K&Omega; trimmer potentiometer, One TIP31C transistor

# Assembly Procedures

1. a) Verify the three resistor values in the LED driving circuit using the DMM.

- The multimeter's leads is connected to both sides of each resistor.

- It is ensured that the multimeter was on the appropriate setting to measure resistance in Ohms.

1. b) Build an LED driving circuit is built by placing a resistor, wires, LED, and switch in place in a prototyping breadboard.

- The circuit is constructed as follows: a 5V powers supply is connected in series to the 270Ω resistor which is connected in series to the LED which is connected in series to the switch which is connected in series to ground.

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2013.HEIC)
<p align="center">
*This image shows the LED Driving Circuit*

1.1 Measure the voltage through the test points of the circuit and measure the voltage and current through components within the circuit while the switch is both on and off.

- To measure the voltage at the test points, it is ensured that DMM is measuring volts. The black DMM probe is attached to the ground connector of the DCPS. From here, the red DMM probe is placed at test points before the resistor, between the resistor and LED, between the LED and the switch, and after the switch.

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2014.HEIC)
<p align="center">
*This image shows us measuring the voltage across the component, R1.*

- To measure the voltage through the components, the DMM is placed in parallel with each component.

- Only the current through the LED is measured and is measured by changing the DMM to measure amps and placing the DMM in series between the LED and the switch.

- All three steps above are done once with the switch on and again with the switch off. The switch's position can be determined as being on if the LED is on, and off is the LED if off.

1.2 Build a circuit connecting an LED and a switch through a resistor. Measure the voltage through the test points of the circuit and measure the voltage and current through components within the circuit while the switch is both on and off.

- The circuit is constructed by placing a 5V power supply in series to the 270Ω resistor which is in series with the LED which is in series with the collector end of the transistor. The 5V power supply is also connected in series to the switch which is in series with the 1KΩ resistor which is in series with the base of the transistor. The emitter of the transistor is connected to ground.

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2015.HEIC)
<p align="center">
*This image shows the circuit discussed above.*

- To measure the voltage at the test points, it is ensured that DMM is measuring volts. The black DMM probe is attached to the ground connector of the DCPS. From here, the red DMM probe is placed at test points before the 270Ω resistor, between the 270Ω resistor and LED, between the LED and the transistor, after the emitter, between the transistor and 1KΩ resistor, between the 1kΩ resistor and switch, and before the switch.

- To measure the voltage through the components, the DMM is placed in parallel with each component other than the transistor.

- Only the current through the LED and 1KΩ resistor is measured and is measured by changing the DMM to measure amps and placing the DMM in series between the LED and transistor and again between the transistor and 1KΩ resistor.

- All of the last three steps above are done once with the switch on and again with the switch off. The switch's position can be determined as being on if the LED is on, and off if the LED is off.

1.3 Build a circuit connecting an LED and a potentiometer through a transistor to control the LED. Measure the voltage through the test points of the circuit and measure the voltage and current through components within the circuit while the LED is brightest, dimmest, and at two midpoints between the two.

- The circuit is constructed by placing a 5V power supply in series to the 270Ω resistor which is in series with the LED which is in series with the collector end of the transistor. The 5V power supply is also connected in series to a potentiometer which is connected to ground but is also connected in series with the 1KΩ resistor which is in series with the base of the transistor. The emitter of the transistor is connected to ground.

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2016.HEIC)
<p align="center">
*This image shows the circuit discussed above.*

- To measure the voltage at the test points, it is ensured that DMM is measuring volts. The black DMM probe is attached to the ground connector of the DCPS. From here, the red DMM probe is placed at test points before the 270Ω resistor, between the 270Ω resistor and LED, between the LED and the transistor, after the emitter, between the transistor and 1KΩ resistor, and between the 1kΩ resistor and the potentiometer.

- To measure the voltage through the components, the DMM is placed in parallel with each component other than the transistor and potentiometer.

- Only the current through the LED and 1KΩ resistor is measured and is measured by changing the DMM to measure amps and placing the DMM in series between the LED and transistor and again between the transistor and 1KΩ resistor.

- All of the last three steps above are done once with the LED at each brightness level.

1.4 Build a circuit connecting a diode and motor in parallel and a potentiometer through a transistor to control the motor. Measure the voltage through the test points of the circuit and measure the voltage and current through components within the circuit while the Motor is fastest, slowest, and at two midpoints between the two.

- The circuit is constructed by placing a 5V power supply in series to the 2.2KΩ resistor which is in series with the motor and diode that are parallel to one another which is in series with the collector end of the transistor. The 5V power supply is also connected in series to a potentiometer which is connected to ground but is also connected in series with the 1KΩ resistor which is in series with the base of the transistor. The emitter of the transistor is connected to ground.

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2017.HEIC)
<p align="center">
*This image shows the circuit discussed above. *

- To measure the voltage at the test points, it is ensured that DMM is measuring volts. The black DMM probe is attached to the ground connector of the DCPS. From here, the red DMM probe is placed at test points before the 2.2KΩ resistor, between the 2,2KΩ resistor and parallel motor and diode, between the parallel motor and diode and the transistor, after the emitter, between the transistor and 1KΩ resistor, and between the 1kΩ resistor and the potentiometer.

- To measure the voltage through the components, the DMM is placed in parallel with each component other than the transistor, potentiometer, and diode.

- Only the current through the motor and 1KΩ resistor is measured and is measured by changing the DMM to measure amps and placing the DMM in series between the Motor and transistor and again between the transistor and 1KΩ resistor.

- All of the last three steps above are done once with the motor at each speed level.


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

a)The following table shows the calculated value of current using our measured resistance and voltage from the previous part in Ohm's Law.

**Table 2.A: Calculated Current for R1 of Part 1.1**
|Component|Actual Resistance|Voltage Across (Switch On)|Calculated Current|
|----------|----------|----------|----------|
|R1|267.7 &Omega;|3.12 V|11.65 mA|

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

a)The following table shows the calculated value of current using our measured resistance and voltage from the previous part in Ohm's Law.

**Table 3.A: Calculated Current for R1 and R2 of Part 1.2**
|Component|Actual Resistance|Voltage Across (Switch On)|Calculated Current|
|----------|----------|----------|----------|
|R1|267.7 &Omega;|3.094 V|11.5577 mA|
|R2|992 &Omega;|4.31 V|4.344 mA|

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
|Gain (IC/IB)|83.93|88.27|92.72|94.06|

a)The following table shows the calculated value of current using our measured resistance and voltage from the previous part in Ohm's Law.

**Table 4.A: Calculated Current for R1 and R2 of Part 1.3**
|Component|Actual Resistance|Voltage Across (Bright LED)|Calculated Current|
|----------|----------|----------|----------|
|R1|267.7 &Omega;|2.84 V|10.6 mA|
|R2|992 &Omega;|0.121 V|0.1219 mA|

5. The following graphs illustrate the relationship between IC, IB, Gain,VCE, and Voltage input at the T6 terminal, outlined in Table 4. 

**Graph 1: IC and IB vs Voltage Input at T6**

<img width="470" alt="image" src="https://github.com/user-attachments/assets/585239eb-a8ec-4c5e-a828-0eb72806ff21" />

*This graph illustrates the relationship between IC, IB, and Voltage Input at T6 from Part 1.3*

**Graph 2: Gain vs Voltage Input at T6**

<img width="477" alt="image" src="https://github.com/user-attachments/assets/439faf3b-a4cc-4458-8903-31ade48f236e" />

*This graph illustrates the relationship between Gain and Voltage Input at T6 from Part 1.3*

**Graph 3: VCE vs Voltage Input at T6**

<img width="469" alt="image" src="https://github.com/user-attachments/assets/47e55560-3fb8-4bac-9a56-0fe1d8619928" />

*This graph illustrates the relationship between VCE vs Voltage Input at T6 from Part 1.3*

6. The results obtained for Part 1.4 for this lab are shown in the table below.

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
|Gain (IC/IB)|139.04|128|131.86|112.11|

a)The following table shows the calculated value of current using our measured resistance and voltage from the previous part in Ohm's Law.

**Table 5.A: Calculated Current for R1 and R2 of Part 1.4**
|Component|Actual Resistance|Voltage Across (Fast Motor)|Calculated Current|
|----------|----------|----------|----------|
|R1|2.7 &Omega;|0.214 V|79.26 mA|
|R2|992 &Omega;|0.891 V|0.898 mA|

7. The following graphs illustrate the relationship between IC, IB, Gain,VCE, and Voltage input at the T6 terminal, outlined in Table 5. 

**Graph 4: IC and IB vs Voltage Input at T6**

<img width="470" alt="image" src="https://github.com/user-attachments/assets/7cd80b66-3ab6-4709-8f38-b775c77b2685" />

*This graph illustrates the relationship between IC, IB, and Voltage Input at T6 from Part 1.4*

**Graph 5: Gain vs Voltage Input at T6**

<img width="465" alt="image" src="https://github.com/user-attachments/assets/87cdd1ed-6cb6-414f-9e1b-d4bea7605d5a" />

*This graph illustrates the relationship between Gain and Voltage Input at T6 from Part 1.4*

**Graph 6: VCE vs Voltage Input at T6**

<img width="461" alt="image" src="https://github.com/user-attachments/assets/8e55d768-e812-4e01-a990-dab16ff1fad9" />

*This graph illustrates the relationship between VCE vs Voltage Input at T6 from Part 1.4*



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
In conclusion, this lab provided valuable insights into the functionality and behavior of diodes and transistors within electronic circuits. By constructing and analyzing multiple circuit orientations, we were able to observe how transistors can effectively act as switches and how their usage influences voltage, current, and gain. Through our experiments, we confirmed that when an LED was connected directly to a switch, the current through the LED was directly controlled by the switch state. However, when introducing a transistor, we observed that the LED’s brightness and the motor’s speed could be regulated by varying the base current, demonstrating the transistor’s role as an amplifier and switch. Additionally, we noted that as the brightness or speed increased, the collector-emitter voltage (VCE) decreased, and the transistor’s gain remained relatively constant or slightly increased. Overall, this lab enhanced our understanding of transistor operation and switching applications, which are fundamental to circuit design
  
