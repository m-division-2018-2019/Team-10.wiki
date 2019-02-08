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
|**08.**|**LITHIUM POLYMER BATTERY**|-|It is _the compact and rechargeable power source which will run the entire system._|https://en.wikipedia.org/wiki/Lithium-ion_battery|
|**09.**|**FTDI CHIP**|-|This implement the USB protocol stack. The responsibility of this hardware is _to tell your PC what it is (using some identification information) such that the computer can load the right driver for it, and also to manage the data transactions with the PC._|https://electronics.stackexchange.com/questions/14344/how-does-an-ftdi-chip-work|
|**10.**|**WEBCAM**|-|It is _a video camera that feeds or streams its image in real time to or through a computer network._|https://en.wikipedia.org/wiki/Webcam|
|**11.**|**2X RELAY BOARD IR SENSORS**|-|It is an electronic device, _that emits in order to sense some aspects of the surrounding. It can measure the heat of an object as well as detects the motion._|https://www.elprocus.com/infrared-ir-sensor-circuit-and-working/|
|**12.**|-|**SERVO MOTOR**|It is _a rotary actuator or linear actuator that allows precise control of angular or linear position, velocity and acceleration. It consists of a suitable motor coupled to a sensor for position feedback._|https://en.wikipedia.org/wiki/Servomotor|
|**13.**|-|**DC MOTOR**|It is a rotary electrical machine that converts direct current electrical energy into mechanical energy.|https://en.wikipedia.org/wiki/DC_motor|

## IN REMOTE CONTROLLERS:

Gesture recognition uses variety of different systems in order to process the detection, tracking and recognition of the gesture. To date, the most effective way for HCI (Human-Computer Interaction) is dependent on intermediate device - remote control, teach pendant or computer mouse, data glove and many others. The use of human gesture as an input to a computer system has the advantages in terms of it's flexibility and ease of access. A proposed gesture based control system for effective HCI interface based on coordinate features. The focus is on using the proposed coordinate features to correctly classify a number of human gestures corresponding to specific functions. The system was setup based on Kinect 360 and LabView interfaces to control 4 specific functions based on 4 human gestures using coordinate features. The feasibility and performance of the system was examined in terms of its accuracy, operational distance and lighting condition. The experimental results show that the proposed coordinate features could be used for gesture based remote control.

![](https://hackster.imgix.net/uploads/cover_image/file/122010/IMG_0952.jpg?auto=compress&w=900&h=675&fit=min&fm=jpg)

**_Fig. 2_**: Gesture based TV remote control.

|SERIAL NO.|ELECTRICAL COMPONENTS|MECHANICAL COMPONENTS|WORKING PRINCIPLE IDENTIFIED|LINKS|
|-----|--------------------------|---------------------|----------------------------|-----|                                                     
|**01.**|**RASPBERRY pi 1 MODEL A+**|-|The Raspberry Pi is _a credit card-sized computer with an ARM processor that can run Linux._ It has 512 MB of RAM, an HDMI output, audio output, RCA composite video output (through the 3.5 mm jack), one USB port, and 0.1″-spaced pins that provide access to general purpose inputs and outputs (GPIO).|https://robokits.co.in/raspberry-pi/raspberry-pi-1-model-a-quad-core-64-bit-dual-band-wi-fi-ble-4|
|**02.**|**Skywriter HAT**|-|Skywriter HAT uses electrical near-field 3D sensing _to generate positional data and detect common gestures like flicks and taps._|https://thepihut.com/products/skywriter-hat|
|**03.**|**IR RECEIVER (GENERIC)**|-|It is an electronic device, _that emits in order to sense some aspects of the surrounding. It can measure the heat of an object as well as detects the motion._|https://www.elprocus.com/infrared-ir-sensor-circuit-and-working/|
|**04.**|**GENERAL PURPOSE _n-p-n_ TRANSISTOR|NPN is one of the two types of bipolar transistors, consisting of a layer of P-doped semiconductor (the "base") between two N-doped layers. _A small current entering the base is amplified to produce a large collector and emitter current._|https://en.wikipedia.org/wiki/Bipolar_junction_transistor|
|**05.**|**10K Ohm RESISTOR**|-|A resistor is a passive two-terminal electrical component that implements electrical resistance as a circuit element. In electronic circuits, resistors are used _to reduce current flow, adjust signal levels, to divide voltages, bias active elements, and terminate transmission lines, among other uses._|https://en.wikipedia.org/wiki/Resistor|
|**06.47.5 Ohm RESISTOR**|**10K Ohm RESISTOR**|-|A resistor is a passive two-terminal electrical component that implements electrical resistance as a circuit element. In electronic circuits, resistors are used _to reduce current flow, adjust signal levels, to divide voltages, bias active elements, and terminate transmission lines, among other uses._|https://en.wikipedia.org/wiki/Resistor|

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

https://youtu.be/y-Xkcr064h0 https://www.youtube.com/watch?v=kRxLP5BdPQI


|Sl no|electrical components|mechanical components|working principle|
|-----|---------------------|---------------------|-----------------|
|1|micro controller|                              |It provides automatic sequence or control of a system|
|2|Sensor|                                        |It converts mechanical changes such as displacement into an electrical signals|
|3|bluetooth module|                              |It is designed for transparent wireless serial connection setup|
|4|flight controller|                             |It detects the orientation changes of drone and also receives commands in order to keep quadcopter in air|
|5|GPS module|                                    |This module will help you to follow the way point| 
|6|power module|                                  |It is used to power the flight controller|
|7|telemetry|                                     |For dual communication|
|8|electronic speed controller|                   |used for controlling the speed of the BLDC motor|
|9|                       |motor|                 |BLDC motor|
|10| |propeller|                                  |It converts rotational motion into thrust|
|11|battery|                                      |used as power source|
|12|transmitter and receiver|                     |Transmitter converts electrical signals into radio waves and receiver does the opposite job of the transmitter|
 |13|power distribution board| |It will distribute battery voltage|







                                                              
                                  

                           



