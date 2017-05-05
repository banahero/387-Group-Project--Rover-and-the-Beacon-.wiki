Welcome to the 387 Group-Project Rover and the Beacon. With a touch of voice recognition.

Group Members:

Gabriel Skidmore - _Transceiver_

Collin Gardner - _Bluetooth and Ultrasonic Sensor_

Richmond Banahene - _Sound Detection_

Michael Wong - _GPS_


# Main Idea / Proposal

Main Idea: We are using a Rover that utilizes GPS, Bluetooth, Radar, Sound detection and ultrasonic sensors to locate and travel to a beacon. There will be a rover that communicates with a beacon wirelessly to find each it’s  location and travel to the beacon. While the rover is traveling, it will be avoiding obstacles that are in there path. 

Detailed Description

The bluetooth chip enabled the rover to be remote controlled by users from their phones via app. The ultrasonic sensor was used for object detection and avoiding collisions. Users can drive the rover, and also press a button that allows the rover to drive forward on its own until it gets close to an object, stopping itself, and notifying the user they need to take back over the controls to get the vehicle out of trouble. A rover kit was used to create the vehicle. This included a rovershield to operate the 2 tracks that were powered by 2 DC motors. The kit also consisted of a chassis and base that housed the Arduino. The coded module was created using the Bluetooth module that came from Adafruit's Libraries. Then some components of an ultrasonic library were added to my code. Finally, I took a basic module from DFRobotshop that the rovershield used that only allowed it to drive straight. From this, I created reverse, stop, turnLeft, forward, and turnRight functions. The vehicle is controlled through Adafruit's Bluefruit LE Connect application run through IOS or Andriod devices, and uses the controller application to interact with the sketch. In this there is a set of cardinal arrows, and buttons 1 - 4. The user can use the arrows to manually drive the rover. Buttons 1 and 2 allow the user to either set the speed in low or high mode respectively. The default speed is high. Button 3 sets the rover in self driving mode. In this mode, the rover drives forward, and the ultrasonic sensor is run. If the ultrasonic sensor is detects an object with 10 cm in front of the rover, it stops the vehicles motion. Then in the UART part of Adafruit's Bluefruit LE Connect application, a message is sent to the user from the bluetooth chip, notifying them of a collision avoided. Then it messages them that they have to take back control of the vehicle and remove it from any potential danger before they can set it in self driving mode again.


                                               
