# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | Amalesh.S | **Reg. No.:** | 26013056 |
|---|---|---|---|
| **Date:** | 2/12/2026 | **Batch / Section:** | 26ODJ150 |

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

<img width="1280" height="557" alt="WhatsApp Image 2026-12-02 at 7 02 04 PM" src="https://github.com/user-attachments/assets/f32ec5aa-0b6c-491f-b2c8-1c8232f0d47c" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1280" height="563" alt="WhatsApp Image 2026-12-02 at 7 02 05 PM" src="https://github.com/user-attachments/assets/e084efc5-0ae3-4dc9-ab45-2237c271bfa1" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1078" height="622" alt="Screenshot 2026-12-02 155728" src="https://github.com/user-attachments/assets/4d8e2f36-ce35-44fa-98a7-d87e1d6e60b1" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="947" height="522" alt="Screenshot 2026-12-02 175501" src="https://github.com/user-attachments/assets/f6f66bc7-e376-4eea-aec2-a880cbea73d0" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 10K Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 12v | 6.29v |
| 2 | 13v | 6.29v |
| 3 | 14v | 6.30v |
| 4 | 15v | 6.30v |
| 5 | 16v | 6.30v |
| 6 | 17v | 6.31v |

### B. Load regulation (Vin = 12V, constant; VNL = 6.28V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 100 Ω | 6.25v |
| 2 | 200 Ω | 6.26v |
| 3 | 300 Ω | 6.27v |
| 4 | 400 Ω | 6.28v |
| 5 | 500 Ω | 6.28v |
| 6 | 600 Ω | 6.28v |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1280" height="753" alt="WhatsApp Image 2026-12-02 at 7 15 01 PM" src="https://github.com/user-attachments/assets/856fc33f-1674-45b8-ac62-f2230a3a5cb8" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1280" height="713" alt="WhatsApp Image 2026-12-02 at 7 15 01 PM (1)" src="https://github.com/user-attachments/assets/d67deb1c-f978-4671-996a-619f554256a2" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
