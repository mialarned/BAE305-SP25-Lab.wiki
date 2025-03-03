# Laboratory Report for Lab 5 of BAE305 Spring 2025
# Lab 5 - The Brain: Microcontrollers
* By: Mia Larned and Cooper Correa 
* March 5,2025


# Summary

The purpose of this lab was to 

# Materials
One 330&Omega; Resistor, One 10k&Omega; Resistor, One Computer Running Arduino IDE, One 10K&Omega; trimmer potentiometer, One Redboard, One Photoresistor, One LED

# Assembly Procedures

1. a) Verify the resistor values in the LED driving circuit using the DMM.
The multimeter's leads is connected to both sides of each resistor.

- It is ensured that the multimeter was on the appropriate setting to measure resistance in Ohms.

2. A unity gain inverting op amp circuit is built by placing DC power supplies (one for positive and one for negative voltage), resistors, wires, an op amp, and potentiometer in place in a prototyping breadboard.

- The circuit is constructed as follows: the positive DCPS is attached to the positive end of the potentiometer, the negative DCPS to the negative. The wiper of the potentiometer is attached to the inverting input of the op amp through use of a 68KΩ resistor. Another 68KΩ resistor connected the inverting input pin to the output pin of the op amp. The noninverting input is connected to ground. The V+ and V- pins are connected to their respective DCPS.

![]()
<p align="center">

*This image shows the circuit described above*

2. a) The DMM is used to collect V0 vs. Vi data by connecting the positive probe of the DMM between the wiper and 68KΩ resistor and the negative probe to the output pin of the op amp. The potentiometer is adjusted to change the input voltages and the output voltage is recorded.

3. A moderate gain inverting op amp circuit is built by placing DC power supplies (one for positive and one for negative voltage), resistors, wires, and an op amp in place in a prototyping breadboard.

- The circuit is constructed the same way as the last circuit was constructed with the only differences being that the potentiometer has been removed from the circuit, the 68KΩ that enters the inverting input is now 8.2KΩ, and the 68KΩ resistor that connected the inverting input to the output is now 330KΩ.

![]()
<p align="center">

*This image shows the circuit described above*

3. a) The circuit is measured using an oscilloscope. The oscilloscope probes are connected to the input (beginning of 8.2KΩ resistor) and the output (end of 330KΩ resistor connected to the op amp output), and the probe grounds connected to ground.

![]()
<p align="center">

*This image shows the oscilloscope readings from the circuit*

4. A moderate gain inverting op amp circuit is built by placing DC power supplies (one for positive and one for negative voltage), resistors, wires, and an op amp in place in a prototyping breadboard.

- The circuit is constructed the same way as the last circuit was constructed with the only differences being that the 8.2KΩ that enters the inverting input is now 1KΩ, and the 68KΩ resistor that connected the inverting input to the output is now 1.5MΩ.

![]()
<p align="center">

*This image shows the circuit described above*

4. a) The circuit is measured using an oscilloscope. The oscilloscope probes are connected to the input (beginning of 1KΩ resistor) and the output (end of 1.5MΩ resistor connected to the op amp output), and the probe grounds connected to ground.

![]()
<p align="center">

5. A voltage follower circuit is built by placing DC power supplies (one for positive and one for negative voltage), resistors, wires, and an op amp in place in a prototyping breadboard.

- The circuit is constructed the same way as the last circuit was constructed with the only differences being that the 1KΩ that enters the inverting input is now 68KΩ, and the 1.5MKΩ resistor that connected the inverting input to the output is now a wire.

![]()
<p align="center">

*This image shows the circuit described above*

6. An integrating op amp circuit is built by placing DC power supplies (one for positive and one for negative voltage), resistors, wires, a capacitor, and an op amp in place in a prototyping breadboard.

- The circuit is constructed the same way as the last circuit was constructed with the only differences being that the 68KΩ that enters the inverting input is now 22KΩ, and the wire that connected the inverting input to the output is now a 220KΩ. A 1nF capacitor is connected in parallel to the 220KΩ resistor.

7. A differentiating op amp circuit is built by placing DC power supplies (one for positive and one for negative voltage), resistors, wires, a capacitor, and an op amp in place in a prototyping breadboard.

- The circuit is constructed the same way as the last circuit was constructed with the only differences being that the 22KΩ that enters the inverting input is now a 100nF capacitor, and the 220KΩ wire that connected the inverting input to the output is now 4.7KΩ.

# Test Equipment
1. Oscilloscope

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
   
2. The results obtained for Part 2. a) of this lab are shown in the table below.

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

3. The results obtained for Part 2. b) of this lab are shown in the graph below.

4. The results obtained for Part 3 of this lab are shown in the table below.

**Table 3: Oscilloscope Measurements for the Moderate Gain Inverting Op Amp Circuit**
|Measured Ch1 Max (V)|Measured Ch2 Max (V)|Gain|
|----------|----------|----------|
|0.044|1.6|36.36|

5. The results obtained for Part 4 of this lab are shown in the table below.

**Table 4: Oscilloscope Measurements for the High-Gain Inverting Op Amp Circuit**
|Measured Ch1 Max (V)|Measured Ch2 Max (V)|Gain|
|----------|----------|----------|
|0.0048|6.56|1366.67|






![]()
<p align="center">

*This image shows *

# Discussion

Part 1:
Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions)
until the LED just stops blinking—that is until the light is still blinking but appears to stay constantly
illuminated.
a. What is the value of your delay now?
b. What field may this “persistence of vision” play a greater role in?
c. Discuss this further in your lab report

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

