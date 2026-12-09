# Design-of-Integrator-and-Differentiator
### AIM:
To design and test the performance of integrator and differentiator circuits using Op-amp.
### APPARATUS REQUIRED:

| S.No | Name of the Apparatus        | Range/Specification     | Quantity     |
|------|------------------------------|---------------------------|--------------|
| 1    | Signal Generator             | 3 MHz                     | 1            |
| 2    | DSO                          | 30 MHz                    | 1            |
| 3    | Dual RPS                     | (0 – 30) V                | 1            |
| 4    | Op-Amp                       | µA741                     | 1            |
| 5    | Bread Board                  | —                         | 1            |
| 6    | Resistors                    | 1K, 10K, 100K             | 2            |
| 7    | Capacitors                   | 0.1 µF, 0.01 µF           | 1            |
| 8    | Connecting wires and probes  | As required               | As required  |

### THEORY:
### INTEGRATOR
A circuit in which the output voltage waveform is the integral of the input voltage waveform is the integrator. Such a circuit is obtained by using a basic inverting amplifier configuration if the feedback resistor Rf is replaced by a capacitor Cf . The expression for the output voltage is given as,
Vo = - (1/Rf C1 ) ∫ Vi dt
Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. Normally between fa and fb the circuit acts as an integrator. Generally, the value of fa < fb . The input signal will be integrated properly if the Time period T of the signal is larger than or equal to Rf Cf . That is,
T ≥ Rf Cf
The integrator is most commonly used in analog computers and ADC and signal-wave shaping circuits.
### DIFFEERENTIATOR:
The differentiator circuit performs the mathematical operation of differentiation; that is, the output waveform is the derivative of the input waveform. The differentiator may be constructed from a basic inverting amplifier if an input resistor R1 is replaced by a capacitor C1 . The expression for the output voltage is given as,
Vo = - Rf C1 ( dVi /dt )
Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. A resistor Rcomp = Rf is normally connected to the non-inverting input terminal of the op-amp to compensate for the input bias current. A workable differentiator can be designed by implementing the following steps:
1.	Select fa equal to the highest frequency of the input signal to be differentiated. Then, assuming a value of C1 < 1 µF, calculate the value of Rf.
2.	Choose fb = 20 fa and calculate the values of R1 and Cf so that R1C1 = Rf Cf.
The differentiator is most commonly used in wave shaping circuits to detect high frequency components in an input signal and also as a rate–of–change detector in FM modulators.
### DESIGN:
### INTEGRATOR
To obtain the output of an Integrator circuit with component values R1Cf = 0.1ms , Rf = 10 R1 and Cf = 0.01 µF and also if 1 V peak square wave at 1000Hz is applied as input.
We know the frequency at which the gain is 0 dB, fb = 1 / (2π R1 Cf) Therefore fb = 	 Since fb = 10 fa , and also the gain limiting frequency fa = 1 / (2π Rf Cf)
We get , R1 =	and hence Rf = 	.
### DIFFERENTIATOR
Design an op-amp differentiator that will differentiate an input signal with fmax = 100HZ Select fa = fmax = 100 HZ = 1 / 2πRFC1
Let C1 = 0.1μF
Then RF = 1 / 2π(102)(10-7)
= 15.9KΩ
Now choose fb = 10fa = 1 / 2πR1C1 Therefore, R1 = 1 / 2π(103)(10-7)
= 1.59KΩ Since RFCF = R1C1
We get, CF = (1.59*103*10-7) / 15.9*103
= 0.01μF


### INTEGRATOR CIRCUIT DIAGRAM

<img width="940" height="478" alt="image" src="https://github.com/user-attachments/assets/9b266103-e1da-4f93-b7a5-916e523fd14b" />

<img width="1075" height="658" alt="image" src="https://github.com/user-attachments/assets/4ac973c2-1fdf-4af2-9170-d48a68cfc552" />

### TABULATION:

| Wave Type   | Input Amplitude (V) | Input Time Period (ms) | Input Frequency (Hz) | Output Amplitude (V) | Output Time Period (ms) | Output Frequency (Hz) |
|-------------|---------------------|-------------------------|----------------------|----------------------|--------------------------|-----------------------|
| Sine Wave   |                     |                         |                      |                      |                          |                       |
| Square Wave |                     |                         |                      |                      |                          |                       |

<img width="933" height="447" alt="image" src="https://github.com/user-attachments/assets/7e5db267-685c-419a-99c7-dc21a44ddb63" />

### MODEL GRAPH

<img width="644" height="330" alt="image" src="https://github.com/user-attachments/assets/bff30b0a-c276-4bd8-8798-230a3bebd0b4" />

<img width="940" height="558" alt="image" src="https://github.com/user-attachments/assets/c061b815-c3f3-4d69-874d-a539c1bdf779" />

**PRACTICAL GRAPH**
<img width="1089" height="1529" alt="image" src="https://github.com/user-attachments/assets/944f9cf0-e11b-4bb1-8507-70c539b4d486" />

**SIMULATED OUTPUT**
<img width="1917" height="866" alt="Screenshot 2026-10-29 124619" src="https://github.com/user-attachments/assets/15e3cea2-5f3b-4784-bedc-c9f41f54ef45" />
<img width="1900" height="861" alt="Screenshot 2026-10-29 125651" src="https://github.com/user-attachments/assets/689f94d8-68cd-468e-9bc6-53fb1993b78b" />

### DIFFERENTIATOR CIRCUIT DIAGRAM

<img width="673" height="356" alt="image" src="https://github.com/user-attachments/assets/677abdb4-c856-4d60-a6cf-d48b23a6e4a3" />

<img width="1058" height="565" alt="image" src="https://github.com/user-attachments/assets/fe6f7453-8d14-4388-a0e4-13dcd6705bab" />

### TABULATION:

| Wave Type   | Input Amplitude (V) | Input Time Period (ms) | Input Frequency (Hz) | Output Amplitude (V) | Output Time Period (ms) | Output Frequency (Hz) |
|-------------|---------------------|-------------------------|----------------------|----------------------|--------------------------|-----------------------|
| Sine Wave   |                     |                         |                      |                      |                          |                       |
| Square Wave |                     |                         |                      |                      |                          |                       |
<img width="933" height="481" alt="image" src="https://github.com/user-attachments/assets/3224a651-e577-4da1-8f3e-0a856fe766b1" />


### MODEL GRAPH
<img width="940" height="1080" alt="image" src="https://github.com/user-attachments/assets/079984a9-bc54-4b2a-b4ee-e15aaf81e312" />

**PRACTICAL GRAPH**
<img width="947" height="1329" alt="image" src="https://github.com/user-attachments/assets/97e84b51-d04b-407e-91ff-233cfbeda76e" />

**SIMULATED OUTPUT**
<img width="1600" height="763" alt="image" src="https://github.com/user-attachments/assets/30ed7a72-5ce9-48d7-89c3-bfc981588e6e" />
<img width="1600" height="765" alt="image" src="https://github.com/user-attachments/assets/6cbdbe7b-18ee-4d55-a573-31d01fd219e7" />

### PROCEDURE
1.	Connections are given as per the circuit diagram
2. + Vcc and - Vcc supply is given to the power supply terminal of the Op-Amp IC.
3.	By adjusting the amplitude and frequency knobs of the function generator, appropriate input voltage is applied to the inverting input terminal of the Op- Amp.
4.	The output voltage is obtained in the CRO and the input and output voltage waveforms are plotted in a graph sheet.

### RESULT:
Thus an Integrator and Differentiator using op-amp are designed and their performance was successfully tested using op-amp IC 741.
