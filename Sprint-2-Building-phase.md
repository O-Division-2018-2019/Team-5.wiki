## Sub system name:  
## **DIGITAL INDICATION**
 ## Fabrication plan:  
*   LED  
*   Arduino  
*   Jumper wires  
*   Piezo buzzer  
*   Breadboard  
*   Resistor  
LED is connected to arduino through jumper wires. Piezo buzzer with 10 ohm resistor is connected to arduino via breadboard.
## Interaction aspect details:  
When the user turns the bot on an LED glows so there is energy interaction between this sub system and data flow sub system. Based on the input given by the user there is production of sound so, there is data interaction between data flow sub system and this sub system.  
When tune is changed there is sound indication given by the piezo buzzer so there is sound energy interaction between data flow sub system and this sub system.



## Program:
### Sound indication program:  
 int piezoPin=8;  
 void setup() {  
 }  
 void loop() {  
 tone(piezoPin, 1000, 500);  
 delay(1000);  
 }  

 ### LED indication program:  
 void setup {  
 pinMode(13,OUTPUT);  
 digitalWrite(13,HIGH);  
 delay(2000);  
 digitalWrite(13,LOW);  
 delay(1000);  
 }  
## Built sub system photo:
* **LED**
![](https://user-images.githubusercontent.com/47130878/57239532-c7e35a00-7049-11e9-8003-0ff7803fb21d.jpg)  


* **Buzzer**  
![](https://user-images.githubusercontent.com/47130878/57239540-cdd93b00-7049-11e9-811c-a5621140e2be.jpg)
