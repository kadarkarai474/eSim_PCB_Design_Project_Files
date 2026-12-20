# Smart Four Wheel Controller – ESP32-Based Robotic Control Board

## 1. Project Title

**Smart Four Wheel Controller – ESP32-Based Robotic Control Board**

## 2. Project Abstract

The Smart Four Wheel Controller is a custom-designed embedded control PCB developed for a four-wheel robotic vehicle using the ESP32 development platform.

The system integrates an ESP32 microcontroller, L298N dual H-bridge motor driver, HC-SR04 ultrasonic distance sensor, MPU6050 motion sensor, SSD1306 OLED display, buzzer alert circuit and LED indicators.

The ESP32 acts as the central processing unit and controls the motor driver through digital control signals. The ultrasonic sensor provides distance measurement, while the MPU6050 provides motion and orientation-related data through the I2C communication interface.

An OLED display is incorporated to provide visual information, and a buzzer provides audible alerts. The power section includes a 12 V input arrangement with a switching regulator to generate a 5 V supply for the supporting electronics.

The project demonstrates practical robotic control hardware integration, motor interfacing, sensor communication, power conversion and custom PCB development using KiCad/eSim.

## 3. Problem Statement

Four-wheel robotic vehicles require coordinated motor control, environmental sensing and reliable power distribution.

Using separate development modules and connecting them through external wiring can increase circuit complexity, occupy additional space and make hardware integration more difficult.

This project addresses these requirements by integrating the main motor-control, sensing, display, alert and power circuits into a single custom PCB.

The ESP32 provides the processing and wireless connectivity platform for developing intelligent robotic control applications.

## 4. Main Objectives

1. Design a custom ESP32-based four-wheel robotic controller PCB.
2. Integrate an L298N motor driver.
3. Provide control connections for four DC motor outputs.
4. Integrate an HC-SR04 ultrasonic distance sensor.
5. Include an MPU6050 motion sensor.
6. Provide an SSD1306 OLED display interface.
7. Integrate a buzzer-based alert circuit.
8. Include LED status indicators.
9. Implement a 12 V input power section.
10. Generate a 5 V supply using an LM2596S-5 switching regulator.
11. Provide motor and peripheral connectors.
12. Develop the complete schematic and PCB layout using KiCad/eSim.

## 5. Functional Block Description

### Overall Architecture

**12 V Input → Power Regulation → ESP32 and Supporting Circuits**

**ESP32 → Motor Driver → Four-Wheel Motor System**

**Sensors → ESP32 → OLED Display / Buzzer / Control Outputs**

### Main Functional Blocks

**1. Microcontroller**

The ESP32 development module acts as the central controller. It processes sensor information and generates motor-control signals.

**2. Motor Driver**

The L298N dual H-bridge motor driver controls the direction and speed of connected DC motors using suitable input and enable signals.

**3. Ultrasonic Sensor**

The HC-SR04 measures the distance between the robot and nearby objects using ultrasonic transmission and echo detection.

**4. Motion Sensor**

The MPU6050 provides accelerometer and gyroscope measurements through the I2C interface.

**5. OLED Display**

The SSD1306 OLED module provides visual information such as sensor readings and robot status.

**6. Buzzer**

A transistor-based buzzer driver provides audible alerts.

**7. Power Supply**

An LM2596S-5-based switching regulator is included to generate the 5 V supply from the 12 V input.

## 6. Key Design Parameters

| Parameter | Design |
|---|---|
| Project Name | Smart Four Wheel Controller |
| Main Controller | ESP32 DevKitC-32E |
| Controller Architecture | 32-bit |
| Wireless Connectivity | Wi-Fi and Bluetooth |
| Motor Driver | L298N |
| Motor Outputs | Four motor connections |
| Distance Sensor | HC-SR04 |
| Motion Sensor | MPU6050 |
| Display | SSD1306 OLED |
| Communication | I2C |
| Buzzer | Transistor-driven buzzer |
| Power Input | 12 V DC |
| Switching Regulator | LM2596S-5 |
| Regulated Supply | 5 V |
| Protection | Input fuse |
| Motor Connectors | Four output terminals |
| PCB Design Platform | KiCad / eSim |

## 7. Major Components

| Reference | Component | Part / Value | Function |
|---|---|---|---|
| U1 | Microcontroller | ESP32-DEVKITC-32E | Main controller |
| U2 | Motor Driver | L298N | DC motor direction and speed control |
| U3 | Switching Regulator | LM2596S-5 | 12 V to 5 V conversion |
| U4 | Ultrasonic Sensor | HC-SR04 | Distance measurement |
| U5 | Motion Sensor | MPU6050 | Accelerometer and gyroscope |
| OLED1 | Display | SSD1306 | Visual information |
| Q1 | NPN Transistor | 2N2222 | Buzzer switching |
| BZ1 | Buzzer | As shown in schematic | Audible indication |
| J1 | Power Connector | 2-pin | 12 V input |
| J2 | Motor Connector | 4-pin | Motor output connections |
| F1 | Fuse | 5 A, schematic-labelled | Input protection |
| SW1 | Switch | ON/OFF | Main power switching |
| D1–D4 | LEDs | As shown in schematic | Status indication |
| L1 | Inductor | As shown in schematic | Buck-converter energy storage |
| D1 (power section) | Diode | 1N5822 | Converter circuit |
| C3, C4 | Capacitors | As shown in schematic | Input filtering |
| C5, C6 | Capacitors | As shown in schematic | Output filtering |
| TP1–TP3 | Test Points | 5 V, 3.3 V, GND | Voltage measurement |

**Note:** Reference designators may repeat across schematic sections. Verify the complete BOM and actual component values against the KiCad schematic before manufacturing.

## 8. Interface Specification

| Interface | Connected Component | Purpose |
|---|---|---|
| GPIO | ESP32 | General-purpose control |
| Digital Output | L298N | Motor direction control |
| PWM | L298N enable inputs | Motor speed control |
| TRIG | HC-SR04 | Ultrasonic trigger |
| ECHO | HC-SR04 | Ultrasonic echo |
| SDA | MPU6050 | I2C data |
| SCL | MPU6050 | I2C clock |
| SDA | SSD1306 | OLED data |
| SCL | SSD1306 | OLED clock |
| GPIO | Buzzer circuit | Audible alert control |
| GPIO | LEDs | Status indication |
| Motor Outputs | J2 | Four motor connections |
| Power | J1 | 12 V input |

**Electrical compatibility:** The HC-SR04 echo signal is typically 5 V. The ESP32 GPIO is not 5 V tolerant, so appropriate level shifting or voltage division must be provided. Verify the actual schematic implementation before connecting the sensor.

## 9. Power-Supply Architecture

The power section is designed around a 12 V DC input.

The schematic contains an LM2596S-5 switching regulator to generate a 5 V supply.

### Power Supply Components

- 12 V input connector.
- Main ON/OFF switch.
- Input fuse.
- LM2596S-5 switching regulator.
- Inductor.
- Schottky diode.
- Input and output capacitors.
- Voltage test points.

### Power Architecture

**12 V DC Input → Fuse → ON/OFF Switch → LM2596S-5 → 5 V Supply**

The ESP32 development module and supporting circuits require suitable regulated supply rails.

The 3.3 V rail is provided for compatible ESP32 and sensor circuitry through the board's power arrangement.

### Power Design Considerations

- Verify the 12 V input range.
- Verify motor supply voltage separately from logic supply voltage.
- Ensure the regulator can handle the combined load.
- Check the motor driver's supply and logic requirements.
- Calculate fuse rating based on actual motor stall current and wiring capacity.
- Provide suitable bulk and local decoupling capacitors.
- Check regulator and motor-driver thermal performance.

## 10. Motor Driver Architecture

The L298N dual H-bridge motor driver is used to control the robotic vehicle's DC motors.

It provides two H-bridge channels, allowing two motor groups to be controlled independently.

### Main Functions

1. Forward motor rotation.
2. Reverse motor rotation.
3. Motor stopping.
4. PWM-based speed control.
5. Independent control of the two motor channels.

### Four-Wheel Control Arrangement

The four motors can be arranged as:

- Left-front motor.
- Left-rear motor.
- Right-front motor.
- Right-rear motor.

The two motors on each side can be connected as appropriate to the two driver channels, subject to the driver's current and thermal limits.

### Motor Control Concept

| Left Motor Group | Right Motor Group | Movement |
|---|---|---|
| Forward | Forward | Forward |
| Reverse | Reverse | Reverse |
| Forward | Reverse | Turning |
| Reverse | Forward | Opposite turning |
| Stop | Stop | Stationary |

**Important:** The L298N has two bridge channels, not four independent motor channels. The current capability must be checked against the combined motor load, particularly during startup and stall conditions.

## 11. Sensor Integration

### HC-SR04 Ultrasonic Sensor

The HC-SR04 measures distance using ultrasonic waves.

Its operation consists of:

1. The ESP32 sends a trigger pulse.
2. The sensor transmits an ultrasonic burst.
3. The reflected signal is received.
4. The echo pulse width is measured.
5. Distance is calculated from the measured travel time.

The approximate distance equation is:

Distance = (Echo Time × Speed of Sound) / 2

The sensor supports obstacle-distance measurement for robotic navigation applications.

### MPU6050 Motion Sensor

The MPU6050 combines:

- Three-axis accelerometer.
- Three-axis gyroscope.

It communicates with the ESP32 using I2C.

The sensor can provide motion information for robot orientation estimation, movement monitoring and stability-related applications.

## 12. OLED and Alert System

### SSD1306 OLED Display

The SSD1306 OLED provides a compact visual interface.

It can be used to display:

- Sensor measurements.
- Obstacle-distance information.
- Robot operating status.
- Motion information.
- Control-system messages.

The OLED communicates with the ESP32 through I2C.

### Buzzer Alert Circuit

A 2N2222 NPN transistor is used as a switching element in the buzzer circuit.

The ESP32 controls the transistor through a GPIO signal.

This allows the buzzer to provide audible alerts based on programmed conditions.

### LED Indication

The schematic includes multiple LED indicator circuits for visual status indication.

These can be used to indicate operating or control states according to the firmware implementation.

## 13. PCB Design Features

The PCB schematic is organized into the following functional sections:

- ESP32 microcontroller section.
- L298N motor-driver section.
- 12 V to 5 V switching regulator.
- HC-SR04 ultrasonic sensor interface.
- MPU6050 motion sensor interface.
- SSD1306 OLED interface.
- Buzzer driver circuit.
- LED indication section.
- 12 V input and ON/OFF switch.
- Fuse protection section.
- Motor output connectors.
- Voltage test points.

The functional organization supports easier circuit identification, troubleshooting and maintenance.

## 14. PCB Routing Strategy

| Design Area | Routing Consideration |
|---|---|
| Motor Supply | Wide traces according to motor current |
| Motor Outputs | High-current routing |
| 12 V Input | Adequate copper width |
| 5 V Supply | Proper power distribution |
| 3.3 V Supply | Stable logic supply |
| Ground | Low-impedance return paths |
| PWM Signals | Clean control-signal routing |
| I2C | Short SDA and SCL connections |
| Ultrasonic Signals | Proper GPIO routing |
| Buzzer | Separate switching-current path |
| Decoupling | Close to relevant IC supply pins |
| Test Points | Accessible measurement locations |
| ESP32 Antenna | Maintain module antenna keep-out |

## 15. Important PCB Design Parameters

| Parameter | Design Requirement |
|---|---|
| PCB Category | Robotic Control |
| Main Controller | ESP32 |
| Motor Driver | L298N |
| Motor Outputs | Four motor connections |
| Input Supply | 12 V DC |
| Logic Supply | 5 V and 3.3 V |
| Buck Converter | LM2596S-5 |
| Distance Measurement | HC-SR04 |
| Motion Measurement | MPU6050 |
| Display | SSD1306 OLED |
| Alert | Buzzer |
| Input Protection | Fuse |
| PCB Routing | High-current and signal separation |
| Footprints | Datasheet verification |
| DRC | Design-rule verification |
| 3D Verification | Required |
| Manufacturing | Mechanical and electrical verification |

## 16. Design Complexity

| Subsystem | Complexity |
|---|---|
| ESP32 Integration | Medium |
| L298N Motor Driver | Medium–High |
| Four-Wheel Motor Connections | High |
| DC-DC Power Conversion | Medium–High |
| HC-SR04 Interface | Low–Medium |
| MPU6050 Integration | Medium |
| OLED Interface | Low–Medium |
| Buzzer Driver | Low |
| Protection Circuit | Medium |
| High-Current PCB Routing | High |
| Complete System Integration | High |

## 17. Advantages

1. **Integrated Robotic Controller:** Combines major robotic control circuits on one PCB.
2. **ESP32 Platform:** Provides processing and wireless connectivity.
3. **Four-Wheel Support:** Provides connections for four DC motors.
4. **Obstacle Measurement:** Includes an HC-SR04 ultrasonic sensor interface.
5. **Motion Monitoring:** Includes an MPU6050 motion sensor.
6. **Visual Feedback:** Incorporates an SSD1306 OLED interface.
7. **Audible Alerts:** Provides buzzer-based indication.
8. **Integrated Power Conversion:** Includes a 12 V to 5 V switching regulator.
9. **Protection Arrangement:** Includes input fuse and switching circuitry.
10. **Expandable Design:** Supports additional firmware-controlled robotic functions.

## 18. Suggested Future Enhancements

| Enhancement | Benefit |
|---|---|
| Wheel Encoders | Closed-loop speed measurement |
| PID Motor Control | Improved movement accuracy |
| Battery Voltage Monitoring | Battery-status indication |
| Battery Protection | Improved battery safety |
| Current Measurement | Motor load monitoring |
| Improved Motor Driver | Higher-current motor support |
| Wireless Remote Control | Remote robotic operation |
| Autonomous Navigation | Intelligent movement |
| Sensor Fusion | Improved motion estimation |
| Additional Obstacle Sensors | Better obstacle detection |
| Emergency Stop | Improved operational safety |
| Motor Temperature Monitoring | Better thermal protection |

## 19. Proposed Applications

- Four-wheel robotic vehicles.
- Obstacle-detection robots.
- Wireless-controlled robots.
- Educational robotics platforms.
- Embedded motor-control systems.
- Sensor-based mobile robots.
- Experimental autonomous vehicles.
- Robotics and IoT demonstrations.

## 20. Conclusion

The Smart Four Wheel Controller is an ESP32-based robotic control PCB designed to integrate motor control, obstacle measurement, motion sensing, visual feedback, audible alerts and power conversion.

The design combines an ESP32 development module, L298N motor driver, HC-SR04 ultrasonic sensor, MPU6050 motion sensor, SSD1306 OLED display, buzzer circuit and LM2596S-5 power converter.

The project demonstrates practical knowledge of embedded hardware integration, motor-driver interfacing, sensor communication, switching power conversion and PCB engineering.

It provides a foundation for developing wireless-controlled and sensor-assisted four-wheel robotic systems while demonstrating the complete PCB design workflow using KiCad/eSim.

---

## Design Documentation

### Smart Four Wheel Controller – Complete Schematic

![Smart Four Wheel Controller Schematic](images/Smart_Four_Wheel_Controller_Schematic.webp)

*Complete schematic showing the ESP32 controller, L298N motor driver, HC-SR04 ultrasonic sensor, MPU6050 motion sensor, SSD1306 OLED, buzzer, LED indicators and 12 V power section.*

## Repository Structure

```text
Smart_Four_wheel_controller/
│
├── README.md
│
├── Schematic/
│   └── SMART_FOUR_WHEEL_CONTROLLER.kicad_sch
│
├── PCB/
│   └── SMART_FOUR_WHEEL_CONTROLLER.kicad_pcb
│
├── images/
│   └── Smart_Four_Wheel_Controller_Schematic.webp
│
├── 3D_Views/
│   └── Smart_Four_Wheel_Controller_3D.webp
│
└── BOM/
    └── Bill_of_Materials.csv
```

*Adjust the filenames and folders according to your actual GitHub project structure.*

**Designed by:** Kadarkarai V  
**Institution:** Chennai Institute of Technology  
**Project Category:** Embedded Systems / Robotics / PCB Design  
**Design Platform:** KiCad / eSim
