# Diseño de la base de datos


Arquitectura del sistema. 

![](https://lh3.googleusercontent.com/hSCxLdLlv_WHtcj0z8lglIcNUId-uKIJ_De58oemX4ngF7RKoaaWvQhMkDd9p6aezbUXjmQsNVkWWcCJQLOkJEOwMKQE0dBuPd1Zv7Cx00ihJD0toMMP9K6H1ed0udLvZlOGOpuGdqbPqyCXTuI0qMgVZnm70m4kR1aYFYc_IRH6szSZ54x1pDNnkp5NsU7_RWnU1Cqe1gkE_AojQaW5AugaticF2jZW2nrAc1To-ceNYgA8_nYjpjSVijZ4Y59Ai_Oec0aS0yS3rX4Ra-4S_XQ-iEJpYfeJTyo9FXaHbFMdTu76M9CYTe7Xgix5yiMG-nMArhhtuB5mXJ3H0ZY09nIPwCQ0hpEPvNV5a-WVg9wT-OouYP0rMoUzJuTD-gm_aCDujsxy03daT2C5oMs5uNeIzgpmdoMWJ9jucA85I1faahwbYOUr8nZExornFAsWBuspqQhJ9-WZ75ULT4mxMaNV9RAtkffc2gFYIHKJqD5Oew621Kf7vq3Hjsy1WcEweK0-3BsMFd-hLcxp_RAKbk3IlCimLWMyl5xjehUpzppnjv0sscggt3ly9w1OFn0VDcYACIvifHC0dcwW4jEkZ8AS--tEoO-3=w709-h609)


Por el fin del proyecto y futuras mejoras del mismo, determinamos que, diseñar nuestro sistemas como un Servicio Paas seria una buena decisión para nuestro proyecto.

![](https://lh3.googleusercontent.com/9JBY5Vr3O96lgktRWXsikt5TjR_ziNrGIummuDlsLyMBYXHa7umwOOm1urg0kBmEQilkScufsAyPc9pCTHYHBAPWMMvTWnicgYtAHukMexbjS2qjZCCYi4qJb1B2lF1X-l0guuvMQeTKAE3VMbqxyY1elCd1FCNzulp9UdfW0G0K9z1lD2RLfsMFOaL7EVgz5Tg_JqNS2osoMwkKcqdgSEzKvI94BKgr9CZtSvEWmvca9OxsAeXdx9zSBDGuwZx2ykzMaxeWQLw8Zc9jnCmnmdUv3OdlPv3AEyBpHvtRRBKv4nmggoOkCN1yFSX-19UOeX4dBH5IXVBcLsEbco1rGFG5nPH7C0L4NHB8-7BzC7ZHyDRExF42JPV39EN8SHxVrXFdegpb0EM6jc3a4GFqfsvYC_HRwGErb2t1kVwxQDqXbP2y0XCD1dE2gYRkaXnyUMgPHipt50khjjlRm56XKVccPmEoY4NESMs4vdFwPv1z7AjM0UFrBqye65RX2belmJFB8S-qmfuwKQbzrw1jo08W_H_kBWEQSLhj5cH20C3erJbOB7PGmRi5GvUfWIvpfCKFUYBFzZxJrxYjbIovNjNdlkX4lXE6=w709-h625)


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

