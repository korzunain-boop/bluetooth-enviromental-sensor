# Sensor with BlueTooth

This repository contains my Altium Designer project for a Bluetooth environmental sensor.

## PCB previews

### 3D top view
![PCB 3D top view](Images/PCB_TOP.jpg)

### 2D PCB layout
![PCB 2D layout](Images/PCB_2D.jpg)

### 3D bottom view
![PCB 3D bottom view](Images/PCB_BOTTOM.jpg)

### Schematic
![Circuit schematic](Images/PCB_SCHEMATIC.jpg)

## Main components

- STM32WBA23CEU6 microcontroller
- Sensirion SHT40 temperature and humidity sensor
- MP2665 battery charger
- MAX1595 power supply IC
- USB Type-C connector
- 2.4 GHz chip antenna with an RF matching network

## PCB design

- 4-layer PCB
- Schematic and PCB layout created in Altium Designer
- Component placement and routing
- Power supply circuitry
- RF antenna connection and matching network

## Project files

- `Sensor with BlueTooth.PrjPcb` — Altium project
- `Sheet.SchDoc` — schematic
- `Layout.PcbDoc` — PCB layout
- `PcbLibrary.PcbLib` — PCB component library
- `SchLIbrary.SchLib` — schematic component library
- `OutJob.OutJob` — output job configuration

## Manufacturing documentation

The repository includes:

- Gerber X2 files
- Bill of Materials (BOM)
- Pick-and-Place file
- Assembly Drawing
- Fabrication Drawing
- Design Rule Check report

The latest included DRC report shows 0 warnings and 0 rule violations.

## Project status

PCB design and manufacturing documentation are prepared. The repository does not include results from physical board fabrication or hardware testing.
