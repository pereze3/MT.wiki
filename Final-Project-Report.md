**Final Project Report**  
04/25/16
  
**ECE 387 – Final Project**  
**Arduino Uno based Wireless Transmitter/Receiver Embedded System**
- (2) Arduino Uno Microcontroller
- MX-FS-03V/MX-05V 433 Mhz RF Transmitter Link Kit- OSEPP Temperature/Humidity Sensor
- Parallax Liquid Crystal Display
  
**Contents**
- Report Statement
- Requirements
- Specification
- Individual Components
- Architecture
- Bill of Material
- Component Design
- System Integration
- **Added Value**
- References 
  
**Report Statement**  
_This report details the means and methods for integrating an OSEPP Combination Temperature/Humidity Sensor with a Parallax 2X16 Serial LCD hosted by an Arduino Uno Microcontroller; _
_• Requirements: Detailing the requirements of an infrared receiver, to include; Name, Purpose, Inputs, Outputs, Functions, Performance, Manufacturing Cost, Power, Physical Size/Weight_
_• Specification: Writing the specification for development of an integrated combination temperature and humidity sensor with an auxiliary LCD, which provides a more precise description of the system while not implying specific system architecture but serves as and produces an input to system architecture. This specification may include functional and non-functional elements, and may be executable or in mathematical form of proofs._
_• Architecture: Defining a network and communication architecture that illustrates the major components that go into satisfying the specification. Such hardware components include CPUs and peripherals, while associated software components include major programs and their operations. The architecture will take into account the functional and non-functional specifications._
_• Bill of Material: Detailed bill of material with cost and availability data. This precedes the component design and will be used to reference back to for details beyond specific design components._
_• Component Design: Details the hardware and wiring of the integrated sensor and LCD setup, showing all major devices and associated interconnections._
_• System Integration: Details regarding putting the components together, including resident applicable code and potential testing/bug issues that may occur._
  
**Requirements**  
 _Name: Combination Temperature/Humidity Sensor Chip and LCD Integration to an Arduino Uno Microcontroller._
 _Purpose: To successfully integrate an OSEPP combination temperature and humidity sensor chip with an Arduino Uno Microcontroller and send the output to a LCD._
 _Inputs: Sensor chip data input signal to Arduino._
 _Outputs: LCD output from the Arduino._
 _Functions: Display controller ambient temperature and humidity readings._
 _Performance: To sense Air Quality changes rapidly for downstream sequencing purposes, polling rate desired is 5 seconds or better._
 _Manufacturing Cost: Not including labor the material is going to cost approximately 0 US._
 _Power: In terms of running power, 9VDC supply power to the Arduino board, and both the LCD and the combination sensor chip use board-supplied 5VDC. In terms of processing power, the Arduino Uno has an 8-Bit processor and operates at a frequency of 16 Mhz._
 _Physical Size/Weight: The assembly itself occupies a small footprint, no more than that of a single circuit array board. _
  
**Specification**  
_ This specification is written for development of an integrated OSEPP combination temperature and humidity sensor with an auxiliary Parallax 2 X 16 LCD hosted by an Arduino Uno microcontroller._
 _The OSEPP combination sensor chip shall be 100% Arduino compatible, contain 3-pin power and signal (GND/VCC/Sig), utilize 3-5.5VDC power supply, and transmit an absolute minimum of 20 meters in distance with a 5K resistor with greater distances using an appropriately sized resistor._
 _The OSEPP combination sensor chip shall utilize a DHT11 sensing element with the following characteristics; 4-pin single row pin package, effective temperature sensing range of 0-50°C (32 to 122°F), effective humidity sensing range of 20-90%RH, temperature sensing accuracy of +/- 2°C, humidity sensing accuracy of +/- 5%RH, a minimum resolution of one measured unit, and minimum sensor response time of six seconds._
 _The OSEPP combination sensor chip shall be capable of bidirectional single-bus serial communication with the host microcontroller. The data shall consist of decimal and integral parts for both temperature and humidity. One complete data transmission shall be 40 bit in length, consisting of five 8 bit messages, those being "8bit integral RH data + 8bit decimal RH data + 8bit integral T data + 8bit decimal T data + 8bit check sum". The host microcontroller shall send a start signal to the combination sensor to allow the 40 bit transmission to occur, continuously and successively repeating the sequence._
 _The Parallax Serial LCD shall be 100% Arduino compatible, contain 3-pin power and signal (GND/VCC/Serial Communication), and utilize 5VDC power supply._
 _The Parallax Serial LCD shall be a 2 line 16 per line display, contain clear 40-pixel character support, provide command-via-serial backlight feature, provide eight user-definable custom characters, contain a built in piezospeaker, and have an adjustable baud rate selector._
 _The Parallax Serial LCD shall communicate with the microcontroller via a baud rate selectable single wire serial communication. The single wire serial communication shall include the following commands in the command set; screen on, screen off, backlight on, backlight off, cursor movements, line feed, form feed, carriage return and play note._
 _The Arduino Uno Microcontroller shall contain an ATmega328 Processor, operate at a 16MHz clock, utilize a 7-12 VDC power supply, utilize 14 configurable digital inputs/outputs, utilize 6 configurable analog inputs/outputs, and have onboard 32KB flash memory. The Microcontroller shall be capable of serial communication via transmit and receive pins integral to the main circuit board. The Microcontroller shall have onboard digital outputs capable of Pulse Width Modulation. _
  
  
**Individual Components**  
![](http://s31.postimg.org/nc3q24k8r/Picture1.png)
![](http://s31.postimg.org/xeii4uz5n/Picture2.png)
  
  
**Architecture**  
![](http://s31.postimg.org/kj5x4cuij/Picture3.png)  
![](http://s31.postimg.org/clg3gg6m3/Picture4.png)  
  
![](http://s31.postimg.org/gf9jplny3/Picture5.png)  
  
  
**Bill of Material**  
![](http://s31.postimg.org/wh7hi8y9n/Picture6.png)  
All parts appearing on the Bill of Material are available either through Amazon or MicroCenter.  
  
  
**Component Design** (Wiring Diagrams/Schematics)  
![](http://s31.postimg.org/ct8bqp6yj/Picture7.png)  
![](http://s31.postimg.org/4z7q5az5n/Picture8.png)  
  
  
**System Integration**  
_This section starts with a video demonstration of the final product for comprehensibility purposes. The content that follows the video demonstrates different aspects of system integration leading to the final product.  _
 _Final Test: Temp and Humidity Sensor with LCD Output ( Video Link here https://youtu.be/5WzdSsYUWKo )_
  
  
**Putting the Components Together: The Physical Board Setup**  
  
  
**Putting the Components Together: The Software Setup**  
  
  
**Putting the Components Together: The Software Setup**
  
  
**Putting the Components Together: The Software Setup**
  
  
**Testing: Observations and Watch List Items**
 Overall the compilation of all associated hardware and software for this embedded system did not pose insurmountable hurdles, however, there are a number of small attention items that need to be disclosed; 
  
  
**Hardware Observations and Notes**  
- A 4.7K Ohm resistor is required between the positive power terminal and the signal terminal of the combination sensor. This is required to protect the chip and to read the signal properly.
- Caution should be exercised when working on a live power source to the combination sensor, the signal pin should not have power applied to if before the power pins of the sensor are energized, this can damage the sensor. A 100nF capacitor is recommended if the sensor is to be interacted with in this manner.
- Caution should be exercised when working on a live power source and signaling to the LCD, the signal pin should not be signaled to before the power pins of the sensor are energized, this can damage the display.
- Current draw of the LCD is 20mA when the backlight is turned off, and 80mA when the backlight is turned on, this needs to be considered when there is higher load on the board 5 VDC output.
- Though no resistor is need on either the Transmitter or the Receiver module, caution needs to be exercised when working with the supply voltage and signal cabling. The supply voltage on the Receiver may be board supplied at 3VDC to 5VDC, however, to maximize the range of the Transmitter and thus the communication range overall, the Transmitter should be provide with voltage on the higher side of the operating range of 3VDC to 12VDC. This can be accomplished by paralleling power that serves the Transmitter Arduino.
  
  
**Software Observations and Notes**  
- The combination sensor sensing temperature in Celsius, the reading must be converted Fahrenheit in software. o Note, the resolution of the temperature sensor is one sensing unit, and once converted to Fahrenheit will be a non-whole number larger than one. This can lead to deceptive resolution appearing to be to a tenth of a degree, however, this is due to the conversion of the Celsius reading and not a true resolution.
- When testing the combination sensor the serial monitor baud rate needs to match that of the serial monitor instantiation baud rate, otherwise garbled information will be output at the expected polling rate.
- The combination sensor outputs a double type variable, and this needs to ultimately be converted to a const char* for transmission through the transmitter to the receiver, this entails adding additional methods and requires sensitivity to the manner in which the methods are called as well as the anticipated data being sent.  
  
  
**References**  
Wireless Link Set  
- http://forum.hobbycomponents.com/viewtopic.php?f=25&t=1324
- https://sites.google.com/site/summerfuelrobots/arduino-sensor-tutorials/rf-wireless-transmitter-receiver-module-433mhz-for-arduino
- https://www.youtube.com/watch?v=cplAjvAAEDw
- https://www.youtube.com/watch?v=8VoDT6ae768
- https://www.youtube.com/watch?v=U839NZ78EOo
- http://www.seeedstudio.com/depot/433mhz-rf-link-kit-p-127.html
- http://www.airspayce.com/mikem/arduino/VirtualWire/
- http://www.airspayce.com/mikem/arduino/RadioHead/  
Combo Temp Sensor  
- http://osepp.com/wp-content/uploads/2015/04/DHT11-Technical-Data-Sheet-Translated-Version.pdf  
LCD  
- http://learn.parallax.com/KickStart/27977  
Arduino  
- https://www.arduino.cc/en/Main/ArduinoBoardUno  
Miscellaneous  
- http://www.amazon.com/Fashion-Outlet-Portable-Rechargeable-Battery/dp/B00QE9E3CW ie=UTF8&fpl=fresh&redirect=true&ref_=s9_simh_gw_g469_i1_r
