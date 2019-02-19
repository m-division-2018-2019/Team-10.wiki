## PROBLEM DEFINITION:

> Design a robot that will _**sow all types of seeds.**_ The robot should be an _**all-terrain machine**_ that will work in all types of grounds. The robot should have a _**long range, wireless and non-conventional**_ remote control system. The complete robot should not cost more than _**Rs. 5000.**_ The robot should _**work for a long time**_ in one cycle and should have a _**robust design**_ to handle all physical situations easily. The _**dimensions**_ of the robot should not exceed _**1m x 0.3m x 0.3m**_ (L x B x H). The robot should be completed _**within 4th MAY 2019.**_ The robot should have a _**min. operational range of 3 meters.**_ The robot should feature _**separate compartments**_ for seeds and water and a separate body performing the sowing. The robot should _**perform**_ the following tasks:
* _**DIG**_ - _**A hole**_ of a general size to fit almost all types of seeds.

* _**INSERT**_ - Seeds _**one at a time**_ in to the hole.

* _**FILL**_ - _**The hole**_ after putting the seed inside the hole.

* _**WATER**_ - _**The seed**_ a little bit.

* _**BROADCAST**_ - _**What's happening around**_ and/or _**its actions**_ to accordingly monitor it.


***


List the _**inputs**_ and _**outputs**_ of the system and represent _**BLACK BOX MODEL**_:


***


|SERIAL NO.|INPUTS|OUTPUTS|
|----------|------|-------|
|**01.**|_**ELECTRICITY**_ -> **[Energy]**|_**Rotation**_ of Wheels, _**Rectilinear movement**_ of Robot and _**Dissipated**_ Heat. -> **[Energy]**|
|**02.**|_**SEEDS**_ and _**WATER**_ -> **[Material]**|_**Seeds**_ and _**Water**_. -> **[Material]**|
|**03.**|_**GESTURES**_ -> **[Data]**|_**Digital signals**_ to Arduino micro-controller. -> **[Data]**|

https://github.com/m-division-2018-2019/Team-10/blob/master/B_BOX_REP.PNG


***


## GLASS BOX REPRESENTATION:

### List the functions of the system:

**01.** _**DIG**_ - _**A hole**_ of a general size to fit almost all types of seeds.

**02.** _**INSERT**_ - Seeds _**one at a time**_ in to the hole.

**03.** _**FILL**_ - _**The hole**_ after putting the seed inside the hole.

**04.** _**WATER**_ - _**The seed**_ a little bit.

**05.** _**BROADCAST**_ - _**What's happening around**_ and/or _**its actions**_ to accordingly monitor it.

**06.** _**COMMUNICATE**_ - _**Receive**_ instructions via _**gestures,**_ _**capture**_ surroundings using _**a camera**_ and _**broadcast**_ the same using a _**transceiver.**_

**07.** _**MOVEMENT**_ - _**Traverse**_ across the region to _**sow**_ the seeds.


***


Write the _**GLASS BOX**_ representation of the system in terms of _**functional blocks**_ (_requirements in the system with respect to **user actions.**_)



















Morphological chart


|sl no|function|mean 1|mean 2|mean 3|mean 4|
|-----|--------|------|------|------|------|
|1    |
|2    |
|3    |
|4    |
