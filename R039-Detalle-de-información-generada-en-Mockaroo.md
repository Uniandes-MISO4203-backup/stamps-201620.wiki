# Requerimiento R039 Cargar datos iniciales con Mockaroo

Este requerimiento consiste en asegurar que tras el despliegue de la aplicación se contará con información válida para utilizar la aplicación y verla en funcionamiento. Los datos utilizados se generan a través de la aplicación Mockaroo, que provee un conjunto de datos aleatorios, que se describen a continuación:

## ARTISTENTITY

| || |
|------------------|------------|-------------------------------------------|
|**Campo|Tipo de datos|Reglas de información generada**|
|ID|Numérico|Se genera un número único, consecutivo, iniciando en 1, utilizando el parámetro Row Number de Mockaro|
|ADDRESS|String|Dirección de residencia/correspondencia del artista. Se genera utilizando el parámetro Street Address de Mockaroo|
|NAME|String|Corresponde al nombre del artista. Se genera utilizando el parámetro Full Name de Mockaroo|
|POPULARITY|String|Permite establecer qué tan popular es el artista. Se genera utilizando el parámetro Númber de Mockaro, estableciendo un rango entre 1 y 100|
|QUALIFICATION|Numérico|Permite establecer la calificación asignada por los usuarios al artista. Se genera en Mockaroo utilizando el parámetro Number, en un rango entre 1 y 5|
|TELEPHONE|Numérico|Corresponde al número telefónico del artista. Considerando que el campo es de tipo numérico, no se utiliza el parámetro Phone de Mockaroo, sino Number, con un rango entre 1000000  y 999999999||

## CATEGORYENTITY

| || |
|------------------|------------|-------------------------------------------|
|Campo|Tipo de datos|Reglas de información generada|
|ID|Numérico|Se genera un número único, consecutivo, iniciando en 1, utilizando el parámetro Row Number de Mockaro|
|NAME|String|Corresponde al nombre de la categoría. Se genera utilizando el parámetro DatSet Column de Mockaroo, para el cual se cargó previamente, una lista de categorías, la cual se presenta de manera aleatoria|
|POPULARITY|String|Permite establecer qué tan popular es el artista. Se genera utilizando el parámetro Númber de Mockaro, estableciendo un rango entre 1 y 100|
|QUALIFICATION|Numérico|Permite establecer la calificación asignada por los usuarios al artista. Se genera en Mockaroo utilizando el parámetro Number, en un rango entre 1 y 5|
|TELEPHONE|Numérico|Corresponde al número telefónico del artista. Considerando que el campo es de tipo numérico, no se utiliza el parámetro Phone de Mockaroo, sino Number, con un rango entre 1000000  y 999999999||

