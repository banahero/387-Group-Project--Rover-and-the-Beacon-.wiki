# Drawbacks
There was a problem with the DC motors in that one would move faster than the other one causing the rover to drift to the left instead of going straight. Another problem with the rover is that the speed was based on the charge of the battery. When the battery was fully charged, the rover moved faster or slower if the battery was almost dead. 

# Difficulties
The first difficulty we had with this project was getting the RF24 receivers to transmit properly. It took a some tweaking of the code and testing for a couple days on order to get it to function properly. Another difficulty was working  with the GOS because the GPS would only work outside which means we couldn't work on 

A major problem we encountered was trying to use radio and GPS at the same time. There is no direct hardware interference between the two, but we could not get them to operate at the same time on a software level despite the fact the radio is using the Wire library and the GPS is using its own software serial port.
 
# Future Improvements
Adding bluetooth to the rover would help.  This could help the rover when it is close contact with the beacon in being able to precisely pinpoint where its location is.  We could also add parts to enable the rover to move straighter.  Due to the DC motors it would often not drive on a straight course. Using a magnetometer, this could possibly.  This could also enable the rover to navigate better and find the beacon quicker. 

# Video
[Here](https://youtu.be/ghxvJiV8BWE) is the video of the different portions of our project. 
 