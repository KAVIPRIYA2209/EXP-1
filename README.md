## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:KAVIPRIYA S** |  | **Reg. No.:26018770** |  |
|---|---|---|---|
| **Date:2/12/2026** | | **Batch / Section:260DJ084** | |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1600" height="1237" alt="EX1D1" src="https://github.com/user-attachments/assets/8bb014aa-8f11-422a-bd28-ae83a317cf11" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1379" alt="EX1D2" src="https://github.com/user-attachments/assets/57076718-2919-44cd-ba4a-e276597b30b9" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="878" height="626" alt="EX1S" src="https://github.com/user-attachments/assets/9a990af6-315c-4bc9-9f81-cb97b1568161" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="872" height="385" alt="EX1S2" src="https://github.com/user-attachments/assets/a8360511-87cd-471b-8773-2520b9c5a4d2" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1324" height="668" alt="EX1" src="https://github.com/user-attachments/assets/6797de3d-76a3-4d62-84d7-c1e3665f4bfd" />

### B. KCL – Current measurements

<img width="1600" height="755" alt="EX1T2" src="https://github.com/user-attachments/assets/1cf3eac5-f72b-432c-89b3-368ea0c2046d" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1536" height="1536" alt="EX1P" src="https://github.com/user-attachments/assets/959a0dc9-378f-44a5-b181-cd44c68b4bd4" />
<img width="1536" height="511" alt="EX1C" src="https://github.com/user-attachments/assets/ab087892-00c5-410b-a5aa-d7603e214153" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1536" height="1024" alt="EX1C1" src="https://github.com/user-attachments/assets/649d4a8a-13f1-4f11-9976-4720b5c0b3e4" />
<img width="1269" height="914" alt="EX1R" src="https://github.com/user-attachments/assets/babe0e9a-c465-4f92-a499-9b6fd13f781a" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
