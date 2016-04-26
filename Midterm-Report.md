**Midterm Report**  
02/25/16


**ECE 387 – Embedded System Design - MT**  
Arduino Uno Microcontroller  
OSEPP Combination Temperature/Humidity Sensor Chip Integration  
Parallax Serial Communication 2X16 Liquid Crystal Display (LCD)  
Integration  


**Contents**  
Report Statement  
Requirements  
Specification  
Architecture  
Bill of Material  
Component Design  
System Integration  
References  


**Report Statement**  
This report details the means and methods for integrating an OSEPP Combination Temperature/Humidity Sensor with a Parallax 2X16 Serial LCD hosted by an Arduino Uno Microcontroller;  
-	Requirements: Detailing the requirements of an infrared receiver, to include;
	Name, Purpose, Inputs, Outputs, Functions, Performance, Manufacturing Cost, Power, Physical Size/Weight
-	Specification: Writing the specification for development of an integrated combination temperature and humidity sensor with an auxiliary LCD, which provides a more precise description of the system while not implying specific system architecture but serves as and produces an input to system architecture. This specification may include functional and non-functional elements, and may be executable or in mathematical form of proofs.
-	Architecture: Defining a network and communication architecture that illustrates the major components that go into satisfying the specification. Such hardware components include CPUs and peripherals, while associated software components include major programs and their operations. The architecture will take into account the functional and non-functional specifications.
-	Bill of Material: Detailed bill of material with cost and availability data. This precedes the component design and will be used to reference back to for details beyond specific design components.
-	Component Design: Details the hardware and wiring of the integrated sensor and LCD setup, showing all major devices and associated interconnections.
-	System Integration: Details regarding putting the components together, including resident applicable code and potential testing/bug issues that may occur.


**Requirements**  
Name: Combination Temperature/Humidity Sensor Chip and LCD Integration to an Arduino Uno Microcontroller.  
Purpose: To successfully integrate an OSEPP combination temperature and humidity sensor chip with an Arduino Uno Microcontroller and send the output to a LCD.  
Inputs: Sensor chip data input signal to Arduino.  
Outputs: LCD output from the Arduino.  
Functions: Display controller ambient temperature and humidity readings.  
Performance: To sense Air Quality changes rapidly for downstream sequencing purposes, polling rate desired is 5 seconds or better.  
Manufacturing Cost: Not including labor the material is going to cost approximately $80 US.  
Power: In terms of running power, 9VDC supply power to the Arduino board, and both the LCD and the combination sensor chip use board-supplied 5VDC. In terms of processing power, the Arduino Uno has an 8-Bit processor and operates at a frequency of 16 Mhz.  
Physical Size/Weight: The assembly itself occupies a small footprint, no more than that of a single circuit array board.  


**Specification**  
	This specification is written for development of an integrated OSEPP combination temperature and humidity sensor with an auxiliary Parallax 2 X 16 LCD hosted by an Arduino Uno microcontroller.  
The OSEPP combination sensor chip shall be 100% Arduino compatible, contain 3-pin power and signal (GND/VCC/Sig), utilize 3-5.5VDC power supply, and transmit an absolute minimum of 20 meters in distance with a 5K resistor with greater distances using an appropriately sized resistor.  
The OSEPP combination sensor chip shall utilize a DHT11 sensing element with the following characteristics; 4-pin single row pin package, effective temperature sensing range of 0-50°C (32 to 122°F), effective humidity sensing range of 20-90%RH, temperature sensing accuracy of +/- 2°C, humidity sensing accuracy of +/- 5%RH, a minimum resolution of one measured unit, and minimum sensor response time of six seconds.  
The OSEPP combination sensor chip shall be capable of bidirectional single-bus serial communication with the host microcontroller.  The data shall consist of decimal and integral parts for both temperature and humidity. One complete data transmission shall be 40 bit in length, consisting of five 8 bit messages, those being "8bit integral RH data + 8bit decimal RH data + 8bit integral T data + 8bit decimal T data + 8bit check sum". The host microcontroller shall send a start signal to the combination sensor to allow the 40 bit transmission to occur, continuously and successively repeating the sequence.  
	The Parallax Serial LCD shall be 100% Arduino compatible, contain 3-pin power and signal (GND/VCC/Serial Communication), and utilize 5VDC power supply.  
	The Parallax Serial LCD shall be a 2 line 16 per line display, contain clear 40-pixel character support, provide command-via-serial backlight feature, provide eight user-definable custom characters, contain a built in piezospeaker, and have an adjustable baud rate selector.  
	The Parallax Serial LCD shall communicate with the microcontroller via a baud rate selectable single wire serial communication. The single wire serial communication shall include the following commands in the command set; screen on, screen off, backlight on, backlight off, cursor movements, line feed, form feed, carriage return and play note.  
	The Arduino Uno Microcontroller shall contain an ATmega328 Processor, operate at a 16MHz clock, utilize a 7-12 VDC power supply, utilize 14 configurable digital inputs/outputs, utilize 6 configurable analog inputs/outputs, and have onboard 32KB flash memory. The Microcontroller shall be capable of serial communication via transmit and receive pins integral to the main circuit board. The Microcontroller shall have onboard digital outputs capable of Pulse Width Modulation.  


**Architecture**  
The Arduino Microcontroller will contain three files; the main .ino file, as well as a header file and a cpp file. The Arduino will utilize unidirectional serial communication with the LCD, and bidirectional signaling with the combination sensor.  
![](http://s23.postimg.org/tkkjeznhn/image.png)


**Bill of Material**  
![](http://s14.postimg.org/3va1k2rht/image.png)

All parts appearing on the Bill of Material are available either through Amazon or MicroCenter.  


**Component Design**  
Conceptual Wiring Schematic  
![](http://s13.postimg.org/kkx12v07b/image.png)

Formal Wiring Diagram  
 ![](http://s7.postimg.org/c83ihduln/image.png)

**System Integration**  
This section starts with a video demonstration of the final product for comprehensibility purposes. The content that follows the video demonstrates different aspects of system integration leading to the final product.  
Final Test: Temp and Humidity Sensor with LCD Output ( Video Link here https://youtu.be/5WzdSsYUWKo )  
![](http://s21.postimg.org/m045ptp3r/image.png)

Putting the Components Together: The Physical Board Setup  
![](http://s30.postimg.org/ov8pgp8ip/image.png)

Putting the Components Together: The Software Setup  
![](http://s27.postimg.org/lht41ten7/image.png)
![](http://s15.postimg.org/5g9exyry3/image.png)

Putting the Components Together: The Software Setup  
![](http://s12.postimg.org/a6rhle60t/image.png)

Putting the Components Together: The Software Setup  
![](http://s10.postimg.org/45z6zhgex/image.png)

Preliminary Testing: Validating the Combination Sensor Data  
![](http://s12.postimg.org/q1fkmr9j1/image.png)
 
Testing: Observations and Watch List Items  
Overall the compilation of all associated hardware and software for this embedded system did not pose insurmountable hurdles, however, there are a number of small attention items that need to be disclosed;  

Hardware  
-	A 4.7K Ohm resistor is required between the positive power terminal and the signal terminal of the combination sensor. This is required to protect the chip and to read the signal properly.
-	Caution should be exercised when working on a live power source to the combination sensor, the signal pin should not have power applied to if before the power pins of the sensor are energized, this can damage the sensor. A 100nF capacitor is recommended if the sensor is to be interacted with in this manner.
-	Caution should be exercised when working on a live power source and signaling to the LCD, the signal pin should not be signaled to before the power pins of the sensor are energized, this can damage the display.
-	Current draw of the LCD is 20mA when the backlight is turned off, and 80mA when the backlight is turned on, this needs to be considered when there is higher load on the board 5 VDC output.

Software  
-	The combination sensor sensing temperature in Celsius, the reading must be converted Fahrenheit in software.
o	Note, the resolution of the temperature sensor is one sensing unit, and once converted to Fahrenheit will be a non-whole number larger than one. This can lead to deceptive resolution appearing to be to a tenth of a degree, however, this is due to the conversion of the Celsius reading and not a true resolution.
-	When testing the combination sensor the serial monitor baud rate needs to match that of the serial monitor instantiation baud rate, otherwise garbled information will be output at the expected polling rate.

**References**  
http://osepp.com/wp-content/uploads/2015/04/DHT11-Technical-Data-Sheet-Translated-Version.pdf  
http://learn.parallax.com/KickStart/27977  
https://www.arduino.cc/en/Main/ArduinoBoardUno  

