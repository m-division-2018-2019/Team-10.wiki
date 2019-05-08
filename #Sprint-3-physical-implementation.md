## SUBSYSTEM : SEED SOWING
## FABRICATION PLAN :
We have used auger to dig hole in the soil and robotic arm to sow seeds into the holes. We have also used a bucket to fill holes.
## INTERACTION ASPECT DETAILS:
There is a spatial interaction between robotic arm, auger and bucket with chassis part. Data interaction is present between communication system and auger.
## SUBSYSTEM PHOTO:  
![](https://github.com/m-division-2018-2019/Team-10/blob/master/BOT.jpg)
## PROGRAM:
`
 #include<SoftwareSerial.h>
 #include<Servo.h>
 Servo servo1,servo2;
 intpos;
 char c;
 void setup() 
 {
   intpos=0;
   servo1.attach(6);
   servo2.attach(5);
   servo1.write(0);
   servo2.write(0);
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
  else if(c=='7')
  {
    digitalWrite(4,HIGH);
    digitalWrite(5,LOW);
    Serial.println("DIGGING CW"); 
  }
  else if(c=='8')
  {
    digitalWrite(4,LOW);
    digitalWrite(5,HIGH);
    Serial.println("DIGGING ACW"); 
  }
   else if(c=='9')
  {
    digitalWrite(4,LOW);
    digitalWrite(5,LOW);
    Serial.println("DIGGING stop"); 
  }
  else if(c=='12')
  {
    digitalWrite(6,HIGH);
    digitalWrite(7,LOW);
  }
  else if(c=='13')
  {
    digitalWrite(6,LOW);
    digitalWrite(7,HIGH);
  }
 {
  for (pos = 0; pos<= 180; pos += 1)
     { // goes from 0 degrees to 180 degrees
       // in steps of 1 degree
       servo1.write(pos);              // tell servo to go to position in variable 'pos'
        delay(15); 
     }                      
 
  for (pos = 180; pos>= 0; pos -= 1) 
      { // goes from 180 degrees to 0 degrees
        servo2.write(pos);              // tell servo to go to position in variable 'pos'
        delay(15);                       // waits 15ms for the servo to reach the position
      }
  for (pos = 180; pos>= 0; pos -= 1) 
       { // goes from 180 degrees to 0 degrees
         servo1.write(pos);              // tell servo to go to position in variable 'pos'
         delay(15);                       // waits 15ms for the servo to reach the position
       }
   for (pos = 0; pos<= 180; pos += 1) 
        { // goes from 0 degrees to 180 degrees
         // in steps of 1 degree
         servo2.write(pos);              // tell servo to go to position in variable 'pos'
         delay(15);                       // waits 15ms for the servo to reach the position
        }
  }
}
`
##FUNCTIONALITY TEST REPORT
The bot is able to dig the holes  and sow the seeds into the holes through robotic arm. Then holes are filled by bucket.  