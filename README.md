# Hi , I am Faiza Shafeeq 
Computer.Robo Teacher | Python Developer
I teach Robotics to students.
### Grade 7 - Servo Motor + Potentiometer

Pot Middle = A0, Servo = D9, Red = 5V, Black = GND
'''cpp
#include <Servo.h>
Servo myServo;
void setup(){ myServo.attach(9); }
void loop(){
int val = analogRead(A0);
myServo.write(map(val, 0, 1023, 0, 180));
delay(15);
}
'



