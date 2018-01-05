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
"state" : "0", *in case of GET"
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
     * **200**: *Returns the state of the lamp with id = <id>*
     * **400**: *Invalid Lamp Id*

### RF2: Turn On/Off Presence Sensor

* **DESCRIPTION**: *Modifies any field in a user's registry*  
* **PATH**: /api/v1/users/\<id\>  
* **GET**:  
    * **Authentication Required**  
    * **RESPONSES**:  
     * **200**: *Returns the user with id = \<id\> or null*  
**PARAMETERS**:  
{  
ReturnUser  
}  
     * **404**: *The object you are looking for was not found*
* **PUT**:  
    * **Authentication Required**  
**PARAMETERS**:  
{  
ModifyUser  
}  
    * **RESPONSES**:  
     * **200**: *Modified user*  
**PARAMETERS**:  
{  
ReturnUser  
}  
     * **401**: *You are not authorized to access this area*  
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected error*  
* **DELETE**:  
    * **Authentication Required**
    * **RESPONSES**:  
     * **204**: *User removed*  
     * **401**: *You are not authorized to access this area*  
     * **404**: *The object you are looking for was not found*

### RF3: Read Presence Sensor State

* **PATH**: /api/v1/books  
* **GET**:  
**PARAMETERS**:  
{  
'title': STRING,  
'subtitle': STRING,  
'isbn10': STRING,  
'isbn13': STRING,  
'authors': LIST(**STRING**),  
'publisher': STRING,  
'publisherDate': STRING,  
'categories': LIST(**STRING**),  
'edition': INTEGER,  
'year': INTEGER,  
'language': STRING,  
'user_id': INTEGER,  
'organization_id': INTEGER,  
'loan': STRING,    **Anything written here will make him search for books that are borrowed**  
}  
    * **RESPONSES**:  
     * **200**: *All the books on the platform were returned or all those that meet the parameters passed to the search*  
**PARAMETERS**:  
{  
Book  
}  
     * **500**: *Unexpected error*  
* **POST**:  
    * **Authentication Required**  
**PARAMETERS**:  
{  
'title': STRING,  
'subtitle': STRING,  
'isbn10': STRING,  
'isbn13': STRING,  
'avatarBase64': STRING,  
'avatarUrl': STRING,  
'synopsis': STRING,  
'publisher': STRING,  
'publisherDate': STRING,  
'description': STRING,  
'authors': LIST(**STRING**),  
'categories': LIST(**STRING**),  
'edition': INTEGER,  
'year': INTEGER,  
'language': STRING,  
'user_id': INTEGER,  
'organization_id': INTEGER,  
}  
    * **RESPONSES**:  
     * **200**: *Book created successfully*  
**PARAMETERS**:  
{  
Book  
}  
     * **300**: *ISBN not found*  
     * **409**: *Book already exists*  
     * **500**: *Unexpected error*