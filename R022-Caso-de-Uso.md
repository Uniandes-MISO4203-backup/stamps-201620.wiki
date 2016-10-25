|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R022 |
|Nombre caso de uso:| Registrar Calificación/popularidad del Artista |
|Autor: | Germán Andrés Chica Duque |
|Actor:| Sistema|
|Resumen:| El actor determinará la calificación (según la última calificación recibida y la calificación actual) y la popularidad del artista (según la cantidad de estampas que le fueron compradas) |
|Precondición: | El artista debe ser calificado previamente o alguna de sus estampas debieron ser compradas. |
|Curso básico de eventos:| 1. Algún cliente califica al artista o compra alguna de sus estampa. |
|                        | 2. El sistema guarda el promedio de la última calificación recibida con la calificación actual. La calificación de un artista nuevo es 0. |
|                        | 3. Cada vez que algún cliente compra una estampa de un artista el sistema aumenta el valor de la popularidad del artista en 1 y guarda ese valor en la base de datos. La popularidad de un artista nuevo es 0 |
|Postcondición:| Los campos de calificación y popularidad del artista son modificados por el sistema. |
|Caminos de excepción: ||
