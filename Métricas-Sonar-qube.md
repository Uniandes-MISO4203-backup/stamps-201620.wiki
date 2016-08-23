Reporte de métricas
Gestión de proyectos de desarrollo de SW
Stamps 201620


# Métricas:

## Confiabilidad

	

La confiabilidad mide el número de errores que posee el código analizado. En éste caso la aplicación analizada no posee errores y por ende su calificación es A.

## Seguridad



La seguridad mide el número de vulnerabilidades encontradas en el código que pueden comprometer tanto la información accedida mediante el proyecto como el correcto funcionamiento del programa. En éste caso, el análisis registra 38 vulnerabilidades encontradas por lo que se obtiene una calificación de D, sin embargo el tiempo requerido de desarrollo para acatar las vulnerabilidades está estimado como 6 horas y 20 minutos, lo cual es bastante bajo. Entrando en detalle de los issues en el código fuente, se logra identificar que las vulnerabilidades tienen que ver con:
Clases importadas que no son utilizadas
Reescritura de métodos básicos en lugar de extenderlos

## Mantenibilidad



La mantenibilidad mide el nivel de dificultad requerido al momento en el que se desee corregir defectos, cumplir nuevos requerimientos, hacer que el mantenimiento futuro sea más sencillo o realizar cambios sobre un nuevo ambiente de desarrollo. Es éste caso se identifican 291 “Code Smells” que significan síntomas de que el código fuente del programa puede indicar un problema más profundo, sin embargo se obtiene una calificación de A, debido a que la deuda técnica es bastante baja (5 días y 5 horas).

## Duplicados



Duplicados se refiere al porcentaje de las líneas de código que se encuentran iguales en diferentes secciones del código, lo cual demuestra falta de implementación de funciones o variables estándar que impidan la creación de éstos duplicados y permita un desarrollo más organizado. En éste caso se poseen 14.9% de líneas de código duplicadas, lo cual significa que es necesario un buen trabajo de limpieza de código para corregir estas malas prácticas.

## Tamaño



El tamaño se refiere al volumen del programa en cuanto a líneas de código, líneas en general, funciones, clases, archivos y directorios. Para éste caso podemos identificar que se trata de un proyecto mediano, el cual sólo posee 6.040 líneas de código y 20 directorios, lo que demuestra que puede ser un programa que se encuentra en desarrollo y que probablemente se estén trabajando las respectivas pruebas para cada uno de los servicios del programa.

## Complejidad



La complejidad establece un número de niveles en los cuales el programa puede tomar diferentes caminos o realizar repeticiones de código que causan que en tiempo de ejecución se demore mucho más el procesamiento, algunas palabras clave que aumentan la complejidad son : if, for, while, case. En éste caso se posee un nivel alto de complejidad como lo es 702, y específicamente las clases poseen un  nivel de complejidad alto, lo cual se debe a falta de distribución correcta de los casos en los cuales pueden utilizar menos condicionales o loops.

## Documentación



La documentación se refiere al porcentaje de líneas de código en las cuales existen comentarios, así como el porcentaje de APIs públicos documentados del programa. En éste caso se posee un porcentaje bajo de comentarios (17.1%) así como un porcentaje ligeramente bajo de APIs públicos documentados (53.4%), esto demuestra que no se posee una muy buena documentación acerca de la funcionalidad del programa y que puede llegar a ser bastante dificil identificar los procesos que se llevan a cabo en cada sección del código.

## Problemas



Problemas se refiere al número de piezas de código que rompen alguna regla de codificación específica del lenguaje de programación (Java en este caso). Para este caso se contemplan 329 problemas, los cuales son bastantes teniendo en cuenta el tamaño del programa y deben tratarse en su totalidad a menos de que no haya posibilidad de utilizar las sugerencias del IDE.

