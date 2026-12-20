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
| Switching Diodes |
