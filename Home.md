Welcome to the BAE305-SP24-Lab4 wiki!
# Lab 4 - Go Big: Operational Amplifiers

# By: Noah Lane
# Summary

The main goal of lab 4 is to further expand on what we learned about operational amplifiers(op amps) in lecture and build simple circuits with them in order to determine the components limitations. This lab required the construction and testing of multiple circuit configurations including unity gain inverting, moderate gain inverting, high gain inverting, voltage follower, integrating,  and differentiating op amp circuits. The gain was then approximated for each circuit using resistor values and measured voltages from the oscilloscope to answer the discussion questions. When analyzing the readings displayed on the oscilloscope, the output voltages from the positive and negative power supplies had similar frequencies and amplitudes but were offset from each other displaying the need for offset null pins to correct the signal output from the op amp. 

# Materials

1 x 1 kΩ, 1 x 4.7 kΩ, 1 x 8.2 kΩ, 2 x 68 kΩ, 1 x 150 kΩ, 1 x 270 kΩ, 1 x 330 kΩ,and 1 x 1.5 MΩ resistors

1 x 1nF and 1 x 100 nF capacitors

1 x LM741 Op Amp

1 x 1 kΩ trimmer potentiometer

1 x solderless breadboard

Misc. Wires

# Assembly Procedures

**Part 1-Limits of Op Amps**

**Unity gain inverting op amp**
1. Begin with setting up the DC power supplies with one to have positive output voltage ( red lead to power and black lead to ground) and one to have negative output voltage (black lead to power and red lead to ground).
2. Assemble the voltage divider in series with the 68 kΩ resistor and the inverting input(pin 2) of the op amp.
3. Place another 68 kΩ resistor in parallel with the op amp leading from the inverting input(pin 2) to output(pin 6).
4. Connect the positive output voltage and negative output voltage leads to the op amp (positive output to pin 7 and negative output to pin 4).
5. Ground the non-inverting input(pin 3).

**Image of unity gain op amp**
![IMG_7683](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/aa3af08f-a0e8-413d-b179-6ec9b8a25e56)


**moderate gain inverting op amp**
1. Beginning with the unity gain op amp circuit disconnect the voltage divider 
2. Replace the 68 kΩ resistor in series with a 330 kΩ resistor and connect the function generator in series before the resistor
3. Replace the 68 kΩ in parallel with the op amp with a 330 kΩ resistor
4. Connect the channel one lead of the oscilloscope in parallel with the first resistor
5. Connect the channel two lead of the oscilloscope in parallel with the op amp output

**Image of moderate gain inverting op amp**
![IMG_7686](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/04a92c10-e38e-49d3-a1fb-2d98bd52f99a)

**high gain inverting op amp**
1. Begin with the moderate gain op amp circuit
2. Replace the first resistor in series with a 1 kΩ resistor
3. Replace the second resistor in parallel with the op amp with a 1.5 MΩ resistor

**Image of high gain inverting op amp**
![IMG_7687](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/94d4447e-b36c-4392-b7df-f5ed3d583f2f)

**Part 2-Op Amps and Frequency Response**

**voltage follower**
1. Begin with the high gain inverting op amp circuit
2. Replace the first 1 kΩ resistor in series with a 68 kΩ resistor
3. Remove the 1.5 MΩ resistor in parallel and replace with a wire

**Image of voltage follower circuit**
![IMG_7690](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/f1529992-f799-414b-9646-78a884b076c9)

**integrating op amp**
1. Begin with the voltage follower circuit
2. Replace the first 68 kΩ resistor in series with a 22 kΩ resistor
3. Remove the wire in parallel with the op amp and replace with a 1 nF capacitor and a 220 kΩ resistor in parallel

**Image of integrating op amp**
![IMG_7695](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/f3afb30d-c3d4-47e1-b7b3-3b63decbd496)

**differentiating op amp**
1. Begin with the integrating op amp circuit
2. Replace the first 22 kΩ resistor in series with a 100 nF capacitor
3. Remove the capacitor and resistor parallel loop and replace with a 4.7 kΩ resistor

**Image of differentiating op amp circuit**
![IMG_7699](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/821a422b-2c5e-4e98-b218-2e2a934fc4c1)

# Test Equipment

2 x Global Specialties 1403 DC Power Supplies

1 x Global Specialties 2001A Function Generator

1 x Tektronix TDS 2012 Oscilloscope

2 x Fluke 87 Digital Multimeter 

# Test Procedures

**Part 1-Limits of Op Amps**

Unity gain inverting op amp
1. Measure and record actual values for both 68 kΩ resistors.
2. Connect one Digital multimeter(DMM) in parallel with the 68 kΩ resistor connected to the voltage divider and the non-inverting input of the op amp
(pin 3).
3. Connect the other DMM in parallel with the other 68 kΩ resistor connected to the op amp output(pin 6) and ground.
4. The configuration will allow you to record output and input voltages across the op amp.
5. Adjust the voltage divider to record 9 different input and output voltages.

**moderate gain inverting op amp**

**high gain inverting op amp**

**Part 2-Op Amps and Frequency Response**

**voltage follower**

**integrating op amp**

**differentiating op amp**

# Test Results

**Part 1-Limits of Op Amps**

Unity gain inverting op amp

**moderate gain inverting op amp**

**high gain inverting op amp**

**Part 2-Op Amps and Frequency Response**

**voltage follower**

**integrating op amp**

**differentiating op amp**

# Discussion
Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

# Conclusion