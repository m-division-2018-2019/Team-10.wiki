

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
char c;
void setup() 
{
  pinMode(8,OUTPUT);
  pinMode(9,OUTPUT);
  pinMode(3,OUTPUT);
  pinMode(2,OUTPUT);
  Serial.begin(9600);
}
void loop() 
{
  // put your main code here, to run repeatedly:
  c=Serial.read();
  if(c=='3')
  {
    digitalWrite(8,HIGH);
    digitalWrite(9,LOW);
    digitalWrite(3,LOW);  
    digitalWrite(2,HIGH);
    Serial.println("forward");
  }
  else if(c=='4')
  {
    digitalWrite(8,LOW);
    digitalWrite(9,HIGH);
    digitalWrite(3,HIGH);
    digitalWrite(2,LOW);
    Serial.println("reverse");  
  }
  else if(c=='6')
  {
    digitalWrite(8,HIGH);
    digitalWrite(9,LOW);
    digitalWrite(3,HIGH);
    digitalWrite(2,LOW);
    Serial.println("left"); 
  }
   else if(c=='5')
  {
    digitalWrite(8,LOW);
    digitalWrite(9,HIGH);
    digitalWrite(3,LOW);
    digitalWrite(2,HIGH);
    Serial.println("right"); 
  }
  else if(c=='2')
  {
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
    digitalWrite(3,LOW);
    digitalWrite(2,LOW);
    Serial.println("stop"); 
  }
  else if(c=='1')
  {
    digitalWrite(8,HIGH);
    digitalWrite(9,HIGH);
    digitalWrite(3,HIGH);
    digitalWrite(2,HIGH);
    Serial.println("start"); 
  }
   else if(c=='7’)
  {
    digitalWrite(10,HIGH);
    digitalWrite(11,LOW);
    Serial.println("Digging clockwise"); 
  }
  else if(c=='8’)
  {
     digitalWrite(10,LOW);
     digitalWrite(11,HIGH);
     Serial.println("Digging anticlockwise"); 
  }
  else if(c==’9’)
  {
    digitalWrite(10,LOW);
    digitalWrite(11,LOW);
    Serial.println("Digging stop"); 
}
}



### FUNCTIONALITY TEST REPORT:

> The Bot is able to move according to the instructions(forwards, backwards, leftwards, rightwards) given from the Bluetooth App.
