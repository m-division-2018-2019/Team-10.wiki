## PROBLEM DEFINITION:

> Design a robot that will _**sow all types of seeds.**_ The robot should be an _**all-terrain machine**_ that will work in all types of grounds. The robot should have a _**long range, wireless and non-conventional**_ remote control system. The complete robot should not cost more than _**Rs. 5000.**_ The robot should _**work for a long time**_ in one cycle and should have a _**robust design**_ to handle all physical situations easily. The _**dimensions**_ of the robot should not exceed _**1m x 0.3m x 0.3m**_ (L x B x H). The robot should be completed _**within 4th MAY 2019.**_ The robot should have a _**min. operational range of 3 meters.**_ The robot should feature _**separate compartment for seeds**_ and a separate body performing the sowing. The robot should _**perform**_ the following tasks:
* _**DIG**_ - _**A hole**_ of dimensions - _**Ø2.5 cm and 7 cm depth**_ - to fit all types of seeds.

* _**INSERT**_ - Seeds _**one at a time**_ in to the hole.

* _**FILL**_ - _**The hole**_ after putting the seed inside the hole.


***


## List the _inputs_ and _outputs_ of the system and represent _BLACK BOX MODEL_:


|SERIAL NO.|INPUTS|OUTPUTS|
|----------|------|-------|
|**01.**|_**ELECTRICITY**_ -> **[Energy]**|_**Rotation**_ of Wheels, _**Rectilinear movement**_ of Robot and _**Dissipated**_ Heat. -> **[Energy]**|
|**02.**|_**SEEDS**_ -> **[Material]**|_**Seeds**_ and_. -> **[Material]**|
|**03.**|_**GESTURES**_ -> **[Data]**|_**Digital signals**_ to Arduino micro-controller. -> **[Data]**|


### BLACK BOX REPRESENTATION:


![](https://github.com/m-division-2018-2019/Team-10/blob/master/SS_BBX.PNG)


***


## List the _functions_ of the system:


**01.** _**DIG**_ - _**A hole**_ of dimensions - _**Ø2.5 cm and 7 cm depth**_ - to fit all types of seeds.

**02.** _**INSERT**_ - Seeds _**one at a time**_ in to the hole.

**03.** _**FILL**_ - _**The hole**_ after putting the seed inside the hole.

**04.** _**GESTURE OPERATION**_ - Produce _**physical gestures to control**_ the robot's actions.

**05.** _**COMMUNICATION**_ - Receive signals generated from gestures through _**wireless medium**_ to _**perform the corresponding task.**_

**06.** _**MOVEMENT**_ - _**Traverse**_ across _**all types**_ of regions to _**sow**_ the seeds using _**4 basic directions to move.**_


### FLOW CHART:


![](https://github.com/m-division-2018-2019/Team-10/blob/master/SS_FC.PNG)


***


## Write the _GLASS BOX_ representation of the system in terms of _functional blocks_ (_requirements in the system with respect to user actions._):


### GLASS BOX REPRESENTATION:


![](https://github.com/m-division-2018-2019/Team-10/blob/master/SS_GBX.PNG)


***


## Complete the _MORPHOLOGICAL CHART_ by exploring the _other alternative means_ of achieving the functions:


|SERIAL NO.|FUNCTION|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|----------|--------|------|------|------|------|
|_**01.**_|**DIGGING.**|_**TILLER**_|_**TROWEL**_|_**CHISEL PLOUGH**_|_**EARTH AUGER**_|
|_**02.**_|**INSERTING.**|_**BELTS**_|_**SIEVE OUTLET**_|_**HERD FEEDER**_|_**ROBOTIC ARM**_|
|_**03.**_|**FILLING.**|_**SOIL INJECTOR**_|_**BREAKER HAMMER**_|_**SCRAPER**_|_**RACK AND PINION BUCKET**_|
|_**04.**_|**GESTURE OPERATION.**|_**ACCELEROMETER**_|_**ULTRASONIC SENSOR**_|_**INFRARED SENSOR**_|_**FLEX SENSOR**_|
|_**05.**_|**COMMUNICATION.**|_**ZIGBEE**_|_**NFC**_|_**BLUETOOTH**_|_**WI-FI**_|
|_**06.**_|**MOVEMENT.**|_**TRACKS**_|_**ROLLER**_|_**ATV WHEELS**_|_**IWD**_|


***


## CONCEPT DESIGNS:

### DESIGN NO. 01:

|SERIAL NO.|FUNCTION|COMPONENTS|
|----------|--------|----------|
|**01.**|**DIGGING**|_**TILLER**_|
|**02.**|**INSERTING**|_**BELTS**_|
|**03.**|**FILLING**|_**SOIL INJECTOR**_|
|**04.**|**GESTURE OPERATION**|_**ACCELEROMETER**_|
|**05.**|**COMMUNICATION**|_**ZIGBEE**_|
|**06.**|**MOVEMENT**|_**TRACKS**_|




***


### DESIGN NO. 02:

|SERIAL NO.|FUNCTION|COMPONENTS|
|----------|--------|----------|
|**01.**|**DIGGING**|_**TROWEL**_|
|**02.**|**INSERTING**|_**SIEVE OUTLET**_|
|**03.**|**FILLING**|_**BREAKER HAMMER**_|
|**04.**|**GESTURE OPERATION**|_**ULTRASONIC SENSOR**_|
|**05.**|**COMMUNICATION**|_**NFC**_|
|**06.**|**MOVEMENT**|_**ROLLER**_|




***


Design 3

|sl.no|components|
|-----|----------|
|1|sieve tubes|
|2|spade|

![](https://github.com/m-division-2018-2019/Team-10/blob/master/con2.jpg)

Design 4:

|sl.no|components|
|-----|----------|
|1|hopper|
|2|mini drill|
|3|tracks|


![](https://github.com/m-division-2018-2019/Team-10/blob/master/IMG_20190222_110821.jpg)

|objectives|weightage|
|----------|---------|
|sowing seeds|10|
|all terrain|9|
|good storage and battery|8|
|cost|7|
|wireless communication with long range|6|

## PUGH CHART:

|OBJECTIVES|WEIGHTAGE|DESIGN IDEA 1| DESIGN IDEA 2| DESIGN IDEA 3| DESIGN IDEA 4|
|----------|---------|-------------|--------------|--------------|--------------|
|sowing seeds|10|datum|+|+|++|
|all terrains|9|datum|++|-|++|
|good storage|8|datum|-|-|++|
|cost|7|datum|-|+|---|
|wireless communication with long range|6|datum|++|-|-|
|+ score|0|--|40|17|54|
|-score|0|--|-15|-23|-27|
|total|0|--|25|-6|27|

The best concept selected is - 4

## Justifications:

|Design Idea no.|Objective|score given|Justification|
|---------------|---------|-----------|-------------|
|1              |Sowing seeds| datum  |basic design covering all objectives reasonably on rough evaluation|
|               |All Terrain |  datum |             |
|               |Good storage|  datum |             |
|               | Cost       |   datum|             |
|               | Wireless communication|        |             |



|Design Idea no.|Objective|score given|Justification|
|---------------|---------|-----------|-------------|
|2             |Sowing seeds|+        |   includes a pointed plough and queue system    |
|               | All Terrain|++       |    uses belts in wheels         |
|               | Good storage|-       |     has a conical funnel        |
|               | Cost        |-        |       belts will increase cost      |
|               | Wireless communication|++        |     wifi is better than bluetooth        |


|Design Idea no.|Objective|score given|Justification|
|---------------|---------|-----------|-------------|
|3            |Sowing seeds| +  |includes multiple ploughs with incorporated channels for inserting seeds   |
|               | All Terrain|   -     |      includes thin wheel wheels       |
|               | Good storage|   -     |      includes thin rectangular compartment       |
|               | Cost|       +         | simple design|
|               | Wireless communication|  -      |       bluetooth is better than nfc      |


|Design Idea no.|Objective|score given|Justification|
|---------------|---------|-----------|-------------|
|4             |Sowing seeds|   ++     |      includes separate systems for digging, inserting      |
|               | All Terrain|    ++    |        includes 3 sided track system     |
|               |  Good storage|    ++    |      separate chamber for seeds       |
|               | Cost|  ---      |      different systems makes it considerably expensive     |
|               | Wireless communication |   -     |      zigbee is better than bluetooth       |












