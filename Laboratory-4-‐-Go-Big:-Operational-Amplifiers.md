# Laboratory Report for Lab 4 of BAE305 Spring 2025
# Lab 4 - Go Big: Operational Amplifiers
* By: Mia Larned and Cooper Correa 
* February 24,2025


# Summary

The purpose of this lab was to learn about how operational amplifiers operate and their functionality in simple circuits. We constructed a variety of circuits involving unity, moderate, and high-gain inverting op amps, in order to calculate and compare theoretical gain versus experimental gain. We also constructed a voltage follower circuit, integrating op amp circuit, and differentiating op amp circuit. These circuits allowed us to monitor the mathematical qualities that op amps can employ. Through developing each circuit, we observed that our experimental results relatively aligned with our expected calculations with minimal error. We also demonstrated the graphical images of which the integrating and differentiating op amp displayed in order to visually analyze how they altered the input voltages. 

# Materials
One Bread Board, One 1k&Omega; Resistor, One 4.7 k&Omega; Resistor, One 8.2k&Omega; Resistor, One 22k&Omega; Resistor, Two 68k&Omega; Resistor, One 220k&Omega; Resistor, One 330k&Omega; Resistor, One 1.5M&Omega; Resistor, One 1nF Capacitor, One 100nF Capacitor, One 1K&Omega; trimmer potentiometer, One LM741 Op Amp

# Assembly Procedures

1. a) Verify the resistor values in the LED driving circuit using the DMM.
The multimeter's leads is connected to both sides of each resistor.

- It is ensured that the multimeter was on the appropriate setting to measure resistance in Ohms.

2. A unity gain inverting op amp circuit is built by placing DC power supplies (one for positive and one for negative voltage), resistors, wires, an op amp, and potentiometer in place in a prototyping breadboard.

- The circuit is constructed as follows: the positive DCPS is attached to the positive end of the potentiometer, the negative DCPS to the negative. The wiper of the potentiometer is attached to the inverting input of the op amp through use of a 68KΩ resistor. Another 68KΩ resistor connected the inverting input pin to the output pin of the op amp. The noninverting input is connected to ground. The V+ and V- pins are connected to their respective DCPS.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2063.jpg)
<p align="center">

*This image shows the circuit described above*

2. a) The DMM is used to collect V0 vs. Vi data by connecting the positive probe of the DMM between the wiper and 68KΩ resistor and the negative probe to the output pin of the op amp. The potentiometer is adjusted to change the input voltages and the output voltage is recorded.

3. A moderate gain inverting op amp circuit is built by placing DC power supplies (one for positive and one for negative voltage), resistors, wires, and an op amp in place in a prototyping breadboard.

- The circuit is constructed the same way as the last circuit was constructed with the only differences being that the potentiometer has been removed from the circuit, the 68KΩ that enters the inverting input is now 8.2KΩ, and the 68KΩ resistor that connected the inverting input to the output is now 330KΩ.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2064.jpg)
<p align="center">

*This image shows the circuit described above*

3. a) The circuit is measured using an oscilloscope. The oscilloscope probes are connected to the input (beginning of 8.2KΩ resistor) and the output (end of 330KΩ resistor connected to the op amp output), and the probe grounds connected to ground.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2065.jpg)
<p align="center">

*This image shows the oscilloscope readings from the circuit*

4. A moderate gain inverting op amp circuit is built by placing DC power supplies (one for positive and one for negative voltage), resistors, wires, and an op amp in place in a prototyping breadboard.

- The circuit is constructed the same way as the last circuit was constructed with the only differences being that the 8.2KΩ that enters the inverting input is now 1KΩ, and the 68KΩ resistor that connected the inverting input to the output is now 1.5MΩ.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2066.jpg)
<p align="center">

*This image shows the circuit described above*

4. a) a) The circuit is measured using an oscilloscope. The oscilloscope probes are connected to the input (beginning of 1KΩ resistor) and the output (end of 1.5MΩ resistor connected to the op amp output), and the probe grounds connected to ground.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2067.jpg)
<p align="center">

5. A voltage follower circuit is built by placing DC power supplies (one for positive and one for negative voltage), resistors, wires, and an op amp in place in a prototyping breadboard.

- The circuit is constructed the same way as the last circuit was constructed with the only differences being that the 1KΩ that enters the inverting input is now 68KΩ, and the 1.5MKΩ resistor that connected the inverting input to the output is now a wire.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2068.jpg)
<p align="center">

*This image shows the circuit described above*

6. An integrating op amp circuit is built by placing DC power supplies (one for positive and one for negative voltage), resistors, wires, a capacitor, and an op amp in place in a prototyping breadboard.

- The circuit is constructed the same way as the last circuit was constructed with the only differences being that the 68KΩ that enters the inverting input is now 22KΩ, and the wire that connected the inverting input to the output is now a 220KΩ. A 1nF capacitor is connected in parallel to the 220KΩ resistor.

7. A differentiating op amp circuit is built by placing DC power supplies (one for positive and one for negative voltage), resistors, wires, a capacitor, and an op amp in place in a prototyping breadboard.

- The circuit is constructed the same way as the last circuit was constructed with the only differences being that the 22KΩ that enters the inverting input is now a 100nF capacitor, and the 220KΩ wire that connected the inverting input to the output is now 4.7KΩ.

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

**Graph 1: Input Voltage Versus Output Voltage**

<img width="362" alt="image" src="https://github.com/user-attachments/assets/adc50214-b120-4596-9473-d1a0cc98a05c" />

*This graph illustrates the input and output voltage relationship in comparison to the expected gain.*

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

6. The results obtained for Part 5 for this lab are listed below.

Based on the input and output voltages collected, the gain is equivalent to 1. The oscilloscope graph illustrated channel 1 and 2 aligning completely. 

However, by our approximation, once the frequency increased to 20 kHz was when the amplitudes no longer aligned. This indicated the limit of the 741 op amp.

7. The results obtained for Part 6 of this lab are shown in the pictures below.

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2069.jpg)
<p align="center">

*This image shows the sinusoidal input and output waveforms for the integrating op amp circuit.*

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2070.jpg)
<p align="center">

*This image shows the triangular input and output waveforms for the integrating op amp circuit.*

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2071.jpg)
<p align="center">

*This image shows the square input and output waveforms for the integrating op amp circuit.*

As the frequency increases, the output voltage decreases while input voltage stays the same. As frequency decreases, the output voltage increases while the input voltage stays the same. 

As voltage changes the graph's behavior changes significantly, as seen in the pictures below. 

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2072.jpg)
<p align="center">

*This image shows how the graph changes when the voltage input is 5 Volts in the integrating op amp circuit.*

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2073.jpg)
<p align="center">

*This image shows how the graph changes when the voltage input is 10 Volts in the integrating op amp circuit.*

![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2074.jpg)
<p align="center">

*This image shows how the graph changes when the voltage input is 15 Volts in the integrating op amp circuit.*


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2075.jpg)
<p align="center">

*This image shows how the graph changes when the voltage input is 20 Volts in the integrating op amp circuit.*


8. The results obtained for Part 7 of this lab are shown in the pictures below.


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2078.jpg)
<p align="center">

*This image shows the sinusoidal input and output waveforms for the differentiating op amp circuit.*


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2077.jpg)
<p align="center">

*This image shows the triangular input and output waveforms for the differentiating op amp circuit.*


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2076.jpg)
<p align="center">

*This image shows the square input and output waveforms for the differentiating op amp circuit.*

As frequency increases, output voltage increases and input voltage decreases. As frequency decreases, the output voltage decreases and the input voltage nearly stays the same with little variation increasing. 

As voltage increases, there are relatively no changes. However as voltage decreases the graph behaves differently. This is seen in the picture below. 


![](https://github.com/mialarned/BAE305-SP25-Lab/blob/main/IMG_2079.jpg)
<p align="center">

*This image shows how the graph changes as voltage decreases in the differentiating op amp circuit.*

# Discussion

Part 3 involves the construction of the moderate gain inverting op amp circuit. This op amp ideally should have a gain of R2 divided by R1. According to the 330 k&Omega; resistor and 8.2k&Omega; resistor in the circuit the gain value should be 40.24. Our measurement utilizing the oscilloscope was 36.36. This value is not exactly that of which we calculated, however it is relatively close to it. Part 4 involves the high-gain inverting op amp circuit. This op amp should ideally have a gain of R2 divided by R1. Based on the resistors utilized in the circuit, the gain should be equivalent to 1500k&Omega; divided by 1k&Omega; or 1500. Using the oscilloscope, we measured the gain to be 1366.67. Although the value is not exactly the same as what we calculated, it is relatively close to it. 

The output voltage of op-amps cannot exceed the supply voltage pins. Also op-amps have internal transistor values that prevent the output from reaching the exact supply voltage. Lastly, if the load draws too much current, the voltage may drop.

Table 2 is indicative of the symmetry associated with the LM741 op amp. Although the results do not imply perfect symmetry, they do illustrate how the positive voltage performance is relatively equal to the negative voltage performance. They are not the same exact values, but they depict the expected behavior with minimal error. 

The integrating and differentiating circuits performed as their mathematical operations were expected. As seen in the photos of step 7, the integrating op amp circuit yielded graphs that were the integrals of the particular form. For example, the integral of a sinusoidal wave is negative cosine, the integral of a triangular wave is a sinusoidal wave, and the integral of a square wave is a triangular wave. This is depicted in the images of the comparison between channel 1 and 2. The images under step 8 illustrate how the differentiating op amp circuit yielded graphs that were the derivative of the particular form. For example, the derivative of a sinusoidal wave is a cosine wave and the derivative of a triangle wave is a square wave. However, the derivative of a square wave is an impulse, but this circuit cannot do that because it’s real and the final picture shows what it illustrates instead.


# Conclusion

In conclusion, this lab successfully demonstrated the functionality and application of operational amplifiers in various circuits. By constructing circuits with unity, moderate, and high gain, as well as integrating and differentiating circuits, we were able to compare theoretical predictions with experimental results. Overall, the experimental gains closely aligned with the expected values, with only minimal discrepancies that can be attributed to real-world imperfections in the components. The op amp circuits performed as anticipated in their mathematical roles, with the integrating circuit producing expected waveforms and the differentiating circuit following the expected derivatives. These observations confirm the theoretical principles of op-amp behavior while highlighting the practical limitations of the LM741 op amp. Through this lab, we gained valuable insights into the behavior of op amps and their practical applications in electronics.