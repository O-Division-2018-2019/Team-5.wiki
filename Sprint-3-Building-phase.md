## Sub System Name:  
## **DATA FLOW**
## Fabrication Plan  
* Arduino
* Breadboard
* Jumper wires
* 2 channel relay
* Bluetooth module
* 3mm Foam sheet (45*40)cm
* Hinges 
* Nuts and Bolts   
* L-Clamps  
Connections are made as per the circuit diagram.Casing of the components is done using foam sheet, hinges, clamps, nuts and bolts  
  
## Interaction aspect details:
When the user turns the bot on an LED glows so there is energy interaction between this sub system  and digital indication sub system. Based on the input given by the user there is production of sound so, there is data interaction between this sub system and digital indication sub system. Music is played based on the input given by the user in the form of data so there is data interaction between this sub system and articulation sub system.

  
## Program:  

int piezoPin=8;

int i;

void setup() 
{
  // put your setup code here, to run once:

  pinMode(4,OUTPUT);

pinMode(5,OUTPUT);

pinMode(6,OUTPUT);

pinMode(7,OUTPUT);

Serial.begin(9600);

pinMode(13,OUTPUT);

digitalWrite(13,HIGH);

delay(2000);

digitalWrite(13,LOW);

delay(1000);

}

void loop() {
  // put your main code here, to run repeatedly:

char data=Serial.read();

if(data=='1')

{

  tone(piezoPin, 1000, 500);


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
 
 tone(piezoPin, 1000, 500);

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


## Built Sub system photo:  
![](https://user-images.githubusercontent.com/47130878/57273977-4de9ba00-70b7-11e9-8b18-dddcb5f9b10d.jpg)

