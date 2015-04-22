## User creation
* URI : **/user/?**
* Method : **PUT**
* body : 
```javascript
{
      "login" : "user_login",        // Required
      "password" : "user_password",  // Required
      "email" : "user@mail.net",     // Required
      "name" : "optional name"       // Optional
}
```
### Exemple request
**Request :**

URI : 
``/user``

Body : 
```javascript
{
      "login" : "test",
      "password" : "test",
      "email" : "test@test.net",
      "name" : "optional name"
}
```

**Response :**
```json
{
    "error": false,
    "code": 200,
    "data": {
        "id": "2",
        "login": "test",
        "mail": "test@test.net",
        "name": null,
        "credentials": "1"
    }
}
```

## User informations 
* URI : **/user/{id}/?**
* Method : **GET**

### Exemple request
**Request :**

URI :  
``/user/2``

**Response :**
```json
{
    "error": false,
    "code": 200,
    "data": {
        "id": "2",
        "login": "test",
        "mail": "test@test.net",
        "name": null,
        "credentials": "1"
    }
}
```