## User creation
* URI : **/user/?**
* Method : **PUT**

## User informations
* URI : **/user/{id}/?**
* Method : **GET**

### Exemple request
Request : 
``/user/1``

Response :
```json
{
    "error": false,
    "code": 200,
    "data": {
        "id": "2",
        "login": "test",
        "mail": "test@test.fr",
        "name": null,
        "credentials": "0"
    }
}
```