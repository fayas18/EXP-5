<img width="1600" height="727" alt="zener line graph" src="https://github.com/user-attachments/assets/42317c74-b34e-4710-b873-8b0c992a9e69" /># EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | S.FAYAS GANI| **Reg. No.:** | |
|---|---|---|---|
| **Date:** | 05-12-26| **Batch / Section:** |26ODJ084 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1446" height="629" alt="LINE ZENER" src="https://github.com/user-attachments/assets/0d5fdf93-f228-4795-a10b-72bc401d20dd" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1600" height="637" alt="load zener" src="https://github.com/user-attachments/assets/375845be-3991-4fd3-822e-710c98c19d9c" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="837" height="342" alt="Screenshot 2026-12-05 182152" src="https://github.com/user-attachments/assets/14f2a689-0795-41c4-9ed6-38731cae7d52" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

xsw2<img width="875" height="356" alt="Screenshot 2026-12-05 182051" src="https://github.com/user-attachments/assets/6eed9143-82c3-4b19-aaa2-3d8695b35403" />



**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 10 Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |12.0 |5.14 |
| 2 |13.0 |5.16 |
| 3 |14.0 |5.17 |
| 4 |15.0 |5.17 |
| 5 |16.0 |5.18 |
| 6 |17.0 |5.19 |

### B. Load regulation (Vin = 12 V, constant; VNL = 0 V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |100 |5.19 |
| 2 |200 |5.20 |
| 3 |300 |5.20 |
| 4 |400 |5.20 |
| 5 |500 |5.20 |
| 6 |600 |5.21 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)
<img width="1600" height="727" alt="zener line graph" src="https://github.com/user-attachments/assets/2c76f484-caff-4ac9-b1d2-7fae083eba3a" />
<img width="1367" height="1600" alt="zener line graph og" src="https://github.com/user-attachments/assets/3d5b7bc3-34d5-4bb7-afe6-25319eb41a03" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1600" height="894" alt="zener diode load graph" src="https://github.com/user-attachments/assets/4e5af415-099c-4057-bafc-1d6e63ad7b63" />
<img width="1464" height="1600" alt="zener load graph og" src="https://github.com/user-attachments/assets/02252487-79e7-4e77-b847-1eb0c197a1ec" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
