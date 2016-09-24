

## Contexto

La personalización de prendas de vestir ha tomado gran importancia en los últimos años gracias al desarrollo del comercio electrónico y se convierte como una alternativa entre el mercado de las grandes cadenas de moda, donde priman los precios bajos a cambio de la estandarización de las piezas. Diferentes sitios web permiten customizar cualquier prenda, desde su color, tejido, tamaño, acabados, estilo y hasta los accesorios como botones, cremalleras, etc. En estos sitios, la experiencia del usuario cambia ya que los usuarios invierten su tiempo creando su propia ropa y no buscando por varias tiendas alguna prenda que le guste o le llame la atención.


## Necesidades

La organización MISO-4203-201620 ha sido contratada para desarrollar un marketplace de camisetas estampadas. El objetivo del sistema es proporcionar un portal web que permita mediar transacciones de negocio entre artistas y las personas interesadas en sus camisetas o estampados. De manera general, el portal debe permitir a los artistas subir y administrar los diseños de sus estampas (subir, eliminar, hacer disponible para venta). Una estampa tiene un nombre, una descripción y puede estar conformada por varias imágenes. También debe permitir la venta de camisetas que hagan uso de las estampas diseñadas por los artistas a usuarios compradores. El comprador debe poder navegar por el catálogo de estampas, clasificado por temas, popularidad, rating y autor. Una vez seleccionada una estampa, debe poder seleccionar detalles de la camiseta: talla, color, material. 

El sistema debe proveer también el registro de usuarios y artistas nuevos, y el login y logout de los mismos. Todos los usuarios pueden cambiar sus contraseñas. Los usuarios del sistema son: 

Clientes: Quienes seleccionan estampas del catálogo y compran camisetas.
Artistas: Crean estampas.
Administradores: Configuran el sistema y garantizan la calidad de la información que en él se registra.


## PLAN GLOBAL

Con base en las necesidades del proyecto se definen los siguientes requerimientos por cada ciclo.


## Requerimientos Ciclo 1

R016 Agregar atributo “Material” a la camiseta.
- Descripción: Implica adicionar en la clase TShirt el nuevo atributo "Material". Las actividades involucraron la modificacion de las respectivas clases para el DTO, para la entidad y para las vistas.

R017 Agregar atributo “Disponible para venta” a la estampa.
- Descripción: Implica adicionar en la clase Stamp el nuevo atributo "Disponible para venta". Las actividades involucraron la modificacion de las respectivas clases para el DTO, para la entidad y para las vistas.

R018 Agregar atributo “Descripción” a la estampa.
- Descripción: Implica adicionar en la clase Stamp el nuevo atributo "Descripcion". Las actividades involucraron la modificacion de las respectivas clases para el DTO, para la entidad y para las vistas.

R019 Agregar atributo “Calificación” a la estampa.
- Descripción: Implica adicionar en la clase Stamp el nuevo atributo "Calificacion". Las actividades involucraron la modificacion de las respectivas clases para el DTO, para la entidad y para las vistas.

R020 Agregar atributo “Popularidad” a la estampa.
- Descripción: Implica adicionar en la clase Stamp el nuevo atributo "Popularidad". Las actividades involucraron la modificacion de las respectivas clases para el DTO, para la entidad y para las vistas.


## Requerimientos Ciclo 2

R021 Guardar la información de contacto (Dirección y teléfono) de clientes y artistas.
- Descripción: Implica adicionar en la clase Artist y en la clase Client los nuevos atributos "Address" y "Telephone". Las actividades involucraron la modificacion de las respectivas clases para el DTO, para la entidad y para las vistas. De igual forma se agregaron las pruebas respectivas para Selenium, para la logica, para REST y para la persistencia.

R022 Registrar Calificación y popularidad del artista
- Descripción: Implica adicionar en la clase Artista los nuevos atributos "Qualification" y "Popularity". Las actividades involucraron la modificacion de las respectivas clases para el DTO, para la entidad y para las vistas. De igual forma se agregaron las pruebas respectivas para Selenium, para la logica, para REST y para la persistencia.

R024 Agregar atributo ArtistComment a la estampa
- Descripción: Implica adicionar en la clase Stamp el nuevo atributo "ArtistComment". Las actividades involucraron la modificacion de las respectivas clases para el DTO, para la entidad y para las vistas. De igual forma se agregaron las pruebas respectivas para Selenium, para la logica, para REST y para la persistencia.

R025 Crear carrito de compras
- Descripción: Implica adicionar en el modelo de clases de Client un nuevo ArrayList de Items, y adicionalmente hay que agregar al modelo de clases de Item el atributo "status" para diferenciar entre el wishList y la lista del carrito. Por último es necesario crear el servicio REST que trae la lista de items del carrito dado un cliente, lo que implica también la generación de los métodos desde las entidades. Igualmente se generaron las pruebas para probar los servicios en entidades, persistencia y REST.

R026 Crear vista de visualización de carrito de compras
- Descripción: Implica adicionar una nueva vista y dirección en el modelo del Client, la cual se redirige y reutiliza la vista de ListItems, con el cambio de que se cargan los items correctos consumiendo el servicio REST de traer items del carrito de compras.

R027 Crear lista de items adquiridos
- Descripción: Implica adicionar en el modelo de clases de Client un nuevo ArrayList de Items. Por último es necesario crear el servicio REST que trae la lista de items adquiridos dado un cliente, lo que implica también la generación de los métodos desde las entidades. Igualmente se generaron las pruebas para probar los servicios en entidades, persistencia y REST.

R028 Crear vista de visualización de lista de adquiridos
- Descripción: Implica adicionar una nueva vista y dirección en el modelo del Client, la cual se redirige y reutiliza la vista de ListItems, con el cambio de que se cargan los items correctos consumiendo el servicio REST de traer items adquiridos.

R029 Interfaz gráfica

R030 Agregar galería a lista de deseos


## Requerimientos Ciclo 3

R023 Subir varias imágenes a la misma estampa

R026 Agregar atributo “Popularidad” al Artista.

R027 Habilitar que una estampa pueda estar conformada por varias imágenes.

R028 Agregar búsqueda en el catálogo de estampas por artista.

R029 Agregar búsqueda en el catálogo de estampas por popularidad del artista.

R030 Agregar búsqueda en el catálogo de estampas por popularidad de la estampa.


## Requerimientos Ciclo 4

R031 Agregar búsqueda en el catálogo de estampas por calificación del artista.

R032 Agregar búsqueda en el catálogo de estampas por calificación de la estampa.

R033 Incluir el registro de usuarios nuevos.

R034 Incluir el registro de artistas nuevos.

R035 Incluir el login y logout de todos los usuarios.

R036 Permitir que todos los usuarios puedan cambiar sus contraseñas.