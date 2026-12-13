# Common Source Amplifier with Active Load

## Overview

The project is targeted towards designing a CS amplifier using a PMOS as a load using 180nm technology process node. The main aim is to obtain a high unity gain bandwidth and observe the output swing. 

## Design Specifications

| Parameter                | Symbol      | Given/Target Value | Unit |
| ------------------------ | ----------- | ------------------ | ---- |
| **Supply Voltage**       | $V_{DD}$    | 1.8                | V    |
| **Bias Current Source**  | $I_{bias}$  | 10                 | µA   |
| **Power Budget**         | $P_{dc}$    | $\le$ 630          | µW   |
| **Technology Node**      | $L_{min}$   | 180                | nm   |
| **Voltage Gain**         | $A_v$       | **$\ge$** 10       | V/V  |
| **Output Swing**         | $V_{swing}$ | 1.0                | V    |
| **Unity Gain Bandwidth** | $B_W$       | **$\ge$** 200      | MHz  |
| **Load Resistance**      | $R_L$       | 1                  | MΩ   |
| **Load Capacitance**     | $C_L$       | 1                  | pF   |

## Simulation Results

| Parameter                | Target/Expected | Simulated Result | Remarks                                         |
| ------------------------ | --------------- | ---------------- | ----------------------------------------------- |
| **Gain (**$A_v$**)**     | 10 V/V          | 11.3 V/V         | -                                               |
| **Output Swing**         | 1.0 V           | 1.0 - 1.1 V      | -                                               |
| **3-dB Bandwidth**       | -               | 19.177 MHz       | -                                               |
| **Unity Gain Bandwidth** | 238.732 MHz     | 224.145 MHz      | Lower than expected due to intrinsic capacitors |
| **Power Consumption**    | $\le$ 630 µW    | 456.6 µW         | The power budget is satisfied.                  |

## Schematics and Plots

### 1. Circuit Schematic

![Circuit Schematic](Attachments/Schematic.png)

### 2. DC Analysis & Operating Point

![DC Analysis](Attachments/BiasParameters1.png)

Input NMOS Bias Parameters

![DC Analysis](Attachments/BiasParameters2.png)

PMOS Load Bias Parameters

![DC Analysis](Attachments/BiasParameters3.png)

### 3. AC Analysis (Bode Plot)

![AC Analysis|700](Attachments/ACResponse.png)

### 4. Transient Analysis

![Transient Analysis](Attachments/TransientResponse.png)

## Key Observations, Inferences & Takeaways

* **Trade-off between Gain and Bandwidth:** There is a clear tradeoff between gain and bandwidth. As the gain increases, the bandwidth decreases. 

* **Output Swing:** The swing is determined by $V_{swing}$ = $V_{out_{max}}$ - $V_{out_{min}}$ . The maximum output voltage is determined by the overdrive voltage of PMOS load as it requires a certain overdrive voltage across it such that it is in saturation. The minimum output voltage is determined by the overdrive voltage of NMOS input transistor such that it operates in saturation. 
## Note and Future Improvements

* **Note:** The MOS model used is a 180nm Predictive Technology Model (PTM).

* **Future Work:**
  * Implementation of Differential Amplifiers, Telescopic and Folded Cascode Amplifiers.
