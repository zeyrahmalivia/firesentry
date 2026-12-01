# FIRESENTRY

IoT-Based Early Fire Detection System

## Project Overview
FIRESENTRY is an embedded IoT system designed to detect potential fire hazards through real-time monitoring of flame, smoke, gas, and environmental temperature.

The system integrates multiple sensors with sensor fusion and automated audio-visual alerts to support early fire detection and remote monitoring.

## Key Features
- Multi-sensor integration
- Real-time environmental monitoring
- Sensor fusion and threshold-based detection
- Hardware interrupt for flame detection
- Multi-level emergency alerts
- OLED-based local monitoring
- Audio-visual warning system
- Remote monitoring and Telegram notifications

## Technologies Used
| Technology | Purpose |
|---|---|
| ESP32 | Embedded processing |
| Flame IR Sensor | Flame detection |
| MQ-2 | Smoke and gas detection |
| DS18B20 | Temperature monitoring |
| C++ | Embedded programming |
| Arduino IDE | Firmware development |
| MQTT | IoT communication |
| Telegram Bot API | Remote notifications |
| I2C | OLED communication |
| OneWire | Temperature sensor communication |
| ADC | Analog sensor acquisition |

## System Workflow
1. Sensors collect environmental data.
2. ESP32 processes digital and analog sensor readings.
3. Sensor fusion evaluates potential fire hazards.
4. The system determines the current safety level.
5. LEDs, buzzer, and OLED provide local alerts.
6. IoT communication supports remote monitoring and notifications.

## Safety Levels
| Status | Description |
|---|---|
| SAFE | Normal environmental conditions |
| ALERT | Potential fire hazard detected |
| DANGER | Critical fire hazard detected |

## Project Scope
- Embedded hardware and software integration
- Sensor data acquisition and processing
- IoT communication
- System reliability and functional testing

## Documentation
[View Project Report](FIRESENTRY.pdf)
