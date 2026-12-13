# bluetooth-enviromental-sensor
### 4-Layer PCB Design | STM32WBA23

![PCB Top](Images/PCB_TOP.jpg)

## Project Overview

A custom-designed Bluetooth environmental monitoring device based on the STM32WBA23 microcontroller and Sensirion SHT40 temperature and humidity sensor.

The project covers the hardware development process, including component selection, schematic design, PCB layout, power management, RF design considerations, and preparation of manufacturing documentation.

The PCB was designed in **Altium Designer** as a four-layer board.

## Hardware Architecture

![PCB Schematic](Images/PCB_SCHEMATIC.jpg)

| Component | Description |
|---|---|
| STM32WBA23CEU6 | Main microcontroller with Bluetooth Low Energy |
| Sensirion SHT40 | Temperature and relative humidity sensor |
| MP2665 | Single-cell Li-Ion battery charger with power-path management |
| MAX1595 | 3.3 V voltage regulator |
| 2.4 GHz chip antenna | Wireless communication |
| USB Type-C | USB charging connection |

## PCB Design

**2D PCB Layout**

![PCB 2D](Images/PCB_2D.jpg)

**Bottom Layer — 3D View**

![PCB Bottom](Images/PCB_BOTTOM.jpg)

- 4-layer PCB stackup
- Component placement and routing
- Dedicated internal GND plane
- Power distribution and decoupling
- RF antenna interface and matching network

## Manufacturing Documentation

The project includes:

- Schematic PDF
- PCB layout
- 3D PCB models (Top and Bottom)
- Bill of Materials (BOM)
- Pick and Place files
- Assembly Drawing
- Fabrication Drawing
- Gerber X2 manufacturing files
- NC Drill files

## Project Status

Hardware design and PCB layout completed.

The project has been prepared for manufacturing. Physical assembly, electrical validation, and wireless performance testing remain separate verification stages.

## Author

Yan Korzun  
Warsaw University of Technology

**Focus:** PCB Design | Hardware Engineering | Embedded Systems
