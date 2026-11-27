# IoT-Based Temperature and Air Quality Monitoring System Using LPC2129

** Project Overview**
This project presents an IoT-based environmental monitoring system developed using the **LPC2129 ARM7 microcontroller**. The system monitors environmental temperature and air quality using the LM35 temperature sensor and MQ-135 gas sensor.
The LPC2129 acquires analog sensor signals through its inbuilt ADC, processes the readings and displays the measured values on a 16×2 LCD. An ESP-01 (ESP8266) Wi-Fi module provides wireless connectivity through UART communication, enabling sensor data transmission to the ThingSpeak IoT cloud platform for remote monitoring.
The project demonstrates the integration of embedded C programming, microcontroller peripherals, sensor interfacing and IoT communication.

**Objectives**
 Monitor environmental temperature in real time.
 Detect changes in surrounding air quality.
 Interface analog sensors with the LPC2129 ADC.
 Display sensor readings through an LCD.
 Establish Wi-Fi connectivity using the ESP-01 module.
 Transmit sensor information to the ThingSpeak cloud platform.
 Develop a modular and maintainable Embedded C application.

**Key Features**
 **Temperature Monitoring:** Measures ambient temperature using the LM35 sensor.
 **Air Quality Monitoring:** Detects changes in air quality using the MQ-135 sensor.
 **ADC Interfacing:** Acquires analog sensor signals using the LPC2129's 10-bit ADC.
 **LCD Display:** Displays sensor readings and communication status.
 **UART Communication:** Interfaces the ESP-01 Wi-Fi module through UART0.
 **Wi-Fi Connectivity:** Connects the embedded system to a wireless network.
 **Cloud Integration:** Uploads sensor readings to ThingSpeak for remote monitoring.
 **Modular Programming:** Organizes peripheral functions into separate header files.

**Hardware Components**
| Component | Purpose |
| LPC2129 ARM7 Development Board | Main processing unit |
| LM35 Temperature Sensor | Temperature measurement |
| MQ-135 Gas Sensor | Air quality monitoring |
| ESP-01 (ESP8266) | Wi-Fi communication |
| 16×2 LCD | Local data display |
| Power Supply | Provides required operating voltages |

** Software and Technologies**
| Technology | Application |
| Embedded C | Firmware development |
| Keil µVision 4 | Code development and compilation |
| LPC2129 ARM7 | Microcontroller platform |
| ADC | Analog sensor data acquisition |
| UART0 | Serial communication with ESP-01 |
| AT Commands | ESP-01 configuration and control |
| ThingSpeak | IoT cloud data visualization |

**Block Diagram**

![image alt](https://github.com/npmrstark/An-IoT-Based-Real-Time-Environment-Monitoring-system-Using-Thingspeak-Cloud/blob/b7cd857599289afc7bdc59c0e069af5f5620b0dc/Screenshot%202026-11-27%20235918.png)

**System Architecture**
The system follows the data acquisition, processing and wireless transmission approach.
1. The LM35 measures the surrounding temperature.
2. The MQ-135 responds to gases and changes in air quality.
3. The LPC2129 acquires analog signals through its ADC.
4. The microcontroller processes the sensor readings.
5. The LCD displays the measured values.
6. The ESP-01 receives communication commands through UART0.
7. Sensor data is transmitted over Wi-Fi to the ThingSpeak platform.
8. The uploaded data can be monitored remotely through the cloud dashboard.


** Communication Interfaces**
| Interface | Purpose |
| ADC | Sensor interfacing with LPC2129 |
| UART0 | LPC2129 to ESP-01 communication |
| Wi-Fi | Wireless network connectivity |
| HTTP | Sensor data transmission to ThingSpeak |


**Expected Output**
The system displays environmental readings locally through the LCD and uploads sensor data to the ThingSpeak dashboard.
Example LCD output:
TEMP: 32 C
AIR: GOOD

**IoT Cloud Monitoring**
ThingSpeak is used as the cloud platform to receive and visualize sensor data.
Example channel configuration:
| Field | Data |
| Field 1 | Temperature |
| Field 2 | Air Quality Sensor Reading |
The cloud dashboard enables remote visualization of uploaded sensor data.

** Power and Interfacing Considerations**
 The ESP-01 requires a stable 3.3V supply capable of handling Wi-Fi current peaks.
 Ensure common ground between the microcontroller, sensors and Wi-Fi module.
 Ensure that analog input voltages do not exceed the LPC2129 ADC input limits.
 The MQ-135 heater requires a suitable supply according to the sensor module specifications.
 Use appropriate voltage-level conversion wherever required.



Author
N.PONVEL 
BE (Electronics and Communication Engineering)
**Areas of Interest:** Embedded Systems | Firmware Development | ARM7 | IoT

