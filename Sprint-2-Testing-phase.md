1. # Subsystem name:Digital Indication
# Fabrication plan:
# Interaction aspect details:

# Program:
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
