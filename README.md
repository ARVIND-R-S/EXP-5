# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | ARVIND R S | **Reg. No.:** | 26017022 |
|---|---|---|---|
| **Date:** | 05.12.2026 | **Batch / Section:** | 19EE305-260DJ153 |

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

<img width="1280" height="785" alt="9a48ade8-1370-4f8e-8058-c8bb5b965345" src="https://github.com/user-attachments/assets/dc59cf05-8837-4b41-ba3e-c4a420d7f611" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1280" height="723" alt="c8396bea-422d-45fa-a1b7-f1bba1a55077" src="https://github.com/user-attachments/assets/4b0f8d26-bfc4-4648-8b67-47ed0da39bac" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="561" height="207" alt="730065826-80282eb5-33b0-4d74-a6d7-76f42d546ebb" src="https://github.com/user-attachments/assets/c1691296-39ae-47c7-8bed-8f38bd467cf9" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="553" height="222" alt="730066166-3a63fce6-5fb1-4631-bb23-dc5a2ef7b58a" src="https://github.com/user-attachments/assets/55bb0e4f-e822-4b82-951c-61f2ab11ada1" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ___100_____ Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 12.0 | 5.14 |
| 2 | 13.0 | 5.16 |
| 3 | 14.0 | 5.17 |
| 4 | 15.0 | 5.17 |
| 5 | 16.0 | 5.18 |
| 6 | 17.0 | 5.19 |

### B. Load regulation (Vin = __17______ V, constant; VNL = __5.21______ V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 100 | 5.19 |
| 2 | 200 | 5.20 |
| 3 | 300 | 5.20 |
| 4 | 400 | 5.20 |
| 5 | 500 | 5.20 |
| 6 | 600 | 5.21 |
| 7 | | |
| 8 | | |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1280" height="812" alt="3716e190-1d0d-4952-a877-b30841048fc6" src="https://github.com/user-attachments/assets/a573d9fd-44f0-4702-8c55-a95a65b26894" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1280" height="772" alt="f1be8858-146e-494a-b5db-5adb3aaf49ae" src="https://github.com/user-attachments/assets/81212220-92b5-45f6-8000-c4749c388819" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
