# 9. Design and Implementation of Astable and Monostable Multivibrator

## Aim

To design and implement Astable and Monostable Multivibrators using IC 555 Timer.

## Apparatus Required

| S.No. | Name of the Apparatus | Range | Quantity |
|:---:|---|:---:|:---:|
| 1. | Function Generator | 3 MHz | 1 |
| 2. | DSO | 30 MHz | 1 |
| 3. | Dual RPS | (0 – 30) V | 1 |
| 4. | IC 555 Timer | — | 1 |
| 5. | Bread Board | — | 1 |
| 6. | Resistors | 10 KΩ, 100 KΩ | 2 |
| 7. | Capacitors | 0.01 µF, 0.1 µF | Each 2 |
| 8. | Diode | 1N4007 | 2 |
| 9. | Connecting Wires and Probes | As required | — |

---

## Theory

### 1. Monostable Multivibrator

A Monostable Multivibrator, often called a one-shot multivibrator, is a pulse-generating circuit in which the duration of the output pulse is determined by the external RC network connected to the 555 timer.

In the stable or standby mode, the output of the circuit is approximately zero or at logic-low level. When an external trigger pulse is applied, the output is forced to go high (approximately equal to VCC).

The time for which the output remains high is determined by the external RC network connected to the timer. At the end of the timing interval, the output automatically returns to its logic-low stable state.

The output stays low until another trigger pulse is applied. The cycle then repeats. The Monostable Multivibrator has only one stable state (output low), hence the name Monostable Multivibrator.

### 2. Astable Multivibrator

When the power supply VCC is connected, the external timing capacitor C charges towards VCC with a time constant of (RA + RB)C.

During this time, pin 3 is high (approximately equal to VCC). When the capacitor voltage reaches 2/3 VCC, the upper comparator triggers the control flip-flop, making Q = 1. This turns ON the discharge transistor Q1, and the capacitor C starts discharging towards ground through RB and transistor Q1 with a time constant of RBC.

Current also flows into Q1 through RA. Resistors RA and RB must be large enough to limit this current and prevent damage to the discharge transistor Q1.

During the discharge of the timing capacitor C, when its voltage reaches 1/3 VCC, the lower comparator is triggered. At this stage, the flip-flop changes state, turning OFF transistor Q1 and allowing the external timing capacitor C to charge again.

Thus, the capacitor C is periodically charged and discharged between 1/3 VCC and 2/3 VCC.

The total time period is:

**Total Time Period:**

T = 0.69 (RA + 2RB) C

**Frequency:**

f = 1/T

f = 1.44 / [(RA + 2RB) C]

The capacitor voltage for a low-pass RC circuit subjected to a step input of VCC volts is given by:

VC = VCC [1 - exp(-t/RC)]

---

## Design

### 1. Design of Monostable Multivibrator

**Given:**

- Frequency, f = 1 KHz
- Time period, T = 1/f = 1 ms
- Pulse width, T = 1.1 RAC

Assume:

C = 0.1 µF

**Calculation:**

T = 1.1 RAC

RA = T / (1.1 × C)

RA = 1 × 10⁻³ / (1.1 × 0.1 × 10⁻⁶)

RA ≈ 9.09 KΩ

Choose the nearest standard resistor value:

**RA = 10 KΩ**

### 2. Design of Astable Multivibrator

Design an Astable Multivibrator with an operating frequency of 1 KHz and a duty cycle of 25% using a 555 Timer IC.

**Given:**

- Frequency, f = 1000 Hz
- Duty Cycle, D = 25%

**Calculation:**

D = [RB / (RA + 2RB)] × 100

25 = [RB / (RA + 2RB)] × 100

100RB = 25RA + 50RB

50RB - 25RA = 0  ---- (1)

We know that:

T = 1/f

T = 1/1000

T = 1 ms

Also,

T = 0.69 (RA + 2RB) C

Assume:

C = 0.1 µF

Substituting the values:

0.69 (RA + 2RB) × 0.1 × 10⁻⁶ = 1 × 10⁻³

0.69RA + 1.38RB = 10⁴  ---- (2)

Solving equations (1) and (2), we get:

RA ≈ 7.25 KΩ

RB ≈ 3.63 KΩ

**Selected resistor values:**

- RA = 7.2 KΩ
- RB = 3.6 KΩ

---

## Procedure

### 1. Monostable Multivibrator

1. Connect the circuit as shown in the circuit diagram.
2. Apply negative triggering pulses at pin 2 with a frequency of 1 KHz.
3. Observe the output waveform and measure the pulse duration.
4. Theoretically calculate the pulse duration using the formula:

   Thigh = 1.1 RAC

5. Compare the theoretical value with the experimental value.

### 2. Astable Multivibrator

1. Calculate the values of resistors and capacitors using the design procedure.
2. Connect the circuit as shown in the circuit diagram.
3. Switch ON the power supply to the circuit.
4. Observe the output waveform using the DSO and measure the pulse duration.
5. Theoretically calculate the time period using:

   T = 0.69 (RA + 2RB) C

6. Compare the theoretical values with the experimental values.

---


**PIN DIAGRAM OF NE555 TIMER IC**

<img width="434" height="255" alt="image" src="https://github.com/user-attachments/assets/04240f77-3870-4351-b929-7df9d83d6c18" />


  **CIRCUIT DIAGRAM**
  
<img width="529" height="414" alt="image" src="https://github.com/user-attachments/assets/5f7822bf-16b3-4b2c-8ce7-9b64bd4cc40b" />


  **MODEL GRAPH:**

<img width="600" height="448" alt="image" src="https://github.com/user-attachments/assets/1df44664-4325-4171-925e-09693c1dd2b7" />


  **TABULATION:**

 <img width="1600" height="701" alt="image" src="https://github.com/user-attachments/assets/04083e6a-a67a-4658-8408-78f4c9fd6c42" />

<img width="1600" height="1263" alt="image" src="https://github.com/user-attachments/assets/28d25bb5-95bc-4950-b38b-aed189c24d9e" />

## Result
Thus the Astable and Monostable multivibrator is designed and tested using 555 timer IC

 

