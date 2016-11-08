# Requerimiento R039 Cargar datos iniciales con Mockaroo

Este requerimiento consiste en asegurar que tras el despliegue de la aplicación se contará con información válida para utilizar la aplicación y verla en funcionamiento. Los datos utilizados se generan a través de la aplicación Mockaroo, que provee un conjunto de datos aleatorios, que se describen a continuación:

## Artistentity

| ||
|----------------------|-------------------------------------------|

|Id caso de uso:| R039 |
|Nombre caso de uso:| Create an account |
|Autor: | MISO 4203 |
|Actor:| Artist, Client|
|Resumen:| El actor crea una cuenta en la aplicación |
|Precondición: | El usuario debe llenar todos los campos del formulario de registro |
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación y selecciona login. |
|                        | 2. EL usuario selecciona la opción de _Create account_ el formulario de registro se despliega. |
|                        | 3. El usuario digita su información seleccionando la opción de rol y da continuidad a la validación del registro. |
|                        | 4. La cuenta ha sido creada en la aplicación |
|Postcondición:| Se puede acceder a la aplicación con el caso de uso R001 |
|Caminos de excepción: ||

| || |
|------------------|------------|-------------------------------------------|
||Campo|Tipo de datos|Reglas de información generada|
|ID|Numérico|Se genera un número único, consecutivo, iniciando en 1, utilizando el parámetro Row Number de Mockaro|
|ADDRESS|String|Dirección de residencia/correspondencia del artista. Se genera utilizando el parámetro Street Address de Mockaroo|
|NAME|String|Corresponde al nombre del artista. Se genera utilizando el parámetro Full Name de Mockaroo|
|POPULARITY|Permite establecer qué tan popular es el artista. Se genera utilizando el parámetro Númber de Mockaro, estableciendo un rango entre 1 y 100|
|QUALIFICATION|Numérico|Permite establecer la calificación asignada por los usuarios al artista. Se genera en Mockaroo utilizando el parámetro Number, en un rango entre 1 y 5|
|TELEPHONE|Numérico|Corresponde al número telefónico del artista. Considerando que el campo es de tipo numérico, no se utiliza el parámetro Phone de Mockaroo, sino Number, con un rango entre 1000000  y 999999999||



|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R039 |
|Nombre caso de uso:| Create an account |
|Autor: | MISO 4203 |
|Actor:| Artist, Client|
|Resumen:| El actor crea una cuenta en la aplicación |
|Precondición: | El usuario debe llenar todos los campos del formulario de registro |
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación y selecciona login. |
|                        | 2. EL usuario selecciona la opción de _Create account_ el formulario de registro se despliega. |
|                        | 3. El usuario digita su información seleccionando la opción de rol y da continuidad a la validación del registro. |
|                        | 4. La cuenta ha sido creada en la aplicación |
|Postcondición:| Se puede acceder a la aplicación con el caso de uso R001 |
|Caminos de excepción: ||
