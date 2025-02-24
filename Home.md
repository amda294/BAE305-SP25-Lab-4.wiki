# Laboratory Report for Lab 1 of BAE305 Spring 2024
# Lab 4 - Go Big: Operational Amplifiers
* By: Abbie Davidson and Natalie Willett

# Summary
The goal of this lab was to learn how to construct amplifier and signal conditioning circuits using operational amplifiers (Op Amps). To do this, we built inverting amplifying, low gain, moderate gain, high gain, voltage follower, and integrating and differentiating circuits. We explored ___________ by measuring characteristics such as _____________. We also looked at signals using the oscilloscope to ______. Finally, we created a repository in GitHub to store the lab report. This report is stored in this repository as a wiki. Overall, we learned that ______.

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



# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. 2 DC Power Supplies

# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.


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
   
2. The results obtained for step 1.2 of this lab are shown in the table below.

**Capacitor Values Table**
|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|1|1.05|Yes|
|0.0002|0.032|No|

3. The code we wrote had several bugs but with some help we made it work. The values displayed for the sensor measurement were XX.XX for a physical distance of XX.XX

# Discussion
Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean? Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

Discussion Questions:
a. Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.
The first circuit we built was an inverting op amp circuit. _______________________
The second circuit we built was a moderate gain op amp circuit _____.
The third circuit we built was a high gain op amp circuit ____.
The fourth circuit we built was a voltage follower op amp circuit ______.
The fifth circuit we built was integration op amp circuit _____.
The final circuit we built was a differentiating op amp circuit ____.

b. Comment on the limits of op-amp circuits with respect to maximum output voltage.
c. Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the
negative voltage performance?
d. Did the integrating and differentiating circuits perform the mathematical operations expected?
Explain.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we learned how to use Op Amps, its circuits, its limits, and applications. ________