# Índice

* [RF0: Turn On/Off Lamps](#rf0-turn-onoff-lamps)  
* [RF1: Read Lamp State](#rf1-read-lamp-state)  
* [RF2: Turn On/Off Presence Sensor](#rf2-turn-onoff-presence-sensor)
* [RF3: Read Presence Sensor State](#rf3-read-presence-sensor-state)

# Return Description

All responses *MUST* follow the same pattern:

{  
"response" : "200", *http status*   
"error": "Error message", *in case of error*  
"state" : "0", *in case of GET*   
}

# PATH Description

### RF0: Turn On/Off Lamps

* **PATH**: /api/lampadas/\<id\>  
* **POST**:  
**PARAMETERS**:  
{  
"option": STRING  
}  
* **RESPONSES**:
    * **200**: *Lamp modified*  
    * **400**: *Invalid Arguments*  
**PARAMETERS**:  
{  
"response": INT REQUIRE   
"error": STRING  
}  

### RF1: Read Lamp State

* **PATH**: /api/lampadas/\<id\> 
* **GET**:  
    * **RESPONSES**:
     * **200**: *Returns the state of the lamp with id = \<id\>*
     * **400**: *Invalid Lamp Id*

### RF2: Turn On/Off Presence Sensor

* **PATH**: /api/presenca  
* **POST**:  
**PARAMETERS**:  
{  
"option": STRING  
}  
* **RESPONSES**:
    * **200**: *Presence Sensor modified*  
    * **400**: *Invalid Arguments*  
**PARAMETERS**:  
{  
"response": INT REQUIRE   
"error": STRING  
}  

### RF3: Read Presence Sensor State

* **PATH**: /api/presenca   
* **GET**:  
    * **RESPONSES**:
     * **200**: *Returns the state of the Presence Sensor*
     * **400**: *Unexpected error*