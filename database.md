# Diseño de la base de datos


Arquitectura del sistema. 

![](https://lh5.googleusercontent.com/tOCuft1JHa9cYPTChd9vZTWe2lyuvEMIwP7POW33OCAbk-SirM9m3GLXx3nxX7cijG3kc7ZyFUBvTzrYvAWA=w709-h625-rw)


Por el fin del proyecto y futuras mejoras del mismo, determinamos que, diseñar nuestro sistemas como un Servicio Paas seria una buena decisión para nuestro proyecto.

![](https://lh6.googleusercontent.com/sxBTlTQN4bxCV9tOxrv4pIoHxJsnoC60h9IvEdlaR2OPmnRjpgE4GiHlhK8SofAKxq8UrJGrXi--g0oFvSpY=w709-h625-rw)

## Recursos
`Está es la entidad fuerte del diseño de la base de datos, es la parte fundamental del sistema y el por que de este. Está tabla contiene información detallada por cada recurso que se sube al sistema, por lo que cada registro representa un recurso guardado.`


## Repositorios
`El repositorio representa un conjunto de recursos relacionados.`


## Usuarios
`Tabla para registrar a los usuarios del sistema.`


## Comentarios
`Los comentarios son texto generados por usuarios para compartir ideas, y opiniones de cierto recurso. `


## Ranking por recurso
`Esta tabla, ranking_recurso, almacenará cada ocasión que un usuario emita una evaluación de un recurso. `


## Ranking por repositorio
`Similar a ranking_recurso, ranking_repositorio, almacenará cada ocasión que un usuario emita una evaluación de un recurso.`


## Categorías
`Tabla que definirá las categorías variedad de repositorios que pueden existir.`


## Reglas del Negocio
### Reglas de derivación
`En la entidad Repositorios la url tiene que pertenecer a google drive.`


### Reglas de restricción
`En la entidad Recursos el parámetro ranking será un calificación de desde 0 hasta  5.`


### Reglas de relación
`Los Recursos deben de ser agrupados en Categorías para facilitar su almacenamiento y búsquedas.`


### Reglas de flujo
`Para poder subir un recurso debe de estar creado el repositorio en el que este se almacenará, pues no puede existir recurso sin repositorio.`

