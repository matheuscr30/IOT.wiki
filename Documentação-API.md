# Índice

* [RF0: Turn On/Off Lamps](#rf0-turn-onoff-lamps)  
* [RF1: Register/View User](#rf1-registerview-user)  
* [RF2: Modify User](#rf2-modify-user)
* [RF3: Register/View Books](#rf3-registerview-books)
* [RF4: Update/read books](#rf4-updateread-books)

# Return Description

All responses *MUST* follow the same pattern:

{  
"response" : "200", *http status*   
"error": "Error message", *in case of error*  
"state" : "0", *
}

# PATH Description

### RF0: Turn On/Off Lamps

* **PATH**: /api/lampadas/\<id\>  
* **GET**:  
**PARAMETERS**:  
{  
"email": STRING,  
"password": STRING  
}  
* **RESPONSES**:
    * **200**: *Authe*  
**PARAMETERS**:  
{  
"token": STRING  
}  
    * **401**: *User not authenticated*  
    * **500**: *Unexpected error*

### RF1: Register/View User

* **DESCRIPTION**: Register user, if the registration is complete is scored in gamefication.  
* **PATH**: /api/v1/users  
* **GET**:  
    * **Authetication Required**  
    * **RESPONSES**:
     * **200**: *Returns all users*
     * **401**: *You are not authorized to access this area*
* **POST**:  
**PARAMETERS**:  
{  
"name": STRING,	*required*  
"email": STRING, *required*  
"password": STRING, *required*  
"city": STRING,  
"phone": STRING  
}  
    * **RESPONSES**:  
     * **201**: *User registered successfully*  
     * **409**: *User already exists*  
     * **503**: *Could'nt complete the request*  

**PARAMETERS**:  
{  
ReturnUser  
}  
     * **201**: *User registered successfully*  
     * **409**: *User already exists*  
     * **503**: *Couldn’t complete the request*

### RF2: Modify User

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

### RF3: Register/View Books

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