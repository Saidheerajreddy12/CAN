# CAN Based Automotive Dashboard

## Project Description

The objective of this project is to implement a CAN (Controller Area Network) based Automotive Dashboard using the PIC18F4580 microcontroller. In modern automobiles, multiple Electronic Control Units (ECUs) communicate with each other through the CAN protocol for reliable and real-time data exchange.

This project simulates an automotive communication network where different ECUs monitor vehicle parameters such as Speed, Gear Position, RPM and Indicator Status, and transmit the information over the CAN bus to a Dashboard ECU for display.

---

## Objectives

- To understand CAN protocol communication.
- To implement communication between multiple ECUs.
- To monitor vehicle parameters in real time.
- To design a distributed automotive embedded system.
- To display vehicle information on a dashboard unit.

---

## System Architecture

### ECU1 - Vehicle Speed & Gear Monitoring Unit

Responsibilities:

- Read vehicle speed.
- Read gear position.
- Transmit speed information through CAN.
- Transmit gear information through CAN.

---

### ECU2 - RPM & Indicator Control Unit

Responsibilities:

- Read RPM using ADC.
- Monitor indicator switch status.
- Control Left Indicator.
- Control Right Indicator.
- Control Hazard Indicator.
- Transmit RPM information through CAN.
- Transmit indicator status through CAN.

---

### ECU3 - Dashboard Unit

Responsibilities:

- Receive CAN messages from ECU1 and ECU2.
- Decode CAN messages.
- Display Speed.
- Display Gear Position.
- Display RPM.
- Display Indicator Status.

---

## Features

- CAN Bus Communication
- Multi ECU Architecture
- Speed Monitoring
- Gear Position Monitoring
- RPM Monitoring
- Indicator Control
- Dashboard Display
- Real-Time Data Exchange
- Message Based Communication
- Reliable Automotive Communication

---

## CAN Message IDs

| Parameter | Message ID |
|------------|------------|
| Speed | 0x10 |
| Gear | 0x20 |
| RPM | 0x30 |
| Engine Temperature | 0x40 |
| Indicator Status | 0x50 |

---

## Hardware Requirements

- PIC18F4580 Microcontroller
- CAN Transceiver Module
- CLCD Display
- Potentiometer
- Digital Keypad
- UART Interface
- Power Supply Circuit

---

## Software Requirements

- MPLAB X IDE
- XC8 Compiler
- Embedded C
- CAN Communication Library

---

## Modules Implemented

### ADC Module

Used for:

- RPM Sensor Reading
- Analog Signal Acquisition

### CAN Module

Used for:

- CAN Initialization
- Message Transmission
- Message Reception
- Message ID Handling

### Digital Keypad Module

Used for:

- Left Indicator
- Right Indicator
- Hazard Indicator
- Indicator OFF Control

### UART Module

Used for:

- Serial Communication
- Debugging

### Dashboard Module

Used for:

- Receiving CAN Messages
- Displaying Vehicle Parameters

---

## Working Principle

### Step 1

ECU1 continuously reads vehicle speed and gear position and transmits the information over CAN.

### Step 2

ECU2 continuously reads RPM values using ADC and monitors indicator switches. The collected information is transmitted through CAN.

### Step 3

ECU3 receives all CAN messages and updates the dashboard display in real time.

### Step 4

The dashboard continuously reflects the latest vehicle status received from the CAN network.

---

## Project Structure

```text
CAN-Based-Automotive-Dashboard
│
├── ECU1.X
│   ├── main.c
│   ├── adc.c
│   ├── can.c
│   ├── uart.c
│   └── sensor modules
│
├── ECU2.X
│   ├── main.c
│   ├── adc.c
│   ├── dkp.c
│   ├── can.c
│   ├── uart.c
│   └── ecu2_sensor.c
│
├── ECU3.X
│   ├── main.c
│   ├── can.c
│   ├── clcd.c
│   ├── message_handler.c
│   └── uart.c
│
└── Common Files
    ├── msg_id.h
    ├── can.h
    ├── adc.h
    ├── uart.h
    └── other header files
```

---

## Learning Outcomes

- CAN Protocol Implementation
- Automotive ECU Communication
- Embedded C Programming
- ADC Interfacing
- Digital Keypad Interfacing
- UART Communication
- Real-Time Embedded Systems
- Multi-Node Communication
- Automotive Network Architecture

---

## Applications

- Automotive Dashboard Systems
- Vehicle Monitoring Systems
- Automotive Control Units
- Industrial CAN Networks
- Embedded Communication Systems

---

## Future Enhancements

- Engine Temperature Monitoring
- Fuel Level Monitoring
- OBD-II Diagnostics
- Data Logging
- GPS Tracking
- Vehicle Black Box Integration
- Touchscreen Dashboard

---

## Conclusion

The CAN Based Automotive Dashboard successfully demonstrates communication between multiple ECUs using the CAN protocol. The project provides hands-on experience in automotive embedded systems, CAN networking, sensor interfacing, and real-time data monitoring, closely resembling communication architectures used in modern vehicles.
