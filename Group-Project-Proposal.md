*** I will be pursuing this group project alone

**PIVOT**  
**TO ADD VALUE TO THIS PROJECT, FOUR TACTILE PUSHBUTTONS WERE ADDED TO CREATE AN INTERACTIVE MENU FOR THE USER TO CONFIGURE ALARM PARAMETERS. THE CO2 SENSOR WAS REDUNDANT OF EFFORTS ON THE OTHER TWO SENSORS, DID NOT ADD VALUE, AND WAS DELETED.**

Abstract
- This is a Humanitarian engineering focused project.
- It is intended to assist low socioeconomic public schools monitor IAQ (Indoor Air Quality) conditions to help students do better while in class (particularly in test taking conditions).
- A small monitoring station will sense IAQ variables (likely temperature, humidity, CO2) for out of tolerance conditions.
- The same monitoring station will transmit signals to a receiver when variables are out of tolerance for corrective action.
- The receiver will alert an operator of an alarm condition via sound and LCD output.
- Goal is to develop a concise programming template that focuses on the most common attributes of air handling systems for repeatable success through a wide range of conditions that may be encountered.
- Use low cost commercially available equipment and implementation means as funding and budgeting are always a concern in public education.


Requirements Name: Mobile IAQ Station.

Purpose: To successfully integrate an OSEPP combination temperature and humidity sensor and MG-811 CO2 sensor an Arduino board which will wirelessly transmit signals to another Arduino board equipped with a speaker and LCD.

Inputs: Temp, humidity and CO2 sensor data to the transmitter Arduino, wireless signal received by the receiver Arduino.

Outputs: Piezo speaker and LCD output from the receiver Arduino, wireless signal from the transmitter Arduino.

Functions: Mobile IAQ station to transmit signals to the receiver Arduino to alert the operator of a dangerous condition.

Performance: To sense Air Quality changes rapidly for downstream sequencing purposes, polling rate desired is 5 seconds or better.

Manufacturing Cost: Not including labor the material is going to cost approximately $150 US.

Power: In terms of running power, 9VDC supply power to the Arduino board, and both the LCD and the combination sensor chip use board-supplied 5VDC. In terms of processing power, the Arduino Uno has an 8-Bit processor and operates at a frequency of 16 Mhz. 

Physical Size/Weight: Both the transmitter and receiver assemblies themselves occupy a small footprint, no more than that of a single circuit array board.