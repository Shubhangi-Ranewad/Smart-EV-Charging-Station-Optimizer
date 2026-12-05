# Edge AI Based Smart EV Charging Station Optimizer

## Project Overview
The Edge AI Based Smart EV Charging Station Optimizer is an IoT-based project developed to monitor and optimize EV charging operations using ESP32, MQTT, and ThingsBoard.

The system focuses on real-time monitoring, charging demand prediction, load management, and smart energy utilization through Edge AI and IoT technologies.

## Project Type
IoT Internship Project

## Objectives
- Monitor multiple EV charging bays.
- Measure voltage, current, and temperature.
- Calculate power and energy consumption.
- Predict charging demand using Edge AI.
- Optimize charging load across multiple bays.
- Monitor real-time charging data using ThingsBoard.

## Technologies Used
- Embedded C/C++
- ESP32
- MQTT Protocol
- ThingsBoard IoT Platform
- Python
- PlatformIO
- Wokwi Simulator

## Hardware Components
- ESP32 DevKit
- DHT22 Temperature Sensor
- Relay Module
- Potentiometers
- Push Buttons
- LEDs

## System Architecture
The system follows a three-layer architecture:

1. **Edge Layer:** ESP32 reads sensor data, performs local processing, and executes charging control logic.
2. **Communication Layer:** MQTT transfers telemetry and control messages.
3. **Cloud Layer:** ThingsBoard provides real-time monitoring, dashboards, data visualization, and device management.

## Key Features
- Multi-bay EV charging monitoring.
- Real-time sensor data acquisition.
- Voltage, current, power, and energy calculation.
- Edge AI-based demand prediction.
- Smart charging allocation and load management.
- MQTT-based communication.
- ThingsBoard dashboard integration.

## Communication Protocol
MQTT (Message Queuing Telemetry Transport) is used for communication between ESP32 and ThingsBoard.

## Software Tools
- Visual Studio Code
- PlatformIO
- Wokwi
- ThingsBoard
- Python

## Project Implementation
The project is developed and tested using ESP32 simulation and IoT cloud integration.

Sensor readings and charging parameters are monitored through ThingsBoard using MQTT communication.

## Applications
- Smart EV Charging Stations
- Smart Energy Management
- IoT-based Monitoring Systems
- Intelligent Load Management


