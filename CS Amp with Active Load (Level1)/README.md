# Common Source Amplifier with Active Load

## Overview

The project is targeted towards designing a CS amplifier using a PMOS as a load using 0.5µm technology process node. The main aim is to obtain a high gain and observe the output swing. 

## Design Specifications

| Parameter                | Symbol      | Given/Target Value | Unit |
| ------------------------ | ----------- | ------------------ | ---- |
| **Supply Voltage**       | $V_{DD}$    | 3                  | V    |
| **Bias Current Source**  | $I_{bias}$  | 10                 | µA   |
| **Power Budget**         | $P_{dc}$    | $\le$ 1            | mW   |
| **Technology Node**      | $L_{min}$   | 0.5                | µm   |
| **Voltage Gain**         | $A_v$       | **$\ge$** 25       | V/V  |
| **Output Swing**         | $V_{swing}$ | 1.5                | V    |
| **Unity Gain Bandwidth** | $B_W$       | **$\ge$** 100      | MHz  |
| **Load Resistance**      | $R_L$       | 1                  | MΩ   |
| **Load Capacitance**     | $C_L$       | 1                  | pF   |

## Simulation Results

| Parameter                | Target/Expected | Simulated Result | Remarks                                                                |
| ------------------------ | --------------- | ---------------- | ---------------------------------------------------------------------- |
| **Gain (**$A_v$**)**     | 57.145 V/V      | 58.479 V/V       | The gain is higher due to the higher $r_o$ of the transistors.         |
| **Output Swing**         | 1.5 V           | 1.5-1.6 V        | -                                                                      |
| **3-dB Bandwidth**       | 3.21 MHz        | 2.83 MHz         | The bandwidth is slightly lower than expected due to higher $R_{out}$. |
| **Unity Gain Bandwidth** | 183.435 MHz     | 163.63 MHz       | -                                                                      |
| **Power Consumption**    | $\le$ 1 mW      | 966.174 µW       | The power budget is satisfied.                                         |

## Schematics and Plots

### 1. Circuit Schematic

![Circuit Schematic](Attachments/Schematic.png)

### 2. DC Analysis & Operating Point

![DC Analysis](Attachments/BiasParameters.png)

### 3. AC Analysis (Bode Plot)

![AC Analysis|700](Attachments/ACResponse.png)

### 4. Transient Analysis

![Transient Analysis](Attachments/TransientResponse.png)

![TransientResponse3](Attachments/TransientResponse3.png)
Output voltage variation at the output operating point when input signal is varied.

Note: Input voltage is varied from 10 mV to 20 mV in steps of 1 mV.
## Key Observations, Inferences & Takeaways

* **Trade-off between Gain and Bandwidth:** There is a clear tradeoff between gain and bandwidth. As the gain increases, the bandwidth decreases. 

* **Output Swing:** The swing is determined by $V_{swing}$ = $V_{out_{max}}$ - $V_{out_{min}}$ . The maximum output voltage is determined by the overdrive voltage of PMOS load as it requires a certain overdrive voltage across it such that it is in saturation. The minimum output voltage is determined by the overdrive voltage of NMOS input transistor such that it operates in saturation. In transient response, we can clearly observe that the output is only allowed to swing between 0.5 V and 2.1 V around the operating point.
## Note and Future Improvements

* **Note:** The MOS model used is a level 1 model, where the parameters chosen are arbitrary but realistically within the range. The model used for the 0.5µm node might not be realistic, but it provides for easy hand calculations and intuition for the design.

* **Future Work:**
  * Implementation using accurate and realistic BSIM3/BSIM4 models, and moving to a smaller technology nodes like 180nm.
