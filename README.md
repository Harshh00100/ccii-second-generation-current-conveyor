# Second-Generation Current Conveyor (CCII+) — Analog IC Design

Full analog IC design flow for a Second-Generation Current Conveyor (CCII+), implemented in **45nm CMOS technology** using **Cadence Virtuoso** — from transistor-level schematic through post-layout parasitic-aware simulation.

## Overview

A current conveyor is a versatile analog building block used in signal processing, filtering, and instrumentation circuits. This project covers the complete design sign-off flow: schematic design → pre-layout simulation → physical layout → parasitic extraction → post-layout (parasitic-aware) simulation.

## Specifications Summary

| Parameter | Pre-Layout | Post-Layout |
|---|---|---|
| Technology | 45nm CMOS | 45nm CMOS |
| Current gain (Ix = Iz) | 0.9974 | 0.9976 |
| Voltage gain (Vz = Vy) | 1.029 | 1.044 |
| Impedance at port X | 128 Ω | — |
| Impedance at port Y | 601.3 MΩ | — |
| Capacitance at port Y (at 10⁵ Hz) | ~19.3 pF | — |
| Impedance at port Z | 188.698 kΩ | — |
| Gain bandwidth | 2.140 GHz | 2.051 GHz |
| Layout area | — | 67.760875 µm² |

## Design Flow & Results

### 1. Schematic

Transistor-level schematic implementation using 45nm PMOS/NMOS devices.

![Circuit Schematic](screenshots/09_circuit_schematic.png)

### 2. Pre-Layout Simulation — Current Gain

DC response confirming current gain of **0.9974** (Ix vs Iz) — near-ideal 1:1 current transfer.

![Current Gain DC Response](screenshots/01_current_gain_dc_response.png)

### 3. Pre-Layout Simulation — Voltage Gain

DC response confirming voltage gain of **1.029** (Vz vs Vy).

![Voltage Gain DC Response](screenshots/02_voltage_gain_dc_response.png)

### 4. Port Impedance — X

AC response showing port X impedance of **128 Ω**.

![Impedance at Port X](screenshots/03_impedance_x_ac_response.png)

### 5. Port Impedance & Capacitance — Y

AC response showing port Y impedance of **601.3 MΩ**, with capacitance of ~19.3 pF at 10⁵ Hz.

![Impedance and Capacitance at Port Y](screenshots/04_impedance_y_capacitance_ac_response.png)

### 6. Port Impedance — Z

AC response showing port Z impedance of **188.698 kΩ**.

![Impedance at Port Z](screenshots/05_impedance_z_ac_response.png)

### 7. Gain Bandwidth

Frequency response showing a gain bandwidth of **2.140 GHz**.

![Gain Bandwidth](screenshots/06_gain_bandwidth.png)

### 8. Physical Layout — Device Placement

Layout floorplan showing PMOS/NMOS device placement.

![Layout Device Placement](screenshots/07_layout_device_placement.png)

### 9. Physical Layout — Fully Routed

Complete routed layout with source/drain/gate connections and metal layers.

![Routed Layout](screenshots/08_layout_routed.png)

### 10. Parasitic Extraction (PEX)

Layout with extracted parasitic resistances and capacitances highlighted, used to generate a parasitic-aware netlist for post-layout simulation.

![Parasitic Extraction](screenshots/10_parasitic_extraction.png)

### 11. Post-Layout Simulation — Voltage Gain

Post-layout (parasitic-aware) DC response for Vz = Vy, confirming voltage gain of **1.044** — consistent with pre-layout results, validating the physical implementation.

![Post-Layout Voltage Gain](screenshots/11_post_layout_voltage_gain.png)

### 12. Post-Layout Simulation — Current Gain

Post-layout DC response for Ix = Iz, confirming current gain of **0.9976**.

![Post-Layout Current Gain](screenshots/12_post_layout_current_gain.png)

### 13. Layout Area

Final layout area: **67.760875 µm²**.

![Layout Area](screenshots/13_layout_area.png)

### 14. Post-Layout Voltage Gain Bandwidth

Post-layout frequency response showing voltage gain bandwidth of **2.051 GHz**.

![Post-Layout Voltage Gain Bandwidth](screenshots/14_voltage_gain_bandwidth.png)

## Key Takeaways

- Pre-layout and post-layout results remain closely matched (current gain: 0.9974 → 0.9976; voltage gain: 1.029 → 1.044), demonstrating a layout implementation that preserves the intended circuit performance despite parasitic effects.
- Full DRC/LVS/PEX sign-off flow completed in Cadence Virtuoso.
- Near-ideal port characteristics (low impedance at X, high impedance at Y and Z) match theoretical CCII+ behavior.

## Tools Used

`Cadence Virtuoso` · `Spectre Simulator` · `45nm CMOS Technology` · `DRC/LVS/PEX`

---

*Part of an ongoing portfolio of analog IC design work. See also: [CMOS OTA — Process Node Scaling](#) for a related project.*
