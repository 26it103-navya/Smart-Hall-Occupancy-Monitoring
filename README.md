Smart Hall Occupancy Monitoring System Using ESP32
Project Overview
The Smart Hall Occupancy Monitoring System is an IoT-based project designed to count the number of people entering and leaving a hall.

It uses infrared (IR) sensors to detect people and an ESP32 microcontroller to calculate the current occupancy. The number of people inside the hall is displayed on a 16×2 LCD display.
Objectives
- Monitor the number of people inside a hall.
- Detect entry and exit movements.
- Display real-time occupancy.
- Help prevent overcrowding.
- Improve hall occupancy management.
Hardware Components
- ESP32 Development Board
- IR Sensors (Entry and Exit)
- 16×2 LCD Display with I2C
- Jumper Wires
- USB Cable
Software Used
- Arduino IDE
- Embedded C/C++ (Arduino programming)
Working Principle
1. The entry IR sensor detects a person entering the hall.
2. The ESP32 increases the people count.
3. The exit IR sensor detects a person leaving.
4. The ESP32 decreases the people count.
5. The LCD displays the updated occupancy.
Applications
- College seminar halls
- Conference rooms
- Libraries
- Auditoriums
- Event halls
Project Outcome
A prototype system that monitors hall occupancy using ESP32, IR sensors and an LCD display.
