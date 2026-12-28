# Smart-Healthcare-monitoring-and-emergency-assistance-system

## Project Overview

The Real-Time Health Monitoring System is an embedded systems project developed using the LPC2129 ARM7 microcontroller. The system monitors important health parameters such as blood oxygen saturation (SpO2) and body temperature using interfaced sensors.

The MAX30102 sensor is used to acquire red and infrared light readings for SpO2 estimation through I2C communication. The temperature sensor is interfaced with the microcontroller through its ADC channel to measure temperature.

The system also uses a Real-Time Clock (RTC) to display the current date and time. The LPC2129 microcontroller processes sensor readings using Embedded C programming and transmits the monitored information through UART serial communication.

The project demonstrates real-time health parameter monitoring, sensor interfacing, I2C communication, ADC-based data acquisition, RTC interfacing, and UART communication for embedded healthcare applications.

## Components Used

- LPC2129 ARM7 Microcontroller
- LPC2129 Development Board
- MAX30102 Pulse Oximeter Sensor
- Temperature Sensor
- Real-Time Clock (RTC)
- I2C Communication Interface
- ADC Interface
- UART Serial Communication Interface
- USB-to-UART Converter
- Power Supply
- Connecting Wires

## Software Used

- Embedded C
- Keil µVision IDE
- Flash Magic
- UART Serial Terminal

## Build and Run

### Embedded System (LPC2129)

1. Open the project in Keil µVision.
2. Select the LPC2129 ARM7 microcontroller.
3. Add the required source files, including main.c, i2c.c, uart.c, max.c, spo2.c, rtc.c, adc.c, and temp.c.
4. Configure the ADC channel for temperature sensor data acquisition.
5. Initialize I2C communication for the MAX30102 sensor.
6. Configure the MAX30102 sensor to acquire red and infrared readings.
7. Initialize the RTC for date and time monitoring.
8. Configure UART communication with a baud rate of 9600.
9. Build the project and generate the HEX file.
10. Program the LPC2129 microcontroller using Flash Magic.
11. Connect the MAX30102 sensor and temperature sensor to the development board.
12. Test sensor readings and verify the UART output.

### Keil System

1. Connect the LPC2129 development board to the PC using UART serial communication.
2. Open the serial terminal.
3. Select the appropriate COM port.
4. Configure the baud rate to 9600.
5. Monitor the SpO2 values received from the MAX30102 sensor.
6. Observe temperature readings acquired through the ADC.
7. Verify the date and time displayed using the RTC.
8. Check the continuous monitoring of health parameters.

## Features

- Real-time health parameter monitoring.
- Blood oxygen saturation (SpO2) estimation.
- Temperature measurement using an ADC-based sensor.
- MAX30102 sensor interfacing.
- I2C-based sensor communication.
- Red and infrared signal processing.
- RTC-based date and time monitoring.
- UART-based serial data monitoring.
- Sensor data averaging for temperature measurement.
- Modular Embedded C driver development.
- Continuous monitoring of sensor readings.

## Project Objective

The main objective of this project is to develop a Real-Time Health Monitoring System using the LPC2129 ARM7 microcontroller.

The system monitors important health parameters such as blood oxygen saturation (SpO2) and temperature using interfaced sensors. It processes sensor data through Embedded C programming and displays the monitored values along with the current date and time using UART serial communication.

The project aims to demonstrate real-time sensor data acquisition, health parameter monitoring, microcontroller interfacing, I2C communication, ADC operation, RTC functionality, and UART communication in embedded healthcare applications.
