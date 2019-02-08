# INTRODUCTION.

**GESTURE BASED ROBOTICS deals** with robots which involve human-machine interaction - _where a robot is **controlled through gestures** which are essentially hand movements._

_The robot takes inputs from the user's hand gestures and performs tasks accordingly._ This process undergoes in the following manner:

* The user just needs to wear a gesture recognizing device which contains a sensor which is an accelerometer.
* The sensor will record the pattern of the gesture and will actuate the connected system to perform the task programmed for that particular gesture.
* The robot and the gesture device are connected through wireless means which are radio waves.
* The wireless communication enables the user to interact with the robot in a more friendly manner by providing the user more freedom to perform any type of physical action.
* Thus, such gesture based interfaces can not only substitute the devices featuring conventional interfaces but can also be utilized to incorporate their functionality in various practical life applications.


***


# APPLICATIONS OF GESTURE BASED ROBOTICS IN REAL LIFE.

## IN MILITARY:

The requirement for gesture controlled robots are on ascent for military purposes, which are termed as **UNMANNED GROUND VEHICLES (UGVs).** These robots are utilized to enhance the combat potential of a warrior in open territory. From the past few years, extensive research is being performed in various parts of the world to develop robots for military purposes. _The gesture enabled features helps the soldiers in war zones to remotely control the robots using wireless modems. Ultimately, the robots will be controlled by physical gestures which are tracked by the IMU._ _This thus helps in **preserving human resources** and also as an advantage facilitates to **act more effectively and efficiently** thus giving out more productive results._

![](https://www.researchgate.net/profile/Mithileysh_Sathiyanarayanan/publication/265425730/figure/fig1/AS:669538215530504@1536641758430/Gloves-to-control-Unmanned-Ground-Vehicle_Q320.jpg)

_**Fig. 1 -** Gesture Controlled Robot for military applications._

|SERIAL NO.|ELECTRICAL COMPONENTS|MECHANICAL COMPONENTS|WORKING PRINCIPLE IDENTIFIED|LINKS|
|----------|---------------------|---------------------|----------------------------|-----|
|**01.**|**ARDUINO MICROCONTROLLER**|-|Arduino UNO (Atmega32) is _fed with some set of code._|https://en.wikipedia.org/wiki/Arduino_Uno|
|**02.**|**INERTIAL MEASUREMENT UNIT**|-|It's an electronic device that _measures and reports a body's specific force, angular rate and sometimes the magnetic field surrounding the body, using a combination of accelerometers and gyroscopes, sometimes also magnetometers._|https://en.wikipedia.org/wiki/Inertial_measurement_unit|
|**03.**|**ZIGBEE RADIO MODEM**|-|ZigBee is an IEE 802.15.4-based specification for a suite of _high-level communication protocols used to create PANs with small, low-power digital radios,_ such as for home automation, medical device data collection, and other _low-power, low-bandwidth needs, designed for small scale projects which needs wireless connection._ Hence, **_ZigBee is a low-power, low data rate, and close proximity (i.e., Personal Area) wireless ad hoc network._**|https://en.wikipedia.org/wiki/Zigbee#Device_types_and_operating_modes|
|**04.**|**78XX ICS**|-|It is a family of _self-contained fixed linear voltage regulator integrated circuits._ It is commonly used in electronic circuits requiring a regulated power supply due to their ease-of-use and low cost.|https://www.instructables.com/id/78xx-Regulators-Ics/|
|**05.**|**ELECTROMAGNETIC COMPASS**|-|It is a compass that _determines directions using the principle of EMI, with the Earth's magnetic field acting as the induction field for an electric generator._ The electrical output of the generator vary depending on its orientation w.r.t the Earth's magnetic field. This variation in the generated voltage is measured allowing it to determine direction.|https://en.wikipedia.org/wiki/Earth_inductor_compass|
|**06.**|**MODULE GPS RECEIVER SYSTEM**|-|Its is a satellite based radio navigation system owned by the US govt. operated by the US Air Force. It is _a global navigation satellite system that provides geolocation and time information to a GPS receiver anywhere on the Earth where there is an unobstructed line of sight to four or more GPS satellites._|https://en.wikipedia.org/wiki/Global_Positioning_System|
|07.|H-BRIDGE|-|It is an electronic circuit that switches the polarity of the voltage applied to a load.|https://en.wikipedia.org/wiki/H_bridge|
|8|LITHIUM POLYMER BATTERY |                      | provides power supply for robot to work                           |
|9|FTDI CHIP |                                    |  FTDI breakout board allows standard serial comms from the like of Arduino Pro Mini                       |
|10|WEBCAM |                                      | is essentially any camera that's connected to a web-enabled device, such as your laptop or desktop computer.More »                            |
|11|2X RELAY BOARD IR SENSORS |                   |IR sensor can measure the heat of an object as well as detects the motion.                            |https://www.elprocus.com/infrared-ir-sensor
|12|DC MOTOR |                 |provides electrical energy to mechanical energy   |


   # Gesture Based TV Remote Control
Gesture  recognition  uses  variety  of  different systems  in  order  to  process  the  detection,  tracking  and recognition  of  the  gesture.
To date,  the  most effective  way  for  HCI (Human  Computer Interaction)  is  dependend on  intermediate device  – remote control,  teach pendant or computer mouse, data glove  and many others.  The use of human gesture as an input to a computer system  has the  advantages  in  terms  of  its  flexibility  and  ease  of access.  We  proposed  a  gesture  based control system for effective HCI interfaces based of coordinate features. The focus is on using the proposed coordinate features to correctly classify a number of human gestures corresponding to specific functions. The system was setup based on Kinect 360 and Labview interfaces to control four specific functions based on four human gestures using coordinate features. The feasibility  and  the performance  of  the  system  was  examined  in  terms  of its  accuracy,  operational  distance  and lighting condition. Our experimental results showed that the proposed coordinate features  could be used for gesture based remote control.

![](https://hackster.imgix.net/uploads/cover_image/file/122010/IMG_0952.jpg?auto=compress&w=900&h=675&fit=min&fm=jpg)

fig 2 gesture based TV remote control

|SL NO|electrical components|mechanical components|working principle identified|links|
|-----|---------------------|---------------------|----------------------------|-----|                                                     
|1|Raspberry pi 1 model A+|                       |this mode of camera fits the case much better and without lens distortion and results in a clear picture.                           |https://www.hackster.io/fvdbosch/gesture-based-tv-remote-control-bc8187      | 
|2|Skywriter HAT|                                 |uses electrical near-field 3D sensing to generate positional data and detect common gestures like flicks and taps.                            |https://shop.pimon/
|3|IR receiver (generic)|                         |  IR sensor can measure the heat of an object as well as detects the motion.                    |
|4|General Purpose Transistor NPN|                | performs the general function of junction biasing                           |
|5|Resistor 10k ohm|                              |controls the current flow by a specified resistor value                            |
|6|Resistor 47.5 ohm|     resistor       | controls the flow of current   |

# Gesture controlled Lock
This project is easy to make and use. Feel free to use any kind of servo or latching mechanism with this project. This is meant to be a starting platform for a gesture based lock.

![](https://hackster.imgix.net/uploads/attachments/253692/gesturelock_igUSe9A1X3.gif?auto=compress&gifq=35&w=900&h=675&fit=min&fm=jpg)

|sl no|Electrical components|Mechanical components|working principle identified|links|
|-----|---------------------|---------------------|----------------------------|-----|
|1|SparkFun APDS-9960|                            |   APDS-9960 sensor that provides ambient light and color measuring.                          |https://www.hackster.io/gatoninja236/gesture-controlled-lock-e98332     |
|2|Arduino UNO & Genuino UNO|                     |This is a microcontroller that recieves the data from the PIR sensor and sends output signals accordingly to the motor driver                            |     |
|3|RGB Diffused Common Cathode|                   |A full featured driver board to control Red, Green, & Blue LEDs                            | https://pic-microcontroller.com/dmx-512-rgb-led-wash-light-control..    |
|4|Adafruit standard LCD 16x2 white on blue|      |it is an library manager                            | https://cdn-learn.adafruit.com/downloads    
|5|Resistor 4.75k ohm|                            |                            |regulates flow of current with specified value of 4.75k ohm     |
|6|Jumper wires (generic)|                        |helps in connecting cables from different specifications                            |     |

# Gesture based robot for precision agriculture
ctives: The goals and objectives of the project is to provide service to farmers by reducing their effort, time consumption and boosting the crop yield using available technologies with some innovation. The project aims at developing gestural interface to control the Flying Robot to reduce the human effort of using hand held remotes in control the Flying Robot. The aim of the project is to overcome many of the problems existing in the field of agriculture using gesture interfaced Flying Robot and motivating farmers to do agriculture which contributes to the economic growth not only at national level but also at global level, increase food production, increase exports of food products at global scale and supports in growth of sectors dependent on agriculture. 

https://youtu.be/y-Xkcr064h0


https://www.youtube.com/watch?v=kRxLP5BdPQI

|Sl no|electrical components|mechanical components|working principle|
|-----|---------------------|---------------------|-----------------|
|1|micro controller|                              |It provides automatic sequence or control of a system|
|2|Sensor|                                        |It converts mechanical changes such as displacement into an electrical signals|
|3|bluetooth module|                              |It is designed for transparent wireless serial connection setup|
|4|flight controller|                             |It detects the orientation changes of drone and also receives commands in order  to keep quadcopter in air| 
|5|GPS module|                                    |This module will help you to follow the way point|
|6|power module|                                  |It is used to power the flight controller|
|7|telemetry|                                     |For dual communication|
|8|electronic speed controller|                    |used for controlling the speed of the BLDC motor|
|9|                          |motor|              |BLDC motor|
|10|                         |propeller|          |It converts rotational motion into thrust|
|12|battery|                                      |used as power source|
|13|transmitter and receiver|                     |Transmitter converts electrical signals into radio waves and receiver does the opposite job of the transmitter|
|14|power distribution board|                     |It will distribute battery voltage|
 







                                                              
                                  

                           



