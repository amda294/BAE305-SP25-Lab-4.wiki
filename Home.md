# Laboratory Report for Lab 4 of BAE305 Spring 2024
# Lab 4 - Go Big: Operational Amplifiers
* By: Abbie Davidson and Natalie Willett

# Summary
The goal of this lab was to learn how to construct amplifier and signal conditioning circuits using operational amplifiers (op-amps). To do this, we built inverting amplifying, low gain, moderate gain, high gain, voltage follower, and integrating and differentiating circuits. We explored the functions, limits, and gains of these circuits by measuring characteristics such as input and output voltage. We also looked at signals using the oscilloscope to determine the effect of frequency changes, as well as observe the behavior of integrating and differentiating op-amp circuits. Finally, we created a repository in GitHub to store the lab report. This report is stored in this repository as a wiki. Overall, we learned about the gains of different op-amp circuits, what the saturation region is, that LM741 op amps are not symmetric, and what integrating and differentiating op-amps do to input signals.

# Materials
* A Bread Board
* Resistors: 1 kΩ, 4.7 kΩ, 8.2 kΩ, 22 kΩ, two 68 kΩ, 220 kΩ, 330 kΩ, 1.5 MΩ
* Capacitors: 1nF and 100 nF
* An LM741 Op Amp
* A 10 kΩ trimmer potentiometer

# Assembly Procedures
1. We built the circuit shown in Figure 1 below. The circuit included two 68 kΩ resistors, a 10k potentiometer, and an op amp. This circuit was connected to two DC power supplies. The layout of our board is shown below in Figure 2. 

- Since we couldn't set our DC power supply to be a 'negative' voltage, for the negative power supply we connected the red lead to ground, and the black lead to power. To connect the positive power supply, the red lead was connected to power and black was connected to ground.

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%201%20diagram.png">
</p>
<p align="center">
  <em>Figure 1: Circuit 1 Diagram</em>
</p>

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%201.JPG">
</p>
<p align="center">
  <em>Figure 2: Circuit 1 layout</em>
</p>

2. We measured Vo and Vi at different points by adjusting the potentiometer.

3. We built the circuit shown in Figure 3 below. The circuit included two resistors (8.2 kΩ and 330 kΩ) and an op amp. This circuit was connected to two DC power supplies. The layout of our board is shown below in Figure 4.

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%202%20diagram.png">
</p>
<p align="center">
  <em>Figure 3: Circuit 2 Diagram</em>
</p>

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%202.png">
</p>
<p align="center">
  <em>Figure 4: Circuit 2 layout</em>
</p>

4. We connected the function generator and the oscilloscope to the circuit to measure the gain.
 
5. We built the circuit shown in Figure 5 below. The circuit included two resistors (1 kΩ and 1.5 MΩ) and an op amp. This circuit was connected to two DC power supplies. The layout of our board is shown below in Figure 6.

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%203%20diagram.png">
</p>
<p align="center">
  <em>Figure 5: Circuit 3 Diagram</em>
</p>

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%203.png">
</p>
<p align="center">
  <em>Figure 6: Circuit 3 layout</em>
</p>

6. We connected the function generator and the oscilloscope to the circuit to measure the gain.
 
7. We built the circuit shown in Figure 7 below. The circuit included 1 resistor (68 kΩ) and an op amp. This circuit was connected to two DC power supplies. The layout of our board is shown below in Figure 8.

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%204%20diagram.png">
</p>
<p align="center">
  <em>Figure 7: Circuit 4 Diagram</em>
</p>

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%204.png">
</p>
<p align="center">
  <em>Figure 8: Circuit 4 layout</em>
</p>

8. We connected the function generator and the oscilloscope to the circuit to estimate the gain. 

9. We built the circuit shown in Figure 9 below. The circuit included 2 resistors (22 kΩ and 220 kΩ), a 1nF capacitor, and an op amp. This circuit was connected to two DC power supplies. The layout of our board is shown below in Figure 10.

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%205%20diagram.png">
</p>
<p align="center">
  <em>Figure 9: Circuit 5 Diagram</em>
</p>

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%205.png">
</p>
<p align="center">
  <em>Figure 10: Circuit 5 layout</em>
</p>

10. We connected the function generator and oscilloscope to the circuit to observe the waveforms for several different waves. 

11. We built the circuit shown in Figure 11 below. The circuit included 1 resistor (4.7 kΩ), a 100nF capacitor, and an op amp. This circuit was connected to two DC power supplies. The layout of our board is shown below in Figure 12.

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%206%20diagram.png">
</p>
<p align="center">
  <em>Figure 11: Circuit 6 Diagram</em>
</p>

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%206.png">
</p>
<p align="center">
  <em>Figure 12: Circuit 6 layout</em>
</p>

12. We connected the function generator and oscilloscope to the circuit to observe the waveforms for several different waves. 

# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. 2 DC Power Supplies

# Test Procedures

1) To measure the different Vo and Vi values of circuit 1 in Part 1, Step 1, we placed the DMM leads into the COM port and the V&Omega;m-A port. The DMM was set to measure DC Voltage, and the leads were connected to ground and either Vi or Vo, depending on the one we were trying to measure at the time. To get different values, we used a mini screwdriver to turn the screw on the potentiometer. This was done for 9 different values of Vi. The results of this are shown in Table 1 and Figure 19 in the Test Results section. 

- To calculate the slope of the line for expected gain we used the formula Gain=-R<sub>f</sub>/R<sub>in</sub>, where R<sub>f</sub> is the 68 kΩ resistor, and R<sub>in</sub> is the other 68 kΩ resistor, leading to a slope of -1.

2) To measure the gain of circuit 2 in Part 1, step 2, we connected the function generator to Vi and set it to 100mV and 2kHz. For the oscilloscope we connected channel 1 to Vi and channel 2 to Vo. Using the display on the oscilloscope, measure the wave peaks of both channel 1 and channel 2, and divide the peak of channel 2 over channel 1. 

3) To calculate the gain of the circuit, we used the formula Gain=R<sub>f</sub>/R<sub>in</sub>. In this case R<sub>f</sub> is the 330 kΩ resistor, and R<sub>in</sub> is the 8.2 kΩ resistor. 

4) To measure the gain of circuit 3 in Part 1, step 3, we connected the function generator to Vi and set it to 10mV and 2kHz. For the oscilloscope we connected channel 1 to Vi and channel 2 to Vo. Using the display on the oscilloscope, measure the wave peaks of both channel 1 and channel 2, and divide the peak of channel 2 over channel 1. 

5) To calculate the gain of the circuit, we used the formula Gain=R<sub>f</sub>/R<sub>in</sub>. In this case R<sub>f</sub> is the 1.5 MΩ resistor, and R<sub>in</sub> is the 1 kΩ resistor. 

6) To estimate the gain of circuit 4 in Part 2, step 1, we connected the function generator to Vi and set it to 1V and 1kHz. For the oscilloscope we connected channel 1 to Vi and channel 2 to Vo. Using the display on the oscilloscope, measure the wave peaks of both channel 1 and channel 2, and divide the peak of channel 2 over channel 1. 
- the measured wave peaks were our collected values for Vo and Vi. 

7) To view the different waveforms in Part 2, step 2, we connected the function generator to Vi and set it to 1V and 1kHz. For the oscilloscope we connected channel 1 to Vi and channel 2 to Vo. To look at the waveforms on the oscilloscope, we switched between sine, square, and triangle waves on the function generator.

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/FG%20sine%20wave.JPG">
</p>
<p align="center">
  <em>Figure 13: Function Generator settings for sine wave</em>
</p>

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/FG%20square%20wave.JPG">
</p>
<p align="center">
  <em>Figure 14: Function Generator settings for square wave</em>
</p>

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/FG%20triangle%20wave.JPG">
</p>
<p align="center">
  <em>Figure 15: Function Generator settings for triangle wave</em>
</p>

8) To view the different waveforms in Part 2, step 3, we connected the function generator to Vi and set it to 1V and 4kHz. For the oscilloscope we connected channel 1 to Vi and channel 2 to Vo. To look at the waveforms on the oscilloscope, we switched between sine, square, and triangle waves on the function generator.

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/FG%20sine%20wave%206.png">
</p>
<p align="center">
  <em>Figure 16: Function Generator settings for sine wave</em>
</p>

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/FG%20square%20wave%206.png">
</p>
<p align="center">
  <em>Figure 17: Function Generator settings for square wave</em>
</p>

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/FG%20triangle%20wave%206.png">
</p>
<p align="center">
  <em>Figure 18: Function Generator settings for triangle wave</em>
</p>

# Test Results

The results obtained for Part 1, step 1 of this lab are shown in the table below.

**Table 1: Vo vs. Vi data**
|Vi (V)|Vo (V)|
|----------|----------|
|-14.99|14.15|
|-14.01|14.14|
|-12.07|12.19|
|-5.036|5.098|
|0.006|0.090|
|5.096|-5.125|
|12.01|-12.10|
|14.09|-12.92|
|14.90|-12.92|

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Vo%20Vi%20graph.png">
</p>
<p align="center">
  <em>Figure 19: Vo vs. Vi Graph with Expected gain line</em>
</p>

2. The results obtained for part 1, step 2 of this lab are shown below.

- For the measured gain, we found that the peak of channel 1 was at 160 mV, and the peak of channel 2 was 5.20 V. When we divided the two as discussed in test procedures, the gain was found to be 32.5. This is shown below.

<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Oscilloscope%20Circuit%202.JPG">
</p>
<p align="center">
  <em>Figure 20: Circuit 2 Oscilloscope Waves</em>
</p>

- For the calculated gain, after using the formula discussed in test procedures, the gain was found to be 330kΩ/8.2kΩ which is 40.24.

3. The results obtained for part 1, step 3 of this lab are shown below.
- For the measured gain, we found that the peak of channel 1 was at 10.7 mV, and the peak of channel 2 was 14.6 V. When we divided the two as discussed in test procedures, the gain was found to be 1364.49. 
- For the calculated gain, after using the formula discussed in test procedures, the gain was found to be 1.5MΩ/1kΩ which is 1500.

4. The results obtained for part 2, step 1 of this lab are shown below.

- We found Vo (the peak of channel 2) to be 920 mV, and Vi (the peak of channel 1) to be 920 mV. This means the gain should be 1 since these two would be divided by each other to find the gain.

- For the estimated gain, since this is a voltage follower op amp circuit, we estimated the gain to be 1. The output voltage should equal the input voltage. 

5. The results obtained for part 2, step 2 of this lab are shown below. 
<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%205%20sine%20wave.JPG">
</p>
<p align="center">
  <em>Figure 21: Circuit 5 Sine Wave</em>
</p>
<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%205%20square%20wave.JPG">
</p>
<p align="center">
  <em>Figure 22: Circuit 5 Square Wave</em>
</p>
<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%205%20triangle%20wave.JPG">
</p>
<p align="center">
  <em>Figure 23: Circuit 5 Triangle Wave</em>
</p>

6. The results obtained for part 2, step 3 of this lab are shown below. 
<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%206%20sine%20wave.png">
</p>
<p align="center">
  <em>Figure 24: Circuit 6 Sine Wave</em>
</p>
<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%206%20square%20wave.png">
</p>
<p align="center">
  <em>Figure 25: Circuit 6 Square Wave</em>
</p>
<p align="center">
<img width=50% src="https://github.com/amda294/BAE305-SP25-Lab-4/blob/main/Circuit%206%20triangle%20wave.png">
</p>
<p align="center">
  <em>Figure 26: Circuit 6 Triangle Wave</em>
</p>

# Discussion
**a. Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.**

Theoretical gain is calculated by dividing the resistance of the feedback resistor over the resistance of the input resistor. The actual gain was calculated by dividing the output voltage over the input voltage. The true gain was typically lower than the theoretical gain. This is likely due to non-ideal components and internal resistances within the circuit. The first circuit we built was an inverting op amp circuit. We took data with multiple input voltages. Extremely high and low voltages resulted in gains that were below one (with the exception of one gain which was 15). Moderate voltages resulted in a gain of 1.012. The second circuit we built was a moderate gain op amp circuit. Its theoretical gain was 40.24 and its true gain was 32.5. The third circuit we built was a high gain op amp circuit. Its theoretical gain was 1500 and its true gain was 1364.49. The fourth circuit we built was a voltage follower op amp circuit. Its theoretical and true gain was 1, meaning its output voltage was the same as its input voltage.



**b. Comment on the limits of op-amp circuits with respect to maximum output voltage.**

The maximum output voltage of an op-circuit is limited by the power supply, internal voltage drops, and its saturation region. The output voltage cannot be greater than the power supply voltage. Since we do not use ideal components in our lab, internal resistances and voltage drops also limit the maximum output voltage. A circuit reaches its saturation region when it is no longer responding linearly to input voltages. In an inverting amplifier, like our first circuit, if the input voltage gets too high, the output voltage will clip because it has reached saturation. Clipping refers to the distortion that you see on an input-output voltage graph when the output voltage becomes flattened.


**c. Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?**

No, the LM741 op amps are not symmetric because they are not ideal op amps. They have internal circuits that are not ideal. The internal resistance results in different performances in the positive and negative voltages. Our first circuit, the inverting op-amp circuit, we tested multiple input voltage and observed the output voltage it produced. We see from our data that when the input voltage was closer to -15 V, the output voltage was able to reach up to 14.15 V. When the input voltage was closer to 15 V, the output voltage was only able to reach up to -12.92 V. This skew proves that the performances are not equal.


**d. Did the integrating and differentiating circuits perform the mathematical operations expected? Explain.**

In a differentiating circuit, the output voltage is directly proportional to the derivative of the input voltage. In an integrating circuit, the output voltage is directly proportional to the integral of the input voltage. Thus, if the input voltage is a sine wave, a differentiating circuit's output voltage will be a cosine wave, while an integrating circuit's output voltage will be a negative cosine wave. We observed this example with the oscilloscope. We could see that our differentiating circuit's output voltage produced a wave with a close to 90-degree phase shift compared to the input voltage. Thus, it did perform the expected mathematical operation. However, after writing our report, we think that we made an error somewhere in our circuit because the derivative of our triangle waveform should have produced a square wave, and it produced a wave that was almost sinusoidal. We did not make this observation during the lab, or we would have corrected this. In our integrating circuit, we know that it performed the correct mathematical operation by looking at the square wave. The integral of the square wave (input) produced a triangle wave (output), which is exactly what you would expect.


# Conclusion
In summary, we accomplished our goal of learning how to use op-amps, how to build op-amp circuits, and the limits and applications of op-amps. We built four circuits (inverting, moderate gain, low gain, and voltage follower) to observe amplification affects from op-amps. We learned that amplifiers can be very useful when you need to magnify or alter voltages and signals. Additionally, we learned that there are limits to op-amp circuits such as the voltage source, internal resistances, and the op-amp's saturation region. The saturation region was a very important takeaway from this lab, since it hadn't been taught in depth up to this point. We learned that the saturation region is the op-amp's limit on the input voltage. When it is surpassed, the output voltages no longer follow a linear relationship to the input voltages. Finally, we observed how integrating and differentiating op-amps can alter electrical signals. By using an oscilloscope, we were able to see that a differentiating circuit produces an output voltage that is the derivative of the input voltage. An integrating circuit produces an output voltage that is the integral of the input voltage. We did make a mistake on our differentiating op-amp circuit; however, it was observed by looking at the pictures of the oscilloscope after the lab. Thus, it was not able to be fixed before writing this report.