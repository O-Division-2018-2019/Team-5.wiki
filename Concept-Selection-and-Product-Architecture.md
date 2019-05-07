 # Prioritized Objectives
1. Playing pleasant music
1. Ability to switch tunes
1. Entertaining
1. User-friendly
1. Safety

# Weights assigned to prioritized objectives
|**Objectives**|**Weightage**|
|--------------|-------------|
|Playing pleasant music|8|
|Ability to switch tunes|6|
|Entertaining|5|
|User-friendly|4|
|Safety|2|

# PUGH Chart
|**Objectives**|**Weightage**|**Design Idea 1**|**Design Idea 2**|**Design Idea 3**|**Design Idea 4**|
|--------------|-------------|-----------------|-----------------|-----------------|-----------------|
|**Playing pleasant music**|8|Datum|+|--|-|
|**Ability to switch tunes**|6|Datum|--|--|++|
|**Entertaining**|5|Datum|+|++|-|
|**User-friendly**|4|Datum|-|++|+|
|**Safety**|2|Datum|-|+|--|
|**+Score**|0|0|13|20|16|
|**-Score**|0|0|18|28|17|
|**Total**|0|0|-5|-8|-1|

##  The Best Concept selected is: Design Idea 1

# Justifications:

|**Design Idea 2**|**Objective**|**Score given**|**Justification**|
|-----------------|-------------|---------------|-----------------|
||**Playing pleasant music**|+8|It can play a drum with two drumsticks at a time|
||**Ability to switch tunes**|-12|Motion of stick using DC and string isn't feasible enough to change quickly|
||**Entertaining**|+5|It can play high beats easily|
||**User-friendly**|-4|DC motor can't change tune quickly|
||**Safety**|-2|Strings and springs are not safe to use| 

|**Design Idea 3**|**Objective**|**Score given**|**Justification**|
|-----------------|-------------|---------------|-----------------|
||**Playing pleasant music**|-16|Giving tunes with gestures is difficult|
||**Ability to switch tunes**|-12|User have to give tune with hand which is not so easy to be given so it'll not be quick enough to change|
||**Entertaining**|+10|It is intuitive, so it will be more entertaining|
||**User-friendly**|+8|User can control input easily|
||**Safety**|+2|Design 1(Datum) has springs, so comparatively design 3 is safer than design 1|

|**Design Idea 4**|**Objective**|**Score given**|**Justification**|
|-----------------|-------------|---------------|-----------------|
||**Playing pleasant music**|-8|As the speed of magnet is high it may produce high pitch tunes which will not be pleasant|
||**Ability to switch tunes**|+12|Changing direction of current in solenoid is very quick and easy|
||**Entertaining**|-5|High pitch sounds will not be entertaining|
||**User-friendly**|+4|Operating speed of bot is higher compared to that of one in design 1 |
||**Safety**|-4|Static currents may form on surface of the drum which is not safe| 


## Selected design is Design idea 1.

## Clustering of sub-function and function in to sub-system in function tree
![](https://user-images.githubusercontent.com/47116049/53742275-4858d380-3ebe-11e9-9879-46a3d2a11a0e.jpg)

## Identified Sub Systems list

|**Sl.No**|Sub System name|
|---------|---------------|
|1|Data Flow ||
|2|Digital Indication||
|3|Articulation||


## Functional Tree vs Component Hierarchy








## Sub-System Interactions Details Table


|Sub system 1|Sub system 2|Sub system3|
|-|-----------|-----------|
|Energy Interaction|Yes|No|
|Data Interaction|Yes|Yes|No|
|Material Interaction|No|No|
|Spatial Interaction|No|No|

Explanation: When the user turns the bot on an LED glows so there is energy interaction between sub system 1 and 2. Based on the input given by the user there is production of sound so, there is data interaction between sub system 1 and 2. Music is played based on the input given by the user in the form of data so there is data interaction between subsystem 1 and 3.
















|Sub system 2|Sub system 1|Sub system3|
|-|-----------|-----------|
|Energy Interaction|Yes|Yes|
|Data Interaction|Yes|Yes|
|Material Interaction|No|No|
|Spatial Interaction|No|No|

Explanation: Electricity flows from sub system 2 to 3 directly, so there is energy interaction between subsystem 2 and 3. There is flow of data from sub system 1 to 3 through 2, so there is data interaction between sub system 2 and 3.






|Sub system 3|Sub system 1|Sub system2|
|-|-----------|-----------|
|Energy Interaction|No|Yes|
|Data Interaction|Yes|Yes|
|Material Interaction|No|No|
|Spatial Interaction|No|No|


Explanation: There is flow of data from subsystem 1 to three through 2, so there is data interaction between sub system 2 and 3. Music is played based on the input data given, so there is data interaction betrween sub system 1 and 3.



 













