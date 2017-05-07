# SelfDriving
The selfDriving algorithm is implemented in the SelfDrivingGPS.ino portion of the code.  It is called when the GPS determines which way the rover needs to move.  Once called, the front ultrasonic sensor measures the distance of any objects in front of it.  If an object is not detected within 10 cm of the rover, it continues to travel forward.  If an object is detected within 10 cm in front of the rover, it stops.  The measurements from the ultrasonic sensors on the left and right sides of the rover are then taken into account.  The left and right ultrasonic sensors are run off of another Ardiuno Uno that is connected to the rover's Arduino Uno.  The measurements are passed from Arduino to Arduino through wire communcation.  In the unpacking of the data from the second Arduino, conditional statements are used to determine whether or not the right and left ultrasonic sensors are within 10 cm of an object.  If they are, a global string variable called passback, it set to a string of either "DontTurnLeft" or "DontTurnRight".  In the selfDriving algorithm, once a an object is detected within 10 cm of the rover, the passback string is used.  If the string is set to DontTurn right, the rover then calls a series of functions that allow it clear an object with plenty of clearance, and still be on the original path and line it was when it was traveling to the beacon. If there is an object in front of the rover, but no objects on either sides, the rover defaults to going around the right side of the object.  If an object is on the left side of the rover, it also goes around the right side of the object in front of it.  If an object on the right side of the rover, it travels around the left side of the rover.   The functions forward, turnLeft, turnRight, and stop are all used in these algorithms, along with delays to allow for enough time to turn and travel the correct distance.  The  traveling functions all work with the pins of 5,6,7 and 8 on the Arduino Uno.All functions take in the char variables of leftspeed and rightspeed when they are called. Both variable are initialized with a value of 255. The forward method writes the speed of the left motor pin with leftspeed, and the right motor pin with rightspeed. Then the left direction and right direction pin was written to low since that input makes both of the tracks rotate forward. The reverse, turnLeft, and turnRight also all write the speed of the left motor pin with leftspeed, and the right motor pin with rightspeed. The turnLeft function rights the left direction pin to high, while right direction pin is set to low. This makes the left track rotate backwards, and the right track rotating forward, causing the rover to turn left. The turnRight function does the opposite. It sets the left direction pin to low and the right direction pin to . This turns the left track forward, and the right track backwards, turning the rover left. The stop function sets both the left and right motor pins to low. This makes the tracks note move, therefore the direction pins do not need to be set.  The rover is powered by 2 DC motors, one powering each of the two tracks and a 3.7 V Lip Battery.

# Arduino to Arduino Wire Communciation
Another Arduino Uno was used to take and power the measurements from the 3 Ultrasonic sensors.  The data recorded by the Ultrasonic sensors on this Arduino was sent through wire connection via Pins analog pins A5 and A4 to the Ardiuno that powered the rover, transciever, and the GPS module.  The GPSSender.ino file is programmed to that Ardiuno.  In this piece of code, the ultrasonic sensors are used to calculate the distances of the front, right, and left ultrasonic sensors.  This is done by writing the trigger pin to high, and then low.   Then the echopin on the ultrasonic sensor is pulsedIn and set to high.  With some simply calculations, the distances of objects in front of the sensors can be calculated.  The Wire.h library is then used to help transmit the ultrasonic data to the rover Arduino.  First, the wire begins the transmission.  Then the distance, and what sensor it came from are written through the wire.  This is able to happen because only, integers and strings are written to the wire.  The wire has to also end the transmission after each time with a brief 10 ms delay to clear the pathway.  
 

# GPS Calcuations 

# Transmitting the GPS coordinates













