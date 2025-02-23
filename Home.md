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
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.

1. What *YOU* did. How *YOU* did it.
2. We solder the resistors to a solder bread board.
- We set the temperature of the soldering iron to 700 &deg;C.
- We tinned the soldering iron.
- We made contact of the soldering iron, the component to be soldered, and some solder. Below is a picture.

![A test image](https://github.com/cjarro-uky/BAE305-SP24-Lab1/blob/main/20240110_100436.jpg)

Or perhaps a nicer smaller, centered image like this (using html):

<p align="center">
  <img src=https://github.com/cjarro-uky/BAE305-SP24-Lab1/blob/main/20240110_100436.jpg width=50%>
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
a. Compare the performance of each amplifier circuit to its expected theoretical performance with
regard to gain.
b. Comment on the limits of op-amp circuits with respect to maximum output voltage.
c. Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the
negative voltage performance?
d. Did the integrating and differentiating circuits perform the mathematical operations expected?
Explain.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we learned how to use Op Amps, its circuits, its limits, and applications. ________