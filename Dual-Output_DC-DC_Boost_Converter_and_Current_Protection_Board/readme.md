# Dual-Output DC-DC Boost Converter and Current Protection Board

## 1. Project Title

**Dual-Output DC-DC Boost Converter and Current Protection Board**

## 2. Project Abstract

The Dual-Output DC-DC Boost Converter and Current Protection Board is a custom-designed power electronics PCB developed to generate two boosted DC output supplies with individual current-limiting sections.

The design consists of two independent switching boost-converter stages. One stage is designed for a nominal 12 V output, while the second stage generates a nominal 5 V output. Both sections use MC34063A-based switching converter circuitry, inductors, Schottky diodes, feedback resistors and filtering capacitors.

The board also incorporates separate current-limiting circuits using LM317L-based adjustable current regulators. These circuits provide individual output-current control for the two power channels.

The design demonstrates DC-DC power conversion, switching regulator implementation, current protection, feedback networks, component selection and PCB design.

## 3. Problem Statement

Electronic systems often require different DC voltage levels for their operation. Generating these voltage levels from a common input supply using separate converter modules can increase wiring complexity and circuit size.

Additionally, excessive output current can damage connected loads and power components.

This project addresses these requirements through a custom PCB integrating two independent boost-converter stages and separate current-limiting circuits.

## 4. Main Objectives

1. Design a dual-output DC-DC boost-converter PCB.
2. Implement a 12 V boost-converter section.
3. Implement a 5 V boost-converter section.
4. Use MC34063A switching regulator circuitry.
5. Integrate separate current-limiting circuits.
6. Implement LM317L-based adjustable current regulation.
7. Include suitable inductors and Schottky switching diodes.
8. Provide input and output filtering capacitors.
9. Provide dedicated input and control connectors.
10. Develop a complete PCB layout with proper power routing.

## 5. Functional Block Description

### Overall architecture

**DC Input → Two Boost Converter Channels → Individual Current-Limiting Circuits → Controlled Outputs**

### Channel 1: 12 V Boost Converter

The first channel contains:

- MC34063A switching regulator.
- 330 µH inductor.
- 1N5819WS Schottky diode.
- Feedback resistor network.
- Output filtering capacitors.
- 12 V output connection.

### Channel 2: 5 V Boost Converter

The second channel contains:

- MC34063A switching regulator.
- 330 µH inductor.
- 1N5819WS Schottky diode.
- Feedback resistor network.
- Output filtering capacitors.
- 5 V output connection.

### Current-Limiting Sections

Both channels include individual LM317L-based current-limiting circuitry with external resistors and capacitors.

## 6. Key Design Parameters

| Parameter | Design |
|---|---|
| Project Name | Dual-Output DC-DC Boost Converter |
| Converter Type | Switching Boost Converter |
| Main Controller IC | MC34063A |
| Current Regulator | LM317L |
| Output Channel 1 | 12 V nominal |
| Output Channel 2 | 5 V nominal |
| Inductor L1 | 330 µH |
| Inductor L2 | 330 µH |
| Switching Diodes | 1N5819WS |
| Input Type | DC input |
| Current Control | Individual channel current limiting |
| Feedback | Resistor-based feedback |
| Output Filtering | Electrolytic and ceramic capacitors |
| PCB Type | Custom power electronics PCB |
| Design Software | KiCad / eSim |

**Note:** Actual input-voltage range, output-current ratings, switching frequency, efficiency and maximum power must be established through component datasheets and circuit testing. They are not assumed here.

## 7. Major Components

| Reference | Component | Value / Part | Function |
|---|---|---|---|
| U1 | Switching Regulator | MC34063A | 12 V boost conversion |
| U2 | Switching Regulator | MC34063A | 5 V boost conversion |
| U3 | Adjustable Regulator | LM317L | 12 V current limiting |
| U4 | Adjustable Regulator | LM317L | 5 V current limiting |
| L1 | Inductor | 330 µH | 12 V converter energy storage |
| L2 | Inductor | 330 µH | 5 V converter energy storage |
| D1 | Schottky Diode | 1N5819WS | Switching rectification |
| D2 | Schottky Diode | 1N5819WS | Switching rectification |
| R1 | Resistor | 1 Ω | Converter circuit resistor |
| R2 | Resistor | 100 Ω | Converter feedback/control network |
| R3–R5 | Resistors | As shown in schematic | Feedback network |
| R6–R8 | Resistors | As shown in schematic | Feedback network |
| R12–R15 | Resistors | As shown in schematic | 5 V feedback network |
| R17–R18 | Resistors | As shown in schematic | 12 V current regulation |
| R19–R20 | Resistors | As shown in schematic | 5 V current regulation |
| C2 | Capacitor | 330 µF | 12 V output filtering |
| C3 | Capacitor | 10 µF | Output filtering |
| C4 | Capacitor | 1 µF | Output filtering |
| C6 | Capacitor | 330 µF | 5 V output filtering |
| C7 | Capacitor | 10 µF | Output filtering |
| C8 | Capacitor | 1 µF | Output filtering |
| C9–C12 | Capacitors | As shown in schematic | Current-control filtering |
| J1 | Connector | 3-pin | Input and 12 V control |
| J2 | Connector | 3-pin | Input and 5 V control |

**Note:** Verify the complete BOM and exact resistor/capacitor values against the original KiCad schematic before manufacturing.

## 8. Interface Specification

| Connector / Signal | Function |
|---|---|
| J1 VIN | Input supply for the 12 V channel |
| J1 GND | Ground |
| J1 CTRL_12V | 12 V channel control connection |
| J2 VIN_12 | Input supply for the 5 V channel |
| J2 GND | Ground |
| J2 CTRL_5V | 5 V channel control connection |
| 12V_UNLIM | 12 V converter output before current limiting |
| 5V_UNLIM | 5 V converter output before current limiting |

The two channels are independently arranged in the schematic and have separate current-control sections.

## 9. Power-Supply Architecture

### 12 V Boost Converter

The first converter uses an MC34063A switching regulator.

Its major components include:

- 330 µH inductor.
- Schottky switching diode.
- Feedback resistor network.
- Output capacitors.

The switching regulator controls energy transfer through the inductor and switching circuit to generate the boosted output.

### 5 V Boost Converter

The second converter follows a similar switching architecture with its own MC34063A, 330 µH inductor, Schottky diode and feedback network.

### Power Architecture

**Input Supply → Switching Converter → Boosted DC Output → Current Limiting → Controlled Output**

The two channels have individual conversion and current-control sections.

## 10. Current-Limiting Architecture

The board incorporates two LM317L-based current-limiting circuits.

### 12 V Current-Limiting Section

The 12 V converter output is connected to an LM317L-based current-control section.

The circuit contains external resistors and capacitors to establish its current-control and filtering arrangement.

### 5 V Current-Limiting Section

The 5 V channel contains a separate LM317L-based current-control circuit.

This arrangement allows the two output channels to have individual current-control settings.

**Engineering consideration:** The current-limit values must be calculated using the actual resistor connections and LM317L operating conditions. Thermal dissipation and regulator voltage headroom must also be checked.

## 11. Switching Converter Operation

The MC34063A is a switching regulator IC used to implement DC-DC conversion.

The boost-converter operation involves two main stages:

1. **Energy storage:** The switching element allows current to build through the inductor, storing magnetic energy.
2. **Energy transfer:** When the switching element turns off, the inductor releases its stored energy through the diode to the output capacitor and load.

The feedback network monitors the output and controls switching operation to maintain the required output voltage within the converter's operating limits.

## 12. PCB Design Features

The PCB schematic is organized into the following functional blocks:

- 12 V step-up switching regulator.
- 5 V step-up switching regulator.
- 12 V current-limiting circuit.
- 5 V current-limiting circuit.
- Input power connectors.
- Control signal connectors.
- Switching inductors.
- Output filtering capacitors.
- Switching diodes.
- Feedback resistor networks.

The separate functional sections make the power-conversion architecture easier to understand and maintain.

## 13. PCB Routing Strategy

| Design Area | Routing Consideration |
|---|---|
| Input Power | Adequate copper width |
| Switching ICs | Compact switching-loop routing |
| Inductors | Short, high-current connections |
| Schottky Diodes | Close placement to switching circuitry |
| Output Capacitors | Close to output power paths |
| Feedback Network | Away from noisy switching nodes |
| Ground | Low-impedance return paths |
| Current Limiting | Appropriate copper width |
| Connectors | Accessible placement |
| Thermal Management | Adequate copper and thermal clearance |

## 14. Important PCB Design Parameters

| Parameter | Design Requirement |
|---|---|
| PCB Category | Power Electronics |
| Converter Architecture | Dual Boost |
| Main Switching IC | MC34063A |
| Current Control IC | LM317L |
| Output Channels | 2 |
| Output Voltages | 12 V and 5 V nominal |
| Inductor Value | 330 µH each |
| Diode Type | Schottky |
| Power Routing | High-current-aware layout |
| Feedback Routing | Noise-sensitive signal separation |
| Ground Strategy | Low-impedance return |
| Footprint Verification | Required |
| DRC | Required |
| 3D Verification | Required |
| Manufacturing Verification | Required |

## 15. Design Complexity

| Subsystem | Complexity |
|---|---|
| MC34063A Integration | Medium |
| Boost Converter Design | Medium–High |
| Inductor Selection | Medium |
| Feedback Network | Medium |
| Current-Limiting Circuits | Medium–High |
| Power Routing | High |
| Switching Noise Management | High |
| Thermal Considerations | High |
| PCB Layout | Medium–High |
| Complete Power Electronics Integration | High |

## 16. Advantages

1. **Dual Output:** Provides separate nominal 12 V and 5 V converter channels.
2. **Independent Conversion:** Each channel has its own switching regulator.
3. **Current Control:** Separate current-limiting sections are incorporated.
4. **Compact Integration:** Multiple power electronics functions are integrated into one PCB.
5. **Switching Conversion:** Uses MC34063A-based converter architecture.
6. **Output Filtering:** Capacitors support output-voltage stabilization.
7. **Expandable:** The architecture can be adapted for additional power requirements.
8. **Educational Value:** Demonstrates practical switching regulator and current-control circuit design.

## 17. Suggested Future Enhancements

| Enhancement | Benefit |
|---|---|
| Input Reverse-Polarity Protection | Improved input safety |
| Input Overvoltage Protection | Better supply protection |
| Output Overvoltage Protection | Improved load safety |
| Thermal Monitoring | Temperature awareness |
| Power Status LEDs | Easier monitoring |
| Output Test Points | Convenient voltage measurement |
| Current Measurement Points | Easier current verification |
| Improved Switching Layout | Reduced switching noise |
| Heat Dissipation Improvements | Better thermal performance |
| Efficiency Measurement | Quantitative performance evaluation |

## 18. Project Deliverables

| Deliverable | Description |
|---|---|
| Schematic | Complete dual-output converter circuit |
| PCB Layout | Power electronics PCB |
| Project Files | KiCad/eSim project |
| BOM | Component list |
| Schematic Images | Circuit documentation |
| PCB Images | Board layout |
| 3D Images | Final PCB visualization |
| DRC Report | Design-rule verification |
| Testing Report | Output voltage and current measurements |
| README | Technical project documentation |

## 19. Proposed Applications

- Embedded-system power supplies.
- DC power distribution systems.
- Electronic prototyping.
- Robotics power subsystems.
- Custom voltage conversion boards.
- Laboratory power electronics experiments.
- Educational DC-DC converter development.
- Multi-voltage electronic systems.

## 20. Conclusion

The Dual-Output DC-DC Boost Converter and Current Protection Board is a custom power electronics PCB that integrates two independent switching boost-converter channels with separate current-limiting circuits.

The design combines MC34063A switching regulator circuitry, inductors, Schottky diodes, feedback networks, output filtering capacitors and LM317L-based current regulation.

This project demonstrates practical knowledge of DC-DC conversion, switching regulator architecture, current control, power routing and PCB development.

It provides a useful platform for studying and implementing multi-output power conversion systems while demonstrating the complete PCB design workflow using KiCad/eSim.

---

## Design Documentation

### Dual-Output DC-DC Boost Converter Schematic

![Dual-Output DC-DC Boost Converter Schematic](images/Dual_Output_DC-DC_Boost_Converter_Schematic.webp)

*The schematic contains the 12 V boost converter, 5 V boost converter and their individual current-limiting sections.*

## Repository Structure

```text
Dual-Output_DC-DC_Boost_Converter_and_Current_Protection/
│
├── README.md
├── Schematic/
│   └── Dual_Output_DC-DC_Boost_Converter.kicad_sch
│
├── PCB/
│   └── Dual_Output_DC-DC_Boost_Converter.kicad_pcb
│
├── images/
│   └── Dual_Output_DC-DC_Boost_Converter_Schematic.webp
│
├── 3D_Views/
│   └── PCB_3D_Render.webp
│
└── BOM/
    └── Bill_of_Materials.csv
```

*Adjust the example filenames and folders to match your actual project.*

**Designed by:** Kadarkarai V  
**Institution:** Chennai Institute of Technology  
**Project Category:** Power Electronics / PCB Design  
**Design Platform:** KiCad / eSim
