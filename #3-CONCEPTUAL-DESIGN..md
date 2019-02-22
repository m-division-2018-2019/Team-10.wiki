## PROBLEM DEFINITION:

> Design a robot that will _**sow all types of seeds.**_ The robot should be an _**all-terrain machine**_ that will work in all types of grounds. The robot should have a _**long range, wireless and non-conventional**_ remote control system. The complete robot should not cost more than _**Rs. 5000.**_ The robot should _**work for a long time**_ in one cycle and should have a _**robust design**_ to handle all physical situations easily. The _**dimensions**_ of the robot should not exceed _**1m x 0.3m x 0.3m**_ (L x B x H). The robot should be completed _**within 4th MAY 2019.**_ The robot should have a _**min. operational range of 3 meters.**_ The robot should feature _**separate compartments**_ for seeds and water and a separate body performing the sowing. The robot should _**perform**_ the following tasks:
* _**DIG**_ - _**A hole**_ of a general size to fit almost all types of seeds.

* _**INSERT**_ - Seeds in to the hole.

* _**BROADCAST**_ - _**What's happening around**_ and/or _**its actions**_ to accordingly monitor it.


***


List the _**inputs**_ and _**outputs**_ of the system and represent _**BLACK BOX MODEL**_:


***


|SERIAL NO.|INPUTS|OUTPUTS|
|----------|------|-------|
|**01.**|_**ELECTRICITY**_ -> **[Energy]**|_**Rotation**_ of Wheels, _**Rectilinear movement**_ of Robot and _**Dissipated**_ Heat. -> **[Energy]**|
|**02.**|_**SEEDS**_ -> **[Material]**|_**Seeds**_ and_. -> **[Material]**|
|**03.**|_**GESTURES**_ -> **[Data]**|_**Digital signals**_ to Arduino micro-controller. -> **[Data]**|


##BLACK BOX REPRESENTATION:


![](https://github.com/m-division-2018-2019/Team-10/blob/master/black%20box.PNG)



***


## GLASS BOX REPRESENTATION:

### List the functions of the system:

**01.** _**SOW SEEDS**_ - _**Sow seeds**_ of almost all types by _**digging**_ - _**a hole**_ of a suitable size which can _**accommodate by and large all sorts of seeds,**_ _**inserting**_ - the seeds _**one by one**_ in to the hole, _**filling**_ - _**the hole**_ after inserting the seed, and, _**water**_ - _**the seed**_ a little bit.

**03.** _**GESTURE OPERATION**_ - _**Recognize the gestures**_ produced by the user and _**perform the corresponding task.**_

**02.** _**COMMUNICATE**_ - _**Receive**_ instructions via _**gestures,**_ _**capture**_ surroundings using _**a camera**_ and _**broadcast**_ the same using a _**transceiver.**_

**03.** _**MOVEMENT**_ - _**Traverse**_ across the region to _**sow**_ the seeds using _**4 basic directions to move.**_

**03.** _**BROADCAST**_ - _**What's happening around**_ and/or _**its actions**_ to accordingly monitor it.


***


Write the _**GLASS BOX**_ representation of the system in terms of _**functional blocks**_ (_requirements in the system with respect to **user actions.**_)



![](https://github.com/m-division-2018-2019/Team-10/blob/master/glass%20box.PNG)


Flow chart

![](https://github.com/m-division-2018-2019/Team-10/blob/master/flowchart.PNG)























**Morphological chart**


|sl no|function|mean 1|mean 2|mean 3|mean 4|
|-----|--------|------|------|------|------|
|1    |digging hole|tillage|chisel plough |drill|trowel|
|2    |sowing seeds|through belt drives|herd feeder|hopper|sieve outlet|

Concept design

design 1

|sl.no|components|
|-----|----------|
|1|tillage|
|2|belt drives|

![](https://github.com/m-division-2018-2019/Team-10/blob/master/concept.jpg)

Design 2

|sl.no|components|

![](https://github.com/m-division-2018-2019/Team-10/blob/master/con1.jpg)

Design 3

|sl.no|components|
|-----|----------|
|1|sieve tubes|
|2|spade|

![](https://github.com/m-division-2018-2019/Team-10/blob/master/con2.jpg)

Design 4:
|sl.no|components|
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
|               | Cost|        |    +         | simple design
|               | Wireless communication|  -      |       bluetooth is better than nfc      |


|Design Idea no.|Objective|score given|Justification|
|---------------|---------|-----------|-------------|
|4             |Sowing seeds|   ++     |      includes separate systems for digging, inserting      |
|               | All Terrain|    ++    |        includes 3 sided track system     |
|               |  Good storage|    ++    |      separate chamber for seeds       |
|               | Cost|  ---      |      different systems makes it considerably expensive     |
|               | Wireless communication |   -     |      zigbee is better than bluetooth       |












