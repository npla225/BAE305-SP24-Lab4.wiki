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

** Image of unity gain op amp
![IMG_7683](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/aa3af08f-a0e8-413d-b179-6ec9b8a25e56)


**Moderate gain inverting op amp**
1. Beginning with the unity gain op amp circuit disconnect the voltage divider 
2. Replace the 68 kΩ resistor in series with a 330 kΩ resistor and connect the function generator in series before the resistor
3. Replace the 68 kΩ in parallel with the op amp with a 330 kΩ resistor
4. Connect the channel one lead of the oscilloscope in parallel with the first resistor
5. Connect the channel two lead of the oscilloscope in parallel with the op amp output

** Image of moderate gain inverting op amp
![IMG_7686](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/04a92c10-e38e-49d3-a1fb-2d98bd52f99a)

**High gain inverting op amp**
1. Begin with the moderate gain op amp circuit
2. Replace the first resistor in series with a 1 kΩ resistor
3. Replace the second resistor in parallel with the op amp with a 1.5 MΩ resistor

** Image of high gain inverting op amp
![IMG_7687](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/94d4447e-b36c-4392-b7df-f5ed3d583f2f)

**Part 2-Op Amps and Frequency Response**

**Voltage follower**
1. Begin with the high gain inverting op amp circuit
2. Replace the first 1 kΩ resistor in series with a 68 kΩ resistor
3. Remove the 1.5 MΩ resistor in parallel and replace with a wire

** Image of voltage follower circuit
![IMG_7690](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/f1529992-f799-414b-9646-78a884b076c9)

**Integrating op amp**
1. Begin with the voltage follower circuit
2. Replace the first 68 kΩ resistor in series with a 22 kΩ resistor
3. Remove the wire in parallel with the op amp and replace with a 1 nF capacitor and a 220 kΩ resistor in parallel

** Image of integrating op amp
![IMG_7695](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/f3afb30d-c3d4-47e1-b7b3-3b63decbd496)

**Differentiating op amp**
1. Begin with the integrating op amp circuit
2. Replace the first 22 kΩ resistor in series with a 100 nF capacitor
3. Remove the capacitor and resistor parallel loop and replace with a 4.7 kΩ resistor

** Image of differentiating op amp circuit
![IMG_7699](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/821a422b-2c5e-4e98-b218-2e2a934fc4c1)

# Test Equipment

2 x Global Specialties 1403 DC Power Supplies

1 x Global Specialties 2001A Function Generator

1 x Tektronix TDS 2012 Oscilloscope

2 x Fluke 87 Digital Multimeter 

# Test Procedures

**Part 1-Limits of Op Amps**

**Unity gain inverting op amp**
1. Measure and record actual values for both 68 kΩ resistors.
2. Connect one Digital multimeter(DMM) in parallel with the 68 kΩ resistor connected to the voltage divider and the non-inverting input of the op amp
(pin 3).
3. Connect the other DMM in parallel with the other 68 kΩ resistor connected to the op amp output(pin 6) and ground.
4. The configuration will allow you to record output and input voltages across the op amp.
5. Adjust the voltage divider to record 9 different input and output voltages.

**Moderate gain inverting op amp**
1. Using the DMM record the actual values of the resistors
2. Turn on the function generator and document the results displayed on the oscilloscope
3. Calculate the gain using the labeled resistor values for the circuit (R2/R1)
4. Verify the accuracy of the resistor-calculated gain by dividing the output voltage by the input voltage and comparing the results
5. If the labeled resistor value for gain differs from the displayed voltage gain, use measured resistor values and compare again to the voltage calculated gain

**High gain inverting op amp**
1. Using the DMM record the actual values of the resistors
2. Turn on the function generator
3. Calculate the gain using the labeled resistor values for the circuit (R2/R1)
4. Verify the accuracy of the resistor-calculated gain by dividing the output voltage by the input voltage and comparing the results
5. If the labeled resistor value for gain differs from the displayed voltage gain, use measured resistor values and compare again to the voltage calculated gain

**Part 2-Op Amps and Frequency Response**

**Voltage follower**
1. Begin with the function generator at a low frequency
2. Begin increasing the frequency using the magnitudes of 10 knob on the function generator
3. After appropriate power value is determined use the main adjustment knob to determine the precise frequency that the signals fall out of unison
4. Record the result

**Integrating op amp**
1. Begin with setting the input voltage on the function generator to a 10 KHZ, 2V p-p sine wave
2. Document the wave type of the channel 2 voltage output signal
3. Repeat steps 1 and 2 for the triangle and square wave settings 

**Differentiating op amp**
1. Begin with setting the input voltage on the function generator to a 1 KHZ, 2V p-p sine wave
2. Document the wave type of the channel 2 voltage output signal and the peak voltage
3. Repeat steps 1 and 2 for the triangle and square wave setting

# Test Results

**Part 1-Limits of Op Amps**

**Unity gain inverting op amp**

** Graph comparing the measured Vin and Vout and the calculated Vout using actual resistor values
![image](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/a10f88ab-76b9-4c57-98fa-1dde7410cd4d)

**Moderate gain inverting op amp**

| Gain Method  | Gain Value |
| ------------ | -----------|
|Voltage | 41.13 |
|Resistor Label | 40.24 |
|Resistor Measured|  41.86 |

** Image of output signals at low voltage
![IMG_7684](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/426de16d-a138-40f5-b69c-827697041089)

** Image of output signals at high voltage
![IMG_7685](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/4f44df28-8fd3-4146-8498-7c4c1c4272a8)

**High gain inverting op amp**

| Gain Method  | Gain Value |
| ------------ | -----------|
|Voltage | 25 |
|Resistor Label | 22.05 |
|Resistor Measured| 22.03 |

** Image of high gain signals at high output voltage
![IMG_7688](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/097cba14-01a4-485f-8ba4-d4ee27c5c564)

** Image of high gain signals at low output voltage
![IMG_7689](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/d936cebe-1ee0-40b3-ba52-bdd78d2ae451)

**Part 2-Op Amps and Frequency Response**

**Voltage follower**

The frequency limit for the 741 op amp is 40 KHZ, after this point the signals fall out of uniformity with each other and can be distinguished as separate voltage input and output signals.

** Image of output signals from voltage follower at lower frequency
![IMG_7692](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/4fab7e67-4f92-4b99-a408-cabff2944b8b)

** Image of output signals from voltage follower at higher frequency
![IMG_7693](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/8dc1aae2-36f1-461f-8b96-c9090547ef0d)


**Integrating op amp**

** Image of output signals from integrating op amp
![IMG_7697](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/7d400ef5-5524-4817-9232-53a49e57e874)

**Differentiating op amp**

** Image of output signals from differentiating op amp
![IMG_7702](https://github.com/npla225/BAE305-SP24-Lab4/assets/156371043/82b1d419-a5c0-4394-bebc-e7ac7c3becad)

# Discussion
1. Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.

For the moderate gain circuit the the voltage calculated gain resulted in a value of 41.13, when this was compared to labeled resistor value gain calculation there was a difference of 0.89. To verify if this was accurate, the resistor gain was recalculated using the measured resistance values and a difference of 0.73 was recorded, verifying the op amp gain measured was similar to the predicted gain.

The high gain op amp had a different result than the moderate gain circuit. The displayed voltages resulted in a gain of 25. When this value was checked with the labeled resistor value gain it was off by 2.95, 22.05. The measured resistance values generated a result of 22.03, which is farther off from the voltage gain than the labeled resistor gain. This could be caused by the the state of the op amp or operator error when recording values generated by the oscilloscope. 

2. Comment on the limits of op amp circuits with respect to maximum output voltage.

When measuring output voltage on the oscilloscope, the peak voltage would plateau due to the output voltage exceeding the limits that the oscilloscope could display. This made it difficult to calculate the gain at higher input voltages since the voltage output reading was not properly displayed.

3. Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the
negative voltage performance?

Yes, if you look at the graph for the unity gain inverting circuit, the slope is linear for the measured output and input voltages and it maintains this trend after the inflection point for the voltages. The equation for the trendline with a fit coefficient of 1 was also that of a linear plot, confirming this conclusion. 

4. Did the integrating and differentiating circuits perform the mathematical operations expected?

Yes and no. after the circuits were connected to the oscilloscope it was easy to see the operations being performed. On the function generator there are three options for the output wave shape: sinusoidal, triangular, and square. For the integrating op amp if you were to set the input signal, channel 1, to a triangular wave, the output wave would be sinusoidal. Similarly with the differentiating op amp, if you were to have the frequency generator set to triangular, channel 1 would display a triangular wave pattern but channel 2 would display a square wave, showing the input has been differentiated. But since the op amp is not fast enough to switch immediately with the currents the triangular and square waves are off making them not ideal calculators. This result was also seen across the square wave and the infinite slope outputs, the op amp simply cant keep up.

# Conclusion

Overall the op amps were able to perform the mathematical operations established by their circuit configurations. They generated gain values that coincided with their anticipated gain values using measured resistor values with a variance of 1% to 12% that increased with the gain. For the integrating and derivative op amp circuits, the resulting signals were representative of the corresponding functions but because the op amp does not currently have the ability to switch the signal instantaneously, there was some lag of the output signal. It was also noted that the oscilloscope was unable to display amplified output signals above 5 V. It was also observed that when high gain op amps are subjected to a low input voltage, interference can be observed in the input signal which can make transmission clarity difficult.