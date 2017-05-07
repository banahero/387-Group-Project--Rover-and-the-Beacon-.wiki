# Welcome to the 387 Group-Project Rover and the Beacon. With a touch of voice recognition.
![](https://github.com/banahero/387-Group-Project--Rover-and-the-Beacon-/blob/master/Pictures/Pictures/Rover1.jpg)
Group Members:

Gabriel Skidmore - _Transceiver_

Collin Gardner - _Rover and Ultrasonic Sensor_

Richmond Banahene - _Sound Detection_

Michael Wong - _GPS_


# Main Idea / Proposal

Main Idea: We are using a Rover that utilizes GPS, Bluetooth, Radar, Sound detection and ultrasonic sensors to locate and travel to a beacon. There will be a rover that communicates with a beacon wirelessly to find each it’s  location and travel to the beacon. While the rover is traveling, it will be avoiding obstacles that are in there path. 

## Detailed Description

With this project, we applied  GPS, Radio Wave Transmission, Self Driving with Ultrasonic sensor, and sound detection to a rover.  We had a beacon that transmitted a set of GPS Coordinates through a nRF24 Transceiver to our rover.  The beacon had its own RM 506 GPS module to acquire those coordinates.  Once the rover received the coordinates, the rover used its own RM 506 GPS module to determine its own coordinates.  The rover then determined which direction it needed to go to find the beacon.  While traveling, the rover has 3 ultrasonic sensors on it that have it implement a self driving algorithm.  This requires one sensor on the front, and 2 sensors on each of its sides.  If an object is detected, it uses the side sensors to determine which path it should take around the object. 

## Rover
![](https://github.com/banahero/387-Group-Project--Rover-and-the-Beacon-/blob/master/Pictures/Pictures/Rover2.jpg)

## Beacon
       ![](https://github.com/banahero/387-Group-Project--Rover-and-the-Beacon-/blob/master/Pictures/Pictures/rover3.jpg)
                                        
