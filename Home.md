# Lab Report 4: Go Big: Operational Amplifiers

* Benjamin Lin
* Avis Chen

  02/24/2025

# Lab Summary

This lab is designed to explore different uses of op-amps by highlighting areas where it performs well and where the op-amp's function is limited. There are several different circuit configurations to generate data on performance (inverting, voltage following, integrating, and differentiating configurations). In the lab, we will perform theoretical calculations to predict outcomes and compare them to the actual measured outcomes. It was found that the behavior of the LM741 op-amp generally aligned with the expected outcomes but had output beyond certain voltage and frequency ranges specific to each circuit configuration.

# Methods/Tests: 

This lab will require the following equipment:

•	A Bread Board

•	Two DC Power supplies

•	A Digital Multimeter

•	A Function Generator

•	An Oscilloscope

•	Resistors: 1 kΩ, 4.7 kΩ, 8.2 kΩ, two 68 kΩ, 150 kΩ, 270 kΩ, 330 kΩ, 1.5 MΩ

•	Capacitors: 1nF and 100 nF

•	An LM741 Op Amp

•	A 1 kΩ trimmer potentiometer

***

### Part 1: Limits of Op Amps

_Objective: Learn to use Op Amps, its circuits, and applications._

Produce the following Inverting Op-Amp circuit as follows.

<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/5462b73f10e0e2673a17168a0d039560bbd70ac7/Circuit%201.png width=50%>
</p>

_Image 1: Inverting Op-Amp circuit from Lab 4._

To calculate theoretical gain for an inverting Op Amp, we will use the equation $A = - \frac{R_f}{R_1}$ where $R_f$ is the resistor bridging $V_{in}$ and $V_{out}$

To calculate actual gain for an inverting Op Amp, we will use the equation $A = \frac{V_{out}}{V_{in}}$

Using both the theoretical and actual gain, we can plot the two together and note different patterns in the op amp performance.

***

Next, we will look at how an op-amp (which is DC) deals with a function generator (AC) input. The we will change the circuit by raising the theoretical gain ($R_f$ > $R_1$) and adding a function generator in place of the potentiometer input. Refer to the following circuit diagram.

<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/5462b73f10e0e2673a17168a0d039560bbd70ac7/Circuit%202.png width=50%>
</p>

_Image 2: Inverting Op Amp circuit with function generator from Lab 4._

Finally, we will look at the limits of an op-amp when the theoretical gain is very large ($R_f$ >>> $R_1$). The only difference between this circuit and the last circuit is the new values for $R_f$ and $R_1$.

<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/5462b73f10e0e2673a17168a0d039560bbd70ac7/Circuit%203.png width=50%>
</p>

_Image 3: Inverting Op Amp circuit with large gain and function generator from Lab 4._

***

### Part 2: Op Amps and Frequency Response

The first circuit we will construct for part 2 is a voltage follower circuit, diagram pictured below. 

<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Circuit%204.png width=50%>
</p>

_Image 4: Voltage follower circuit diagram retrieved from the Lab 4 Manual._

Start by setting the function generator to a 1 kHz, 1 V amplitude sine wave. The output of the voltage follower circuit should match the input exactly at low frequencies. Verify this behavior by modifying the frequency. Note the frequency where the input and output voltages begin to diverge from one another and what the behavior of the becomes as the frequency is increased above this point.   


***

Next, construct the integrating op amp circuit shown below.

<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Circuit%205.png width=50%>
</p>

_Image 5: Integrating op-amp circuit diagram retrieved from Lab 4 Manual._

Record the oscilloscope output (via photo or sketch) for sine, square, and triangle wave inputs, each of which should be set to 4 kHz and 1 V peak-to-peak amplitude. 

After recording the output at these values, modify the frequency and amplitude of the function generator and observe the behavior of each graph. Note where the behavior of the integrating op-amp changes and predict what may be preventing the circuit from behaving in an ideal manner.


***

The last circuit we will construct is a differentiating op-amp circuit, as seen in the circuit diagram below. 

<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Circuit%206.png width=50%>
</p>

_Image 6: Differentiating op-amp circuit diagram retrieved from Lab 4 Manual._

Similar to what was done for the integrating op-amp, record the oscilloscope output for a sine, square, and triangle wave set at 1 kHz, 2 V peak-to-peak amplitude. Adjust the frequency and amplitude and note where the behavior of the circuit begins to differ.


# Results:

## Equipment Pre-Check

### Resistors

| Expected (kΩ +- 5%) | Measured | In Tolerance? (Y/N) |
| ---- | ---- | ---- |
| 1 | 0.990 | Y |
| 4.7 | 4.667 | Y |
| 8.2 | 8.13 | Y |
| 68 | 67.0 | Y |
| 68 | 67.3 | Y |
| 150 | 148.4 | Y |
| 270 | 268.4 | Y |
| 330 | 333.5 | Y |
| 1500 | 1510 | Y |

_Table 1: Measured resistor values._

### Capacitors

| Code | Expected (nF) | Measured | In Tolerance? (Y/N) |
| ---- | ---- | ---- | ---- |
| 102 | 1.00 | 1.30 | N/A |
| 104M | 100 (+-20%) | 106.5 | Y |

_Table 2: Measured capacitor values._

## Part 1: Limits of Op Amps 

### Part 1.1: Unity Gain Inverting Op-Amp

For this section, we tested the accuracy and range of our inverting op-amp.

| Vi   | Vo   | Expected Gain | Actual Gain |
|------|------|--------------|-------------|
| -15  | 14.2 | -1.0045      | -0.94667    |
| -14  | 13.8 | -1.0045      | -0.98571    |
| -12  | 11.8 | -1.0045      | -0.98333    |
| -8   | 7.8  | -1.0045      | -0.975      |
| -5   | 4.6  | -1.0045      | -0.92000    |
| 0    | -0.4 | -1.0045      | N/A         |
| 5    | -5.4 | -1.0045      | -1.0800     |
| 8    | -8.4 | -1.0045      | -1.0500     |
| 12   | -12.4| -1.0045      | -1.0333     |
| 14   | -12.8| -1.0045      | -0.91429    |
| 14.6 | -12.8| -1.0045      | -0.87671    |

_Note: The N/A value for actual gain is listed because we cannot divide by 0._

Example calculations: $A_{Expected} = -\frac{R_f}{R_1}; A_{Actual} = \frac{V_o}{V_{in}}$

_Table 3: Voltage output response to voltage input._

These values are based on our inverting op-amp circuit. The 67.3k resistor is $R_{f}$, the 67.0k resistor is $R_{in}$ in the produced circuit.

We find that our Op Amp is **NOT** symmetrical, it is only symmetrical until reaching maximum output saturation. The maximum output saturation also appears sooner in the negative output than in the positive output. This is reflected in the data points where the largest $V_{in}$ values do not produce linear $V_{out}$ values (where the lower voltages are capped at -12.8 and maximum is capped at 14.2).

We also observed the input voltage at 0 with an output voltage at -0.4. This seems to be an offset value from the op-amp or measuring devices.

<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Lab%204%20Graph%201.1.png width=75%>
</p>

_Figure 1: Actual gain plotted against the theoretical gain._

### Part 1.2: Moderate Gain Inverting Op-Amp

The next sections of the experiment (1.2 and 1.3), we look at the gain limits for AC function generators through a DC op-amp. We can test the limits by comparing its viability in a lower gain application (approx. 40) to a higher gain application (approx. 1500)

_Note: Minimum amplitude from function generator is ~0.4V. This causes the maximum gain to be lower than expected because the power rails do not have a big enough voltage difference. We added a 4.7k resistor between function generator and Vi to bring down our effective voltage input to ~0.24V. Function generator set to 100hz._

Our expected gain for this circuit is $A_{Expected} = \frac{333.5k}{8.13k} = -41.02$ using peak to peak voltage differences (absolute values)

Using our measured values for $A_{Actual} = \frac{V_{out}}{V_{in}}$, we see our actual gain for the circuit to be $A = \frac{19.4}{0.472} = 41.10$

This shows the gain within 3% difference.

### Part 1.3: High Gain Inverting Op-Amp

This part uses the same general circuit as part 1.2, except we switch $R_f$ to a 1500k resistor (measuring at 1510k) instead of 330k, and we also swap $R_1$ to a 1k resistor (measured 0.990k) for the 8.2k resistor.

This gives us an expected gain of $A_{Expected} = \frac{1510}{0.990} = 1525.25$. While this gain is very large, the actual gain that was experienced is $A = \frac{27.2}{0.748} = 36.36$. This is based on peak to peak voltage differentials.

We can see that the voltage gain is limited severely, as the actual gain is only 2.4% of the expected value. This is likely due to the input voltage rails on the op-amp. Since we were only putting in 30V of difference to the op-amp, it limits the amount of voltage difference possible in the output because it is not available in the power rails.

## Part 2: Op Amps and Frequency Response

### Part 2.1: Voltage Follower

As seen in the pictures below, the output of the voltage follower circuit matched the voltage of the input exactly at low frequencies but deviated at high frequencies. The discrepancy between the input and the output became noticeable at approximately 12.5 kHz. 

_Note: Used 67.3k measured resistor_


<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Lab%204%202.1%20Voltage%20Follower%20100%20Hz.jpg width=75%>
</p>

_Figure 2: Oscilloscope output for the voltage follower circuit at 111 Hz._

<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Lab%204%202.1%20Voltage%20Follower%2010%20kHz%202.jpg width=75%>
</p>

_Figure 3: Oscilloscope output for the voltage follower circuit at 10 kHz._

<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Lab%204%202.1%20Voltage%20Follower%2020%20kHz.jpg width=75%>
</p>

_Figure 4: Oscilloscope output for the voltage follower circuit at 20 kHz. The voltage output deviates significantly from the input, resembling a triangle wave more than a sine wave._


### Part 2.2: Integrating Op-Amp

The behavior of the integrating op-amp circuit across various waveforms is recorded in the photographs below.

_Note: Replaced the 22k with a 8.2k (measured as 8.13k) and 220k with a 150k (measured as 147.4)._

_Note: We misinterpreted the lab manual and did not take all of our photos at 4 kHz and 1 V peak-to-peak (we did, however, separately record sine waves at 4 kHz frequency and 1 V p2p amplitude, omitted due to redundancy with the sine wave below). Some graphs may appear different than intended since our function generator was set at a frequency lower than 4 kHz._

<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Lab%204%202.2%20Integrating%20Op-Amp%201kHz.jpg width=75%>
</p>

_Figure 5: Oscilloscope output for the integrating op-amp circuit with a 2V peak-to-peak sine wave input._

<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Lab%204%202.2%20Integrating%20Op-Amp%20Square.jpg width=75%>
</p>

_Figure 6: Oscilloscope output for the integrating op-amp circuit with a square wave input._


<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Lab%204%202.2%20Integrating%20Op-Amp%20Triangle.jpg width=75%>
</p>

_Figure 7: Oscilloscope output for the integrating op-amp circuit with a triangle wave input._


### Part 2.3: Differentiating Op-Amp

The behavior of the differentiating op-amp circuit across various waveforms is recorded in the photographs below.

<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Lab%204%202.3%20Differentiating%20Op-Amp%20Sine.jpg width=75%>
</p>

_Figure 8: Oscilloscope output for the differentiating op-amp circuit with a 10 kHz sine wave input._


<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Lab%204%202.3%20Differentiating%20Op-Amp%202.3%202V%20P2P.jpg width=75%>
</p>

_Figure 9: Oscilloscope output for the differentiating op-amp circuit with a 2 kHz 2V peak-to-peak sine wave input._


<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Lab%204%202.3%20Differentiating%20Op-Amp%20Square.jpg width=75%>
</p>

_Figure 10: Oscilloscope output for the differentiating op-amp circuit with a square wave input._


<p align="center">
  <img src=https://github.com/bean-lin/BAE305-SP25-Lab4/blob/main/Lab%204%202.3%20Differentiating%20Op-Amp%20Triangular.jpg width=75%>
</p>

_Figure 11: Oscilloscope output for the differentiating op-amp circuit with a triangle wave input._


# Discussion: 

## Discussion Question 1a:

_Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain._

The first circuit (part 1.1) demonstrated similar theoretical and actual gain values. They remain within a few percent difference until the extreme negative or positive inputs. Once it reaches this point, it more clearly deviates. It also deviates at a lower absolute voltage on the positive input/negative output side, showing asymmetrical outputs from the op-amp.

The second circuit's (part 1.2) gain was expected to be 41.02 and measured as 41.10. This shows a 3% deviation which is very close to what is expected. It is around the same amount of deviation as less extreme values from part 1.1.

The third circuit's (part 1.3) actual gain was extremely inaccurate compared to the expected gain. We observed a gain of 36.36 when we expected 1525.25 gain. This is probably due to the power supplied through the power rail. Since the voltage differential input into the op-amp is only 30V peak to peak, the op-amp cannot output more than 30V peak to peak. This is observed as our maximum voltage differential was measured as 27.2. This limits our gain because $V_{out}$ is unable to be larger than 30V. Overall, the op-amp works close to ideally with only a few % of error at lower gain/input voltages. These inaccuracies are amplified as bigger gain values, and as power rail limits are reached.

## Discussion Question 1b:

_Comment on the limits of op-amp circuits with respect to maximum output voltage._

As referenced previously in the report, op-amps are fundamentally limited by the voltage differences in the power rails. The voltage difference of the power rails define the range of voltage output available by the op-amp. For part 1.1, we observed a maximum output of 14.2V and a minimum output of -12.8V. This works to a total difference of 27V. This concept is reflected in our large gain circuit from part 1.3, where the maximum voltage output measured was 27.2V peak to peak. Overall, the op-amp is able to produce accurate voltage values with respect to gain when less than 27V output. Once it reaches this range, it quickly drops off as the op-amp cannot supply a larger voltage difference.

## Discussion Question 1c:

_Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?_

The LM741 op-amp was not perfectly symmetric between the positive and negative voltage outputs. The maximum voltage output was 14.2V, while the minimum was -12.8V. This asymmetry could be for several reasons, like inaccurate voltage input, or degradation within the op-amp.

## Discussion Question 2:

_Did the integrating and differentiating circuits perform the mathematical operations expected?  Explain._

The integrating and differentiating circuits generally performed the mathematical operations that were expected of them. 

For the integrating op-amp circuit, it was seen that the output for a sine wave approximated an inverted cosine wave, the square wave output a triangle wave (before saturating and leveling off), and the triangle wave output resembled a smoothed out (albeit one that is somewhat compressed). With the exception of the square wave, this aligns with the expected behavior of an integrating function. The abnormal behavior of the square wave can be explained as a limitation of the capacitor used; the capacitor can only store a finite amount of charge. This explanation aligns with how the square wave output does not oscillate or otherwise behave noisily, it simply flattens out. In a sense, this can be likened to the circuit having a limited amount of "memory," as one would describe a computer with limited processing power. This behavior would be obscured at higher frequencies, as the input voltage would flip signs before the capacitor fully saturated, preventing the output from reaching a plateau.

For the differentiating op-amp circuit, it was observed that the sine wave output became offset by a quarter of the period (or put another way, it output the cosine function), the square wave (after stabilizing) output a flat zero volts, and the triangle wave (after stabilizing) output a square wave of matching the sign of the triangle wave's slope. Before stabilizing, both the square and triangle waves displayed a sharp spike that overshot then oscillated around the anticipated value while dampening. This non-ideal behavior comes from the fact that the sharp corners of the input square or triangle wave forms are non-differentiable and would require the output graph to match the discontinuity with a point of infinite slope. This, of course, is not possible for the real structure of the capacitor in the op-amp to match.

# Conclusion:

This lab helped our group successfully demonstrate functional uses and limitations of op-amps by testing multiple circuits. These experiments highlighted drawbacks with voltage supply, asymmetry in voltage supply, and interactions with capacitors and waveforms. Some key findings from our group are that the op-amp works accurately at low gain but deviates at high gain, the LM741 is asymmetrical in voltage output, the voltage follower works well in low frequencies, and the integrating and differentiating op-amp circuits behave nonideally because of waveforms. Overall, the experiments helped our group understand real-world applications of op-amps while highlighting aspects where it performs well and where limitations arise.

