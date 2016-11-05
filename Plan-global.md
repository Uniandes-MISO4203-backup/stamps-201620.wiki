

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
- Descripción: Implica integrar una plantilla bootstrap y asegurar que todos los modulos del sistema funcione de manera correcta

R030 Agregar galería a lista de deseos
- Descripción: Con el fin de mejorar mejorar la usabilidad y la presentación gráfica de la aplicación, se modifica la forma de presentación de elmementos en la lista de deseos para que no sea visualizada en forma de registro de solo texto, sino con la imagen de la estampa y la información relacionada, de forma similar a la galería de estámpas.

## Requerimientos Ciclo 3

R031 Con respecto a los roles, debe haber un rol "visitante" que no necesite ingresar (login) para ver las obras de arte que vende la galería. EL login es importante si se va a comprar o a ingresar algo en la lista de deseos. Decidir cuándo si se requiere login y cuándo no.

R032 Debe haber Banner y Footer con información sobre la aplicación, la compañía (el grupo).

R033 Debe haber vistas que informen sobre nuevas adquisiciones, artistas reseñados, las estampas resaltadas del mes (sobre todo para el usuario visitante).

R034 La información debe estar organizada adecuadamente pensando en el usuario que va a comprar una camiseta estampada. Completar la info que despliegan con reseñas de la estampa, con califiaciones de los usuarios y con una categoría (humor, naturaleza, música, ...) Estas categorías deben estar predefinidas. En la vista de detalle debe haber información complementaria. 

R035 Al hacer click en la imagen debe llevarme a la información de detalle (no a la imagen).

R039 Crear datos iniciales de prueba (mockaro) para que cuando se ejecute la aplicación haya elementos de todos los conceptos.

R042 Agencia: Las estampas deben tener una  categoría (humor, naturaleza, música, etc.), una descripción (tamaño),  una lista de premios. Un precio.

## Requerimientos Ciclo 4

R043 Agencia: Los artistas deben poder registrar su trayectoria.

R044 Agregar paginación para la vista de tienda.

R045 Hover de Stamps que no muestre todas las camisetas (TShirts).

R046 Al hacer click sobre una estampa de la galeria debe presentar la página del detalle de la misma.

R047 Mostrar 3 imagenes de estampas por fila en la vista de tienda.

R048 Agregar estilos al filtro por categorías.

R049 Debe tener la información de calificación y de comentarios de otros usuarios.

R050 la creación de un ítem en la lista de deseos del cliente debe hacerse a partir de la galería de estampas.

R051 Cuando el usuario ve su perfil, debe ver su información básica.

R052 El cliente debe tener la posibilidad de seleccionar la estampa según la categoría de la estampa en el carrito y la galería.

R053 Los artistas registran sus estampas en este sitio para que puedan ser vistas. Al iniciar sesión como artista, la navegabilidad debe permitir crear directamente la estampa.

R054 Ajustar la funcionalidad para que se relacione con el carrito de compras.

R055 Crear un nuevo botón que presente las best stamps.

R056 Relacionar la tienda con el carrito de compras y poder comprar.
