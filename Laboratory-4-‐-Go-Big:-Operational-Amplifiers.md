# Laboratory Report for Lab 4 of BAE305 Spring 2025
# Lab 4 - Go Big: Operational Amplifiers
* By: Mia Larned and Cooper Correa 
* February 24,2025


# Summary


# Materials
One Bread Board, One 1k&Omega; Resistor, One 4.7 k&Omega; Resistor, One 8.2k&Omega; Resistor, One 22k&Omega; Resistor, Two 68k&Omega; Resistor, One 220k&Omega; Resistor, One 330k&Omega; Resistor, One 1.5M&Omega; Resistor, One 1nF Capacitor, One 100nF Capacitor, One 1K&Omega; trimmer potentiometer, One LM741 Op Amp

# Assembly Procedures

1. a) Verify the three resistor values in the LED driving circuit using the DMM.

- The multimeter's leads is connected to both sides of each resistor.

- It is ensured that the multimeter was on the appropriate setting to measure resistance in Ohms.

1. b) Build an LED driving circuit is built by placing a resistor, wires, LED, and switch in place in a prototyping breadboard.

- The circuit is constructed as follows: a 5V powers supply is connected in series to the 270Ω resistor which is connected in series to the LED which is connected in series to the switch which is connected in series to ground.

![]()
<p align="center">
*This image shows *

1.1 Measure the voltage through the test points of the circuit and measure the voltage and current through components within the circuit while the switch is both on and off.

- To measure the voltage at the test points, it is ensured that DMM is measuring volts. The black DMM probe is attached to the ground connector of the DCPS. From here, the red DMM probe is placed at test points before the resistor, between the resistor and LED, between the LED and the switch, and after the switch.

![]()
<p align="center">
*This image shows *

- To measure the voltage through the components, the DMM is placed in parallel with each component.

- Only the current through the LED is measured and is measured by changing the DMM to measure amps and placing the DMM in series between the LED and the switch.

- All three steps above are done once with the switch on and again with the switch off. The switch's position can be determined as being on if the LED is on, and off is the LED if off.

1.2 Build a circuit connecting an LED and a switch through a resistor. Measure the voltage through the test points of the circuit and measure the voltage and current through components within the circuit while the switch is both on and off.

- The circuit is constructed by placing a 5V power supply in series to the 270Ω resistor which is in series with the LED which is in series with the collector end of the transistor. The 5V power supply is also connected in series to the switch which is in series with the 1KΩ resistor which is in series with the base of the transistor. The emitter of the transistor is connected to ground.

![]()
<p align="center">
*This image shows *

- To measure the voltage at the test points, it is ensured that DMM is measuring volts. The black DMM probe is attached to the ground connector of the DCPS. From here, the red DMM probe is placed at test points before the 270Ω resistor, between the 270Ω resistor and LED, between the LED and the transistor, after the emitter, between the transistor and 1KΩ resistor, between the 1kΩ resistor and switch, and before the switch.

- To measure the voltage through the components, the DMM is placed in parallel with each component other than the transistor.

- Only the current through the LED and 1KΩ resistor is measured and is measured by changing the DMM to measure amps and placing the DMM in series between the LED and transistor and again between the transistor and 1KΩ resistor.

- All of the last three steps above are done once with the switch on and again with the switch off. The switch's position can be determined as being on if the LED is on, and off if the LED is off.

1.3 Build a circuit connecting an LED and a potentiometer through a transistor to control the LED. Measure the voltage through the test points of the circuit and measure the voltage and current through components within the circuit while the LED is brightest, dimmest, and at two midpoints between the two.

- The circuit is constructed by placing a 5V power supply in series to the 270Ω resistor which is in series with the LED which is in series with the collector end of the transistor. The 5V power supply is also connected in series to a potentiometer which is connected to ground but is also connected in series with the 1KΩ resistor which is in series with the base of the transistor. The emitter of the transistor is connected to ground.

![]()
<p align="center">
*This image shows *

- To measure the voltage at the test points, it is ensured that DMM is measuring volts. The black DMM probe is attached to the ground connector of the DCPS. From here, the red DMM probe is placed at test points before the 270Ω resistor, between the 270Ω resistor and LED, between the LED and the transistor, after the emitter, between the transistor and 1KΩ resistor, and between the 1kΩ resistor and the potentiometer.

- To measure the voltage through the components, the DMM is placed in parallel with each component other than the transistor and potentiometer.

- Only the current through the LED and 1KΩ resistor is measured and is measured by changing the DMM to measure amps and placing the DMM in series between the LED and transistor and again between the transistor and 1KΩ resistor.

- All of the last three steps above are done once with the LED at each brightness level.

1.4 Build a circuit connecting a diode and motor in parallel and a potentiometer through a transistor to control the motor. Measure the voltage through the test points of the circuit and measure the voltage and current through components within the circuit while the Motor is fastest, slowest, and at two midpoints between the two.

- The circuit is constructed by placing a 5V power supply in series to the 2.2KΩ resistor which is in series with the motor and diode that are parallel to one another which is in series with the collector end of the transistor. The 5V power supply is also connected in series to a potentiometer which is connected to ground but is also connected in series with the 1KΩ resistor which is in series with the base of the transistor. The emitter of the transistor is connected to ground.

![]()
<p align="center">
*This image shows *

- To measure the voltage at the test points, it is ensured that DMM is measuring volts. The black DMM probe is attached to the ground connector of the DCPS. From here, the red DMM probe is placed at test points before the 2.2KΩ resistor, between the 2,2KΩ resistor and parallel motor and diode, between the parallel motor and diode and the transistor, after the emitter, between the transistor and 1KΩ resistor, and between the 1kΩ resistor and the potentiometer.

- To measure the voltage through the components, the DMM is placed in parallel with each component other than the transistor, potentiometer, and diode.

- Only the current through the motor and 1KΩ resistor is measured and is measured by changing the DMM to measure amps and placing the DMM in series between the Motor and transistor and again between the transistor and 1KΩ resistor.

- All of the last three steps above are done once with the motor at each speed level.


# Test Equipment
1. Fluke 87 V DMM
2. Two DC Power Supplies
3. Function Generator
4. Oscilloscope 

# Test Results
1. The table below shows the verification of resistor values using the DMM for Part 1.

**Table 1: Real Values of the Resistors for the Entire Lab**
|Resistor (Nominal Value)|Actual Value (k&Omega;)|
|----------|----------|
|8.2 k&Omega;|8.07|
|330 k&Omega;|333.3|
|68 k&Omega;|66.4|
|68 k&Omega;|67.4|
|1500 k&Omega;|1486|
|1 k&Omega;|0.992|
|22 k&Omega;|21.63|
|220 k&Omega;|218.5|
|4.7 k&Omega;|4.68|
   
2. The results obtained for Part 1.a of this lab are shown in the table below.

**Table 2: Output Voltage Measurements for the Unity Gain Inverting Op Amp Circuit**
|Voltage Input (V)|Voltage Output (V)|
|----------|----------|
|-15|14.24|
|-14|14.22|
|-12|12.20|
|-5|5.08|
|0|0|
|5|-5.05|
|12|-12.17|
|14|-13.62|
|15|-13.62|

3. The results obtained for Part 1.b of this lab are shown in the graph below.

**Graph 1: Input Voltage Versus Output Voltage**

<img width="362" alt="image" src="https://github.com/user-attachments/assets/adc50214-b120-4596-9473-d1a0cc98a05c" />

*This graph illustrates the input and output voltage relationship in comparison to the expected gain.*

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
|T2|1.894 V|5 V|
|T3|0.016 V|3.69 V|
|T5|0.696 V|0 V|
|T6|4.99 V|0 V|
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
| |Current Through (Slow Motor)|Current Through (Midpoint 1)|Current Through (Midpoint 2)|Current Through (Fast Motor)|
|M1 (IC)|72.3 mA|64 mA|77.8 mA|100.9 mA|
|R2 (IB)|0.52 mA|0.5 mA|0.59 mA|0.9 mA|
|Gain (IC/IB)|139.04|128|131.86|112.11|

a)The following table shows the calculated value of current using our measured resistance and voltage from the previous part in Ohm's Law.

**Table 5.A: Calculated Current for R1 and R2 of Part 1.4**
|Component|Actual Resistance|Voltage Across (Fast Motor)|Calculated Current|
|----------|----------|----------|----------|
|R1|2.7 &Omega;|0.214 V|79.26 mA|
|R2|992 &Omega;|0.891 V|0.898 mA|




# Discussion
a. Compare the performance of each amplifier circuit to its expected theoretical performance with
regard to gain.
b. Comment on the limits of op-amp circuits with respect to maximum output voltage.
c. Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the
negative voltage performance?

Did the integrating and differentiating circuits perform the mathematical operations expected?
Explain.


# Conclusion