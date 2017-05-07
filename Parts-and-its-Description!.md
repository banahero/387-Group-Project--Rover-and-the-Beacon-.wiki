# Arduino Uno
#![](https://github.com/banahero/387-Group-Project--Rover-and-the-Beacon-/blob/master/Pictures/arduino.jpg)
Arduino/Genuino Uno is a microcontroller board based on the ATmega328P (datasheet). It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz quartz crystal, a USB connection, a power jack, an ICSP header and a reset button. It contains everything needed to support the microcontroller. The cost of this board is $24 and you can find out more about it on this website. https://www.arduino.cc/en/main/arduinoBoardUno. As a group we used a total of three Arduino Uno's for all of our hardware connection. Two Uno are taken up by the Rover to be able to self drive, receive information from the transceiver and also calculate the longitudinal and latitudinal coordinates giving by the transceiver to find a path to the beacon via GPS. The third Arduino has another transceiver and sound sensor attached to it to send coordinates and commands to the Rover. 

# HC-SRO4 Ultrasonic Ranging Sensor
![](https://github.com/banahero/387-Group-Project--Rover-and-the-Beacon-/blob/master/Pictures/ultrasonicSensor.jpg)
* Cost: $2.99
* Created by: Banana Robotics
* Operates at 5V
* Range from 3 cm - 4m
* Accurate within 3mm
* 4 Pins
* VCC - for power supply. Connected to 5V pin on the Arduino Board
* GND: The common GND pin for power and logic. Connected to GND pin on the Arduino Board
* Echo- The signal that receives the returned radio wave from the sensor after it is deflected from an object.
* Trig -The signal that sends out the radio wave from the sensor.
The signal that sends out the radio wave from the sensor. Connected to Pin 2 on the Arduino board This chip is used in the project to detect objects for object collision. It operates when the vehicle is in self driving mode, after the user has pressed button 3 in the controller mode of the app. If an object is detected within 10 cm in front of the rover, it tells the rover-shield to stop. The chip works by sending a radio wave from one of the sensors on front of it, and then other sensor waits for the radio wave to be deflected. A calculation is then done to determine the distance of the objects in cm. I used and modified some code from a library to use the sensor in my project. The rovers will have to avoid obstacles along their path, so the rover will have an ultrasonic sensor that will allow it to avoid obstacles in front of it while it is traveling to the beacon’s location.  We would like to be able to create an algorithm to use with the Ultrasonic sensor, to determine whether it turns left or right around an object.  The factors used to calculate this decision would be the Rover’s history of movements, and how many times in keeps running into objects, in case it runs into a corner, or ends up back tracking away from the beacon.  This will make the rover be able to efficiently find the beacon quicker. 

## **DFRobotShop Rover Mobile Robot Shield**
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/rovershield.jpg?raw=true)
* Created by: Robotshop
* Cost: $34.99
* Includes on board 3.7V Lipo charger, On/Off Switch, XBee headers, IR receiver
* Arduino Shield-compatible
* The project uses 4 pins
* Pin 5 = Right Motor Pin.  For Speed control
* Pin 6 = Left Motor Pin.  For Speed control
* Pin 7 = Right Direction Pin. For Direction Control
* Pin 8 = Left Direction Pin. For Direction Control
* Pin 9 - IR Receiver Pin.  This is not used in this project. 
The Rover Shield is used with a Rover kit.  It allows the Arduino to be powered using a 3.7 LiPo battery, and also an onboard charger for that battery. It charges via micro USB. The shield allows for control of two small, low voltage gear motors. These motors give full control over speed and direction.  These power the twin motor gear box, which in turn powers the rubber tracks.  The Arduino is housed in a the rover's frame.  DFRobot shop provided a very basic library for the rover to drive forward at full speed.  Using this library, I created driving methods for the rover to drive forward, reverse, turn left, turn right, and stop.  I also was able to give the rover 2 operating speeds. 

## **EM-506 GPS Receiver**
![](https://github.com/banahero/387-Group-Project--Rover-and-the-Beacon-/blob/master/Pictures/gps.jpg)
* Created by: USGlobalSat:
* Cost: $39.99
* SiRF Star IV GPS Chipset
* Sensitivity: 163 dBm
* Voltage: 4.5 to 6 Vdc (typically 5 V)
* Pin 1,5: GND
* Pin 2:   Vin
* Pin 3:   Rx
* Pin 4:   Tx
* Pin 6:   Directive
* Rx/Tx on pins 2/3 of the rover Arduino and 7/8 of the Beacon

This GPS module has a precision of 2.5 horizontal meters. It's time-to-first-fix is less than 35 seconds from a cold start and less than 1 second for a hot start. There is a library we found for reading GPS in c++ that we featured in our design.

## **RF24 Transceiver**
![](https://raw.githubusercontent.com/banahero/387-Group-Project--Rover-and-the-Beacon-/f3260ab2ad5dd299c46238afd9a50410674a0aff/Pictures/NRF24.jpg)
* Cost- $0.99 
* Created: Nordic Semiconductor
* Range - 100 meters unobstructed
* 8 pins

Needs to be connected to 3.3 Volts NOT 5 Volts. 5 Volts will fry it. The nRF24L01 is used along with others in order to transmit and receive data to one another. Since these are transceivers, they can transmit or receive but they cannot do both at the same time.

![](http://homeautomationforgeeks.com/images/rf24layout.jpg)

The way the pins are connected to the Arduino board are: 
* VCC is connected to 3.3 Volts
* GND is connected to ground
* CE is connected to pin 9
* CS is connected to pin 10
* MOSI is connected to pin 11
* SCK is connected to pin 13
* MISO is connected to pin 12
* IRQ pin is not used

## **Sparkfun Sound Sensor**
![](https://www.sparkfun.com/products/12642)
Audio / Sound Sensor for Arduino this a board, that works great to detect sounds with an Arduino or other Microcontroller. It's a simple and effective way to detect a loud percussive sound like a clap or a knock. You can also change the sensitivity of the with flat head screw driver changing how loud you the volume to be.
An onboard LM393 comparator IC compares the signal from the microphone with an adjustable reference voltage. Whenever the microphone's voltage exceeds the reference voltage, the comparator's output goes high. The reference voltage is set by adjusting the 100K trimmer pot. Only 3 wires are necessary for operation, Ground, Voltage + (5VDC) and a Digital Pin. It also includes an Analog Output pin that provides access to the microphone's output voltage, but this is not needed for most applications. All pins are standard 0.1" spaced and work great with our BLS 0.1" / 2.54mm series connectors. For the project we used this sensor for voice recognition, we tried the Easy Vr module but we had difficulty debugging and loading the module in our project.


