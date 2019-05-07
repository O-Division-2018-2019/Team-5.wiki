# Conceptual Design
## Problem Definition

Design a robot which should be able to produce pleasant music with drums using drumsticks at an event in KLETECH to entertain the audience. The robot should be able to switch between tunes quickly and it should also be safe and user-friendly. It should work continuously for 3 hours at a stretch. The dimensions of the bot should be 1x1x1(in feet) and the dimensions of the drums should be less than 2x1x1(in feet). It should use two drums to play the music and should be ready within three months, within the budget of Rs.5000. The bot should have a bass drum and a high tom, it should play tunes selected by the user, it should be able to perform high beats and drum rolls The bot should give an indicating sound when a tune is changed.

## Black Box
![](https://user-images.githubusercontent.com/47116049/53742002-a46f2800-3ebd-11e9-9555-31686d0258ef.jpg)

## List of Main Functions of the System
1. Playing tunes.
1. Sound indication.
1. Ability to play bass drum and high tom.
1. Perform beats and drum rolls.
1. LED indication.

## User Interaction-System Behavior
|User|System|
|----|------|
|Connecting to a power source|Device gets started.|
||An LED glows indicating that the device has started.|
|Connecting the bot with input source|Establishes a connection and gets ready to take command.|
|Send tune in the form of signal|Receives the signal.|
||Processes and validates the signal.|
||Identifies the signal/tune to be played.|
||Identifies whether music is being played or not, if being played indicates a sound, else doesn't.|
||According to the beats in the tune the bot hits the high tom and the bass drum with the drumsticks, to produce beats and drum rolls.|

## Functional Tree
![](https://user-images.githubusercontent.com/47116049/53742150-fadc6680-3ebd-11e9-852d-633b5516ce77.jpg)

## Glass Box
![](https://user-images.githubusercontent.com/47116049/53742211-23646080-3ebe-11e9-9c7f-50fe79bf0ee3.jpg)

## Morphological Chart
|Sl.no.|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|------|--------|------|------|------|------|
|1.|Connecting bot with source|Bluetooth|WiFi|USB cable||
|2.|Sending and receiving signals|Bluetooth|IR|USB cable|Transponder prosthetic sensor|
|3.|Indicating sound|Small speakers|IC melody|Sound transducer||
|4.|Movement of drumsticks|Cam mechanism|Spring and string|Coded servo motor|Electromagnetic induction|

## Component Hierarchy
![ch](https://user-images.githubusercontent.com/47130748/57304981-eb67dc80-70fd-11e9-9c3f-6e02924599de.PNG)