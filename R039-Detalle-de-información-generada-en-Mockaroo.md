# Requerimiento R039 Cargar datos iniciales con Mockaroo

Este requerimiento consiste en asegurar que tras el despliegue de la aplicación se contará con información válida para utilizar la aplicación y verla en funcionamiento. Los datos utilizados se generan a través de la aplicación Mockaroo, que provee un conjunto de datos aleatorios, que se describen a continuación:

## ARTISTENTITY

| || |
|------------------|------------|-------------------------------------------|
|**Campo**|**Tipo de datos**|**Reglas de información generada**|
|ID|Numérico|Se genera un número único, consecutivo, iniciando en 1, utilizando el parámetro Row Number de Mockaro|
|ADDRESS|String|Dirección de residencia/correspondencia del artista. Se genera utilizando el parámetro Street Address de Mockaroo|
|NAME|String|Corresponde al nombre del artista. Se genera utilizando el parámetro Full Name de Mockaroo|
|POPULARITY|String|Permite establecer qué tan popular es el artista. Se genera utilizando el parámetro Númber de Mockaro, estableciendo un rango entre 1 y 100|
|QUALIFICATION|Numérico|Permite establecer la calificación asignada por los usuarios al artista. Se genera en Mockaroo utilizando el parámetro Number, en un rango entre 1 y 5|
|TELEPHONE|Numérico|Corresponde al número telefónico del artista. Considerando que el campo es de tipo numérico, no se utiliza el parámetro Phone de Mockaroo, sino Number, con un rango entre 1000000  y 999999999||

## CATEGORYENTITY

| || |
|------------------|------------|-------------------------------------------|
|**Campo**|**Tipo de datos**|**Reglas de información generada**|
|ID|Numérico|Se genera un número único, consecutivo, iniciando en 1, utilizando el parámetro Row Number de Mockaro|
|NAME|String|Corresponde al nombre de la categoría. Se genera utilizando el parámetro DatSet Column de Mockaroo, para el cual se cargó previamente, una lista de categorías, la cual se presenta de manera aleatoria|
|PARENTCATEGORY_ID|String|Para este campo se genera siempre el valor null utilizando el parámetro black de Mockaroo debido a que no se utilizarán subcategorías||

## CLIENTYENTITY

| || |
|------------------|------------|-------------------------------------------|
|**Campo**|**Tipo de datos**|**Reglas de información generada**|
|ID|Numérico|Se genera un número único, consecutivo, iniciando en 1, utilizando el parámetro Row Number de Mockaro|
|ADDRESS|String|Dirección de residencia/correspondencia del artista. Se genera utilizando el parámetro Street Address de Mockaroo|
|NAME|String|Corresponde al nombre del cliente. Se genera utilizando el parámetro Full Name de Mockaroo|
|TELEPHONE|Numérico|Corresponde al número telefónico del cliente. Considerando que el campo es de tipo numérico, no se utiliza el parámetro Phone de Mockaroo, sino Number, con un rango entre 2941511 y 9941511||

## STAMPENTITY

| || |
|------------------|------------|-------------------------------------------|
|**Campo**|**Tipo de datos**|**Reglas de información generada**|
|ID|Numérico|Se genera un número único, consecutivo, iniciando en 1, utilizando el parámetro Row Number de Mockaro|
|ARTISTCOMMENT|String|Corresponde a un comentario agregado por el artista que creó la estampa. Para simular el contenido se utilizó el parámetro Sentences de Mockaroo, generando una sentencia (oración) con contenido aleatorio para cada registro|
|AVAILABLEFORSALE|Number|Este campo representa si la estampa se encuentra o no disponible para la venta. Su información se genera utilizando el parámetro Number de Mockaroo limitándolo a un rango entre cero y uno|
|DESCRIPTION|String|Corresponde a una descripción que brinda información sobre la estampa. Para simular su contenido, se utiliza el parámetro Sentences de Mockaroo|
|IMAGE|String|Con el fin de contar con imágenes más reales, se asigna como imagen al registro de la estampa, un número aleatorio entre 1 y 50, concatenado con la extención ".jpg" que corresponde a una de las 50 imágenes cargada en la carpeta images del proyecto, de tal forma que cada imagen es asignada aleatoriamente al registro de la estampa.|
|NAME|String|Corresponde al nombre de la estampa. Su contenido se genera aleatoriamente utilizando el parámetro Sentences de Mockaroo|
|POPULARITY|Number|Permite establecer la popularidad de la estampa. Para esto, se utiliza el parámetro Number de Mockaroo asignándole un valor aleatorio en un rango entre 1 y 10.000|
|PRICE|Number|Para establecer el precio en Dolares de la estampa se utiliza el parámetro Number de Mockaroo, en un rango entre 5 y 50|
|QUALIFICATION|Number|Corresponde a la calificación dada por los clientes a la estampa. Se genera utilizando el parámetro Number de Mockaroo, en un rango entre 1 y 5.|
ARTIST_ID|Number|Este es una llave foránea de la entidad ArtistEntity. Para generar su contenido se descargó la información generada para la entidad ArtistEntity y posteriormente, se creó un DataSet cargando el archivo generado. Esto se hace para establecer una relación entre la estampa y el artista.||

## STAMPENTITY_CATEGORYENTITY

| || |
|------------------|------------|-------------------------------------------|
|**Campo**|**Tipo de datos**|**Reglas de información generada**|
|STAMPENTITY_ID|Numérico|Corresponde a una llave foránea de la entidad StampEntity. Para generarlo se utilizó el parámetro DataSet Column de Mockaroo, creando un dataset con los datos descargados de la entidad StampEntity.|
|CATEGORYENTITY_ID|Numérico|Corresponde a una llave foránea de la entidad CategoryEntity. Para generarlo se utilizó el parámetro DataSet Column de Mockaroo, creando un dataset con los datos descargados de la entidad CategoryEntity.||

## TSHIRTENTITY

| || |
|------------------|------------|-------------------------------------------|
|**Campo**|**Tipo de datos**|**Reglas de información generada**|
|ID|Numérico|Se genera un número único, consecutivo, iniciando en 1, utilizando el parámetro Row Number de Mockaro|
|COLOR|String|Hace referencia al color de la camiseta. Para generarlo se utilizó el parámetro Color de Mockaroo|
|MATERIAL|String|Para generar información más fácil de comprender y relacionada con el contenido real de la entidad, se utilizó el parámetro Custom List, definiéndolo con una lista de materiales comunes de camisetas e indicando que su asignación debía realizarse de forma aleatoria|
|NAME|String|Corresponde al nombre de la camiseta. Para generarlo se utilizó el parámetro App Name para obtener un nombre más real.|
|PRICE|Numeric|Considerando que el campo es numérico, se utilizó como parámetro de generación en Mockaroo, el Number, con un rango entre 1 y 100 ya que Money se genera con el signo de Pesos, lo cual impediría que coincidiera con el tipo de datos.| 
|SIZE|String|Corresponde a la talla de la camiseta. Se genera utilizando el parámetro Shirt size de Mockaroo||
