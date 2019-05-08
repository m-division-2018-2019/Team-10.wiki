

## SPRINT 01: _MOVEMENT_:

### FABRICATION PLAN:

* We have used **6 DC motors of 60 RPM.**
* Motors are **attached to customized wooden brackets** and then **connected** to chassis through **links of acrylic sheets.**

### INTERACTION DETAILS:

* There is **Data Interaction** between the **Communication System** and the **Movement System** and the **Sowing System** using **Bluetooth Module.**
* There is **Spatial Interaction** between the **Movement Unit, Earth Auger, Robotic Arm and the Excavator Bucket.**
* There is **Energy Interaction** between **all the 3 subsystems.**

### SUBSYSTEM PHOTO:

![](https://github.com/m-division-2018-2019/Team-10/blob/master/git.jpg)

![](https://github.com/m-division-2018-2019/Team-10/blob/master/git1.jpg)

### PROGRAM:

void forward()
{    
    digitalWrite(2,HIGH);
    digitalWrite(3,LOW);
    digitalWrite(8,HIGH);
    digitalWrite(9,LOW);
}
void backward()
{
    digitalWrite(2,LOW);
    digitalWrite(3,HIGH);
    digitalWrite(8,LOW);
    digitalWrite(9,HIGH);
}
void right()
{
    digitalWrite(2,HIGH);
    digitalWrite(3,LOW);
    digitalWrite(8,LOW);
    digitalWrite(9,HIGH);
}
void left()
{
    digitalWrite(2,LOW);
    digitalWrite(3,HIGH);
    digitalWrite(8,HIGH);
    digitalWrite(9,LOW);
}
void stop1()
{
    digitalWrite(2,LOW);
    digitalWrite(3,LOW);
    digitalWrite(4,LOW);
    digitalWrite(5,LOW);
    digitalWrite(6,LOW);
    digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
}
void setup() 
{
  Serial.begin(9600);
  pinMode(2,OUTPUT);
  pinMode(3,OUTPUT);
  pinMode(8,OUTPUT);
  pinMode(9,OUTPUT);
  stop1();
}

void loop() 
{
    while(Serial.available())
    {
        char data=Serial.read();
        if(data=='1')
        {
            Serial.println("FORWARDS.");
            forward();
         }
        else if(data=='2')
        {
            Serial.println("BACKWARDS.");
            backward();
        }
        else if (data=='4')
        {
            Serial.println("RIGHTWARDS.");
            right();
        }
        else if (data=='3')
        {
          Serial.println("LEFTWARDS.");
            left();
        }
        else if(data=='0')
         {
            Serial.println("STOP.");
            stop1();
          } 
    }
}

### FUNCTIONALITY TEST REPORT:

> The Bot is able to move according to the instructions(forwards, backwards, leftwards, rightwards) given from the Bluetooth App.
