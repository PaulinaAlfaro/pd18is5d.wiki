Bienvenido a la wiki de pd18is5d!

# User API

## GET

```
GET /user
```

Retorna todos los usuarios

#### Respuesta
Status: 200 OK

    [
        {
            "lastName": "Last",
            "name": "User",
            "fullName": "User Last",
            "id": 7,
            "userName": "user",
            "email": "user@mail.com",
            "isValidator": false
        },
        {
            "lastName": "Admin",
            "name": "Root 3",
            "fullName": "Root 3 Admin",
            "id": 11,
            "userName": "root3",
            "email": "user2@mail.com",
            "isValidator": false
        }
    ]

#

```
GET /user?id=:int
```
Retorna un usuario en especifico

#### Parametros

| Parametro | Tipo    | Descripcion                                                         |
| :-------- | :------ | :------------------------------------------------------------------ |
| **id**    | Integer | Especifica el id del usuario del que se desea recuperar informacion |

#### Respuesta
Status: 200 OK

    {
        "lastName": "Admin",
        "name": "Root",
        "fullName": "Root Admin",
        "id": 3,
        "userName": "root",
        "email": "root@su.all",
        "isValidator": true
    }

Status: 404 Not Found

    {
        "error": "No se encontro usuario con el ID especificado"
    }

## POST

```
POST /user
```
Almacena los datos de un nuevo usario

**BODY**

    {
        "name": "Root",
        "userName": "root",
        "lastName": "Admin",
        "pass": "root",
        "email": "root@admin.sh"
    }

Todos las propieades son requeridas.