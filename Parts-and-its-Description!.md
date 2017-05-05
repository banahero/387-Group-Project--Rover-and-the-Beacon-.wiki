# Arduino Uno

## Description: 

Arduino/Genuino Uno is a microcontroller board based on the ATmega328P (datasheet). It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz quartz crystal, a USB connection, a power jack, an ICSP header and a reset button. It contains everything needed to support the microcontroller. The cost of this board is $24 and you can find out more about it on this website. https://www.arduino.cc/en/main/arduinoBoardUno. As a group we used a total of three Arduino Uno's for all of our hardware connection. Two Uno are taken up by the Rover to be able to self drive, receive information from the transceiver and also calculate the longitudinal and latitudinal coordinates giving by the transceiver to find a path to the beacon via GPS. The third Arduino has another transceiver and sound sensor attached to it to send coordinates and commands to the Rover. 

# HC-SRO4 Ultrasonic Ranging Sensor

Cost: $2.99
Created by: Banana Robotics
Operates at 5V
Range from 3 cm - 4m
Accurate within 3mm
4 Pins
VCC - for power supply. Connected to 5V pin on the Arduino Board
GND: The common GND pin for power and logic. Connected to GND pin on the Arduino Board
Echo- The signal that receives the returned radio wave from the sensor after it is deflected from an object. Connected to Pin 3 on the Arduino board
The signal that sends out the radio wave from the sensor. Connected to Pin 2 on the Arduino board This chip is used in the project to detect objects for object collision. It operates when the vehicle is in self driving mode, after the user has pressed button 3 in the controller mode of the app. If an object is detected within 10 cm in front of the rover, it tells the rover-shield to stop. The chip works by sending a radio wave from one of the sensors on front of it, and then other sensor waits for the radio wave to be deflected. A calculation is then done to determine the distance of the objects in cm. I used and modified some code from a library to use the sensor in my project. The rovers will have to avoid obstacles along their path, so the rover will have an ultrasonic sensor that will allow it to avoid obstacles in front of it while it is travelling to the beacon’s location.  We would like to be able to create an algorithm to use with the Ultrasonic sensor, to determine whether it turns left or right around an object.  The factors used to calculate this decision would be the Rover’s history of movements, and how many times in keeps running into objects, in case it runs into a corner, or ends up back tracking away from the beacon.  This will make the rover be able to efficiently find the beacon quicker. 

Mobile Rovershield
Rover kit that includes 2 DC Motors, Chassis, Tracks, Gearbox, Frame
3.7 V Lipo Battery, to power the rover
EM-506 GPS Receiver
RF24 Transceiver
Sparkfun Sound Sensor
2 Piezoelectric speakers
