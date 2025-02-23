# Laboratory Report for Lab 4 of BAE305 Spring 2025
# Lab 4 - Go Big: Operational Amplifiers
* By: Mia Larned and Cooper Correa 
* February 24,2025


# Summary


# Materials
One Bread Board, One 1k&Omega; Resistor, One 4.7 k&Omega; Resistor, One 8.2k&Omega; Resistor, One 22k&Omega; Resistor, Two 68k&Omega; Resistor, One 220k&Omega; Resistor, One 330k&Omega; Resistor, One 1.5M&Omega; Resistor, One 1nF Capacitor, One 100nF Capacitor, One 1K&Omega; trimmer potentiometer, One LM741 Op Amp

# Assembly Procedures


![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2063%202.HEIC)
<p align="center">

*This image shows *


![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2064.HEIC)
<p align="center">

*This image shows *


![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2065.HEIC)
<p align="center">

*This image shows *


![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2066.HEIC)
<p align="center">

*This image shows *


![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2067.HEIC)
<p align="center">

*This image shows *

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2067.HEIC)
<p align="center">

*This image shows *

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

4. The results obtained for Part 1.2 of this lab are shown in the table below.

**Table 3: Oscilloscope Measurements for the Moderate Gain Inverting Op Amp Circuit**
|Measured Ch1 Max (V)|Measured Ch2 Max (V)|Gain|
|----------|----------|----------|
|0.044|1.6|36.36|

5. The results obtained for Part 1.3 of this lab are shown in the table below.

**Table 4: Oscilloscope Measurements for the High-Gain Inverting Op Amp Circuit**
|Measured Ch1 Max (V)|Measured Ch2 Max (V)|Gain|
|----------|----------|----------|
|0.0048|6.56|1366.67|

6. The results obtained for Part 2.1 for this lab are listed below.

Based on the input and output voltages collected, the gain is equivalent to 1. The oscilloscope graph illustrated channel 1 and 2 aligning completely. 

However, by our approximation, once the frequency increased to 20 kHz was when the amplitudes no longer aligned. This indicated the limit of the 741 op amp.

7. The results obtained for Part 2.2 of this lab are shown in the pictures below.

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2069.HEIC)
<p align="center">

*This image shows the sinusoidal input and output waveforms for the integrating op amp circuit.*

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2070.HEIC)
<p align="center">

*This image shows the triangular input and output waveforms for the integrating op amp circuit.*

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2071.HEIC)
<p align="center">

*This image shows the square input and output waveforms for the integrating op amp circuit.*

As the frequency increases, the output voltage decreases while input voltage stays the same. As frequency decreases, the output voltage increases while the input voltage stays the same. 

As voltage changes the graph's behavior changes significantly, as seen in the pictures below. 

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2072%202.HEIC)
<p align="center">

*This image shows how the graph changes when the voltage input is 5 Volts in the integrating op amp circuit.*

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2073.HEIC)
<p align="center">

*This image shows how the graph changes when the voltage input is 10 Volts in the integrating op amp circuit.*

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2074.HEIC)
<p align="center">

*This image shows how the graph changes when the voltage input is 15 Volts in the integrating op amp circuit.*

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2075.HEIC)
<p align="center">

*This image shows how the graph changes when the voltage input is 20 Volts in the integrating op amp circuit.*


8. The results obtained for Part 2.3 of this lab are shown in the pictures below.

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2078.HEIC)
<p align="center">

*This image shows the sinusoidal input and output waveforms for the differentiating op amp circuit.*

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2077.HEIC)
<p align="center">

*This image shows the triangular input and output waveforms for the differentiating op amp circuit.*

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2076.HEIC)
<p align="center">

*This image shows the square input and output waveforms for the differentiating op amp circuit.*

As frequency increases, output voltage increases and input voltage decreases. As frequency decreases, the output voltage decreases and the input voltage nearly stays the same with little variation increasing. 

As voltage increases, there are relatively no changes. However as voltage decreases the graph behaves differently. This is seen in the picture below. 

![](https://raw.githubusercontent.com/mialarned/BAE305-SP25-Lab/refs/heads/main/IMG_2072.HEIC)
<p align="center">

*This image shows how the graph changes as voltage decreases in the differentiating op amp circuit.*

# Discussion
a. Compare the performance of each amplifier circuit to its expected theoretical performance with
regard to gain.
b. Comment on the limits of op-amp circuits with respect to maximum output voltage.
c. Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the
negative voltage performance?

Did the integrating and differentiating circuits perform the mathematical operations expected?
Explain.


# Conclusion