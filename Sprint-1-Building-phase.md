## Sub system name:
## **ARTICULATION**
## Fabrication plan:  
*  8-mm foam sheet
*  Nuts and Bolts
*  Metal Stud
*  L-clamps
*  Acrylic sheet according to 3D design
*  Bass drum
*  High tom
*  Drumsticks(2)
*  DC motors(2)
* Spring
 
The two drums Bass drum and High tom are fixed vertically on a foam sheet using thin strips of acrylic sheet through nuts and bolts.Stud is inserted in the drumstick and is attached to acrylic sheet.Cam is fixed to the shaft of DC motor which rotates and controls the backward movement of the drumstick.A spring is attached to the drumstick which makes the drumstick to hit the drum.

## Interaction aspect details:

Music is played based on the input given by the user in the form of data so there is data interaction between the data flow subsystem and this subsystem.Electricity flows from the digital indication subsystem to this subsystem so there is energy interaction between these sub systems.

## Program:
int i;  
void setup() {  
  pinMode(4,OUTPUT);  
pinMode(5,OUTPUT);  
pinMode(6,OUTPUT);  
pinMode(7,OUTPUT);  
Serial.begin(9600);    
}  

void loop() {  
char data=Serial.read();  
if(data=='1')  
{    
  for(i=0;i<10;i++)  
{  
  digitalWrite(4,LOW);  
digitalWrite(5,HIGH);  
digitalWrite(6,LOW);  
digitalWrite(7,LOW);  
delay(200);  
digitalWrite(4,LOW);  
digitalWrite(5,LOW);  
digitalWrite(6,LOW);  
digitalWrite(7,HIGH);  
delay(200);  
digitalWrite(6,LOW);  
digitalWrite(7,HIGH);  
digitalWrite(4,LOW);   
digitalWrite(5,HIGH);   
delay(200);  
digitalWrite(4,LOW);  
digitalWrite(5,LOW);  
digitalWrite(6,LOW);  
digitalWrite(7,LOW);  
delay(200);  
};  
}  
if(data=='2')  
{       
  for(i=0;i<10;i++)  
  {  
  digitalWrite(4,LOW);  
  digitalWrite(5,HIGH);  
  digitalWrite(6,LOW);  
  digitalWrite(7,HIGH);  
  delay(200);  
  digitalWrite(4,LOW);  
  digitalWrite(5,HIGH);  
  digitalWrite(6,LOW);  
  digitalWrite(7,LOW);  
  delay(400);  
  digitalWrite(4,LOW);  
  digitalWrite(5,HIGH);  
  digitalWrite(6,LOW);  
  digitalWrite(7,HIGH);  
  delay(200);  
  digitalWrite(4,LOW);  
  digitalWrite(5,LOW);  
  digitalWrite(6,LOW);  
  digitalWrite(7,HIGH);   
  delay(400);  
}  
}  
}  
## Built sub system photo:    
* **HIGH TOM**  
![](https://user-images.githubusercontent.com/47130878/57234187-bf852200-703d-11e9-90da-39d2a815a2f3.jpg)      
![](https://user-images.githubusercontent.com/47130878/57234181-bd22c800-703d-11e9-8f35-8deb1845eca0.jpg)    
* **BASS DRUM**  
![](https://user-images.githubusercontent.com/47130878/57234205-c875f380-703d-11e9-84d6-99c8427b8b63.jpg)    
![](https://user-images.githubusercontent.com/47130878/57234189-c1e77c00-703d-11e9-8e80-962ccc1b47ff.jpg)    
