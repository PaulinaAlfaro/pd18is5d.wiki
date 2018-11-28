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
# Repository API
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

| Parametro | Tipo    | Descripcion                                                             |
| :-------- | :------ | :---------------------------------------------------------------------- |
| **id**    | Integer | Especifica el id del repositorio del que se desea recuperar informacion |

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
POST /repository
```
Almacena los datos de un nuevo repositorio.

**BODY**

    {
        "name": "Blues",
        "description": "Blues is a music genre and musical form originated in the Deep South of the United States around the 1870s. The genre developed from roots, and spirituals. Blues incorporated spirituals, work songs, field hollers, shouts, chants, and rhymed simple narrative ballads. The blues form, ubiquitous in jazz, rhythm and blues and rock and roll, is characterized by the call-and-response pattern, the blues scale and specific chord progressions, of which the twelve-bar blues is the most common.",
        "url": "https://en.wikipedia.org/wiki/Blues",
        "categoryId": 3
    }

Todos las propieades son requeridas.

#### Respuesta

Status: 200 OK

    {
        "aprobed": 1,
        "name": "Blues",
        "description": "Blues is a music genre and musical form originated in the Deep South of the United States around the 1870s. The genre developed from roots, and spirituals. Blues incorporated spirituals, work songs, field hollers, shouts, chants, and rhymed simple narrative ballads. The blues form, ubiquitous in jazz, rhythm and blues and rock and roll, is characterized by the call-and-response pattern, the blues scale and specific chord progressions, of which the twelve-bar blues is the most common.",
        "id": 2,
        "userId": 3,
        "url": "https://en.wikipedia.org/wiki/Blues",
        "categoryId": 3
    }

Status: 401 Unauthorized

    {
        "error": "Es necesario iniciar sesion para realizar esta acción"
    }

Ocurre al tratar de almacenar un recurso sin haber iniciado sesion.

## PUT

```
PUT /repository?id=:int
```
Actualiza la informacion de un repositorio.

#### Parametros

| Parametro | Tipo    | Descripcion                      |
| :-------- | :------ | :------------------------------- |
| **id**    | Integer | Especifica el id del repositorio |

**Body**

    {
        "name": "Repo1",
        "description": "dsds",
        "aprobed": 1
        "url": "https://en.wikipedia.org/wiki/repo",
        "categoryId": 4
    }

No todas las propiedades del body son requeridas, al menos debe enviarse una.

#

#### Respuesta

Status: 200 OK

    {
        "aprobed": 1,
        "name": "Repo editado",
        "description": "dsds",
        "id": 5,
        "userId": 3,
        "url": "https://en.wikipedia.org/wiki/repo",
        "categoryId": 4
    }

Status: 401 Unauthorized

    {
        "error": "Es necesario iniciar sesion para realizar esta acción"
    }

Status: 406 Not Acceptable

    {
        "error": "Body no contiene datos, no se realiza ninguna acción"
    }

Status: 422 Unprocessable Entity

    {
        "error": "Propiedad invalida"
    }