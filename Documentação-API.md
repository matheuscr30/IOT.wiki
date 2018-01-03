# Índice

* [RF0: User authentication](#rf0-user-authentication)  
* [RF1: Register/View User](#rf1-registerview-user)  
* [RF2: Modify User](#rf2-modify-user)
* [RF3: Register/View Books](#rf3-registerview-books)
* [RF4: Update/read books](#rf4-updateread-books)
* [RF5: Create/read organizations](#rf5-createread-organizations)
* [RF6: Update/read organization](#rf6-updateread-organization)
* [RF7: Verify book’s availability](#rf7-verify-books-availability)
* [RF8: Request a book loan](#rf8-request-a-book-loan)
* [RF9: Respond to a request](#rf9-respond-to-a-request)
* [RF10: Book’s return](#rf10-books-return)
* [RF11: Request change of return date](#rf11-request-change-of-return-date)
* [RF12: Respond to change of return date](#rf12-respond-to-change-of-return-date)
* [RF13: Create user’s feedbacks](#rf13-create-users-feedbacks)
* [RF14: Read/Delete user’s feedbacks](#rf14-readdelete-users-feedbacks)
* [RF15: Create/read user’s wishlist](#rf15-createread-users-wishlist)

# Definições

**ReturnUser**:  
{  
"name": STRING,  
"email": STRING,  
"city": STRING,  
"phone": STRING,  
"avatar": ?,  
"organization": **Organization**  
}

**ModifyUser**:  
{  
"name": STRING, *required*  
"email": STRING, *required*  
"password": STRING, *required*  
"city": STRING,    
"phone": STRING,  
"avatar": ?  
}

**Organization**:  
{  
"name": STRING, *required*  
"description": STRING,  
"email" STRING,
"managers": LIST(**User**) *list of ID’s to receive*  
}

**Book**:  
{  
"title": STRING, *required*  
"subtitle: STRING,  
"isbn10": STRING,  
"isbn13": STRING,  
"avatarBase64": STRING,  
"avatarUrl": STRING,  
"synopsis": STRING,  
"publisher": STRING, *required*  
"publisherDate": STRING,  
"description": STRING,
"authors": LIST(**STRING**),  
"categories": LIST(**STRING**),  
"edition": INTEGER,  
"year": INTEGER,  
"language": STRING,   
"user_id": INTEGER,  
"organization_id": INTEGER,  
}

**Feedback**:  
{  
"transaction_id": INTEGER, *book return transaction id (required)*  
"user": choice {"Owner", "User"}, *user type (required)*  
"user_evaluation": INTEGER, *required*  
"time_evaluation": INTEGER,  
"book_evaluation": INTEGER,  
"interaction_evaluation": INTEGER,  
"comments": STRING  
}

**Wish**:  
{  
"id": INTEGER,  
"isbn10": STRING,  
"isbn13": STRING,  
"title": STRING  
}

# Return Description

All responses *MUST* follow the same pattern:

{  
"message": "Error message", *in case of error*  
"data": {} / []  
}

# PATH Description

### RF0: User authentication

* **PATH**: /api/v1/tokens  
* **GET**:  
**PARAMETERS**:  
{  
"email": STRING,  
"password": STRING  
}  
* **RESPONSES**:
    * **200**: *Authenticated*  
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