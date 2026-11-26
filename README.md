# AC-DC Power Supply | PCB Design & Implementation

![Hardware](https://img.shields.io/badge/Hardware-PCB-orange)
![Simulation](https://img.shields.io/badge/Simulation-PSpice-blue)
![Design](https://img.shields.io/badge/Design-OrCAD-green)
![University](https://img.shields.io/badge/University-Boğaziçi-red)

## Project Overview

This project presents the design, simulation, fabrication, and experimental validation of a low-voltage AC-to-DC power supply.

Developed as part of the EE101 course at Boğaziçi University, the project combines analog circuit design, PCB layout, hardware fabrication, soldering, and laboratory testing.

The circuit converts an AC input into a nominal 4.7 V DC output using a full-wave bridge rectifier, a capacitor filter, and a Zener voltage regulator.

![PCB Prototype](images/pcb-front.jpeg)

## System Architecture

![Circuit Overview](images/circuit-overview.png)

The system consists of five functional stages:

- **AC Source:** Provides the alternating input voltage.
- **Bridge Rectifier:** Converts AC into pulsating DC using four diodes.
- **Capacitor Filter:** Reduces voltage ripple using a 2200 µF capacitor.
- **Zener Regulator:** Provides voltage regulation around 4.7 V.
- **LED Load:** Demonstrates the functionality of the DC power supply.

## Circuit Design

The circuit was designed and simulated using OrCAD and PSpice.

![Circuit Schematic](images/circuit-schematic.png)

### Main Components

| Component | Specification |
|---|---|
| AC Source (simulation) | 10 V peak, 50 Hz |
| Rectifier Diodes | 4 × 1N400x series |
| Filter Capacitor | 2200 µF / 16 V |
| Zener Diode | 4.7 V |
| Series Resistor | 220 Ω |
| LED Load | Red LED |
| PCB Material | FR4 |

## PCB Layout and Design

The circuit schematic was converted into a PCB layout, considering component placement, electrical connections, and copper trace routing.

![PCB Routing](images/pcb-routing.jpeg)

### PCB Design Iterations

![PCB Design 1](images/pcb-design-1.jpg)

![PCB Design 2](images/pcb-design-2.jpg)

![PCB Design 3](images/pcb-design-3.jpg)

## Physical Implementation

The PCB was physically fabricated and assembled using through-hole electronic components.

The manufacturing process included:

- PCB layout preparation
- Photoresist-based pattern transfer
- Copper etching
- Component placement
- Manual soldering
- Electrical connection testing
- Hardware troubleshooting

### Component Side

![PCB Front](images/pcb-front.jpeg)

### Copper and Soldering Side

![PCB Back](images/pcb-back.jpeg)

## Circuit Simulation

Transient analysis was performed using PSpice to evaluate the output voltage and the behavior of the voltage regulation circuit.

![Simulation Results](images/simulation-results.jpeg)

The simulated DC output voltage was approximately 4.65 V.

## Experimental Validation

The fabricated PCB was tested in the electronics laboratory using digital multimeters.

![Experimental Testing](images/experimental-test.jpeg)

### Simulation vs. Experimental Results

| Parameter | Simulation | Experimental |
|---|---:|---:|
| AC Input Voltage | 10 V peak | 10.38 V AC meter reading |
| DC Output Voltage | 4.650 V | 4.863 V |

The measured DC output voltage differed from the simulation by 0.213 V, corresponding to approximately 4.58%.

The simulated and measured AC input values use different voltage conventions and should not be directly compared without further verification.

The output voltage deviation may be attributed to component tolerances, non-ideal diode characteristics, input conditions, and measurement uncertainties.

## Hardware Debugging

During initial testing, an insufficient solder joint caused intermittent electrical contact and LED flickering.

The connection was identified and corrected through re-soldering, after which the circuit operated successfully.

This process provided practical experience in hardware troubleshooting and experimental verification.

## Engineering Skills Demonstrated

- Analog Circuit Design
- PCB Design and Routing
- OrCAD Capture
- PSpice Circuit Simulation
- AC-to-DC Conversion
- Full-Wave Bridge Rectification
- Capacitive Filtering
- Zener Voltage Regulation
- PCB Fabrication
- Through-Hole Soldering
- Hardware Debugging
- Laboratory Measurements
- Experimental Data Analysis

## Future Improvements

- Improved voltage regulation
- Output ripple characterization
- Load regulation analysis
- Power efficiency measurements
- Thermal analysis
- Compact PCB layout optimization

## Project Information

**University:** Boğaziçi University

**Department:** Electrical and Electronics Engineering

**Course:** EE101 – Orientation to Electrical Engineering

**Project Date:** January 2025

**Developed by:** Ecem Küçük & Alper Güven

---

*From circuit simulation to physical hardware implementation.*
