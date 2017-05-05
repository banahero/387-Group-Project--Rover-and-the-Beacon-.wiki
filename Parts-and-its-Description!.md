# Arduino Uno:

## Description: 

Arduino/Genuino Uno is a microcontroller board based on the ATmega328P (datasheet). It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz quartz crystal, a USB connection, a power jack, an ICSP header and a reset button. It contains everything needed to support the microcontroller. The cost of this board is $24 and you can find out more about it on this website. https://www.arduino.cc/en/main/arduinoBoardUno. As a group we used a total of three Arduino Uno's for all of our hardware connection. Two Uno are taken up by the Rover to be able to self drive, receive information from the transceiver and also calculate the longitudinal and latitudinal coordinates giving by the transceiver to find a path to the beacon via GPS. The third Arduino has another transceiver and sound sensor attached to it to send coordinates and commands to the Rover. 


# Bluefruit LE UART Friend



Created by: Adafruit

Cost: $17.50

Operates at 5V

6 pins

VIN: for power supply. Connected to 5V pin on the Arduino Board

GND: The common GND pin for power and logic. Connected to GND pin on the Arduino Board

TXO: This is the UART Transmit pin out of the breakout. Connected to Pin 11 on the Arduino Board.

RXI: This is the UART Receive pint into the breakout. Connected to Pin 10 on the Arduino Board.

CTS: Clear to Send hardware flow control pin into the breakout. Connected to Pin 12 on the Arduino Board. This pin is used to send data back to the microcontroller over the TXO pin

RTS: Read to Send flow control pin out of the module. Connected to Pin 4 on the Arduino Board.

MOD: Mode selection. The Bluefruit has two modes Command and Data. Connected to Pin 13 on the Arduino Board. This project only has the chip in command mode

DFU: This is for the firmware update of the chip. This project does not use this pin

IOS and Andriod apps to use with it This chip is used in the project to get the users input for the controls. The Adafruit IOS app is used to get the users input. I used code from the controller library in my module. This helped to easily interface the bluetooth chip to the Arduino. The code borrowed sets up the chip with the Arduino, and allows devices to detect it and connect with it. Once connected, I use the portion of the controller code that waits for the packets to be sent from the application via the Controller mode in the app. This allows the rover to be driving, speeds to be changed, and set it into self driving mode I also borrowed some code from the bleuart_cmdmode library. With this, I was able to send messages to the device connected to the bluetooth chip when the device was using the UART mode of the application. This gives the user feedback on why the vehicle stopped. Notifying them they avoided a collision, and what the controls are to continue operating it.
HC-SR04 Ultrasonic Ranging Sensor
Mobile Rovershield
Rover kit that includes 2 DC Motors, Chassis, Tracks, Gearbox, Frame
3.7 V Lipo Battery, to power the rover
EM-506 GPS Receiver
RF24 Transceiver
Sparkfun Sound Sensor
2 Piezoelectric speakers
