## VISTA FUNCIONAL

![Vista Funcional](https://github.com/jarias915/StampImages/blob/master/01VistaFuncional.jpg)



La arquitectura base de la aplicación Stamps es de tres capas (layers): la capa del Frontend, la capa de los servicios REST y la capa del Backend.















## VISTA DESARROLLO



![Vista Desarrollo](https://github.com/jarias915/StampImages/blob/master/02VistaDesarrollo.jpg)


El proyecto Stamp consta de 3 proyectos: Proyecto Maven (Stamps), Proyecto API (Stamps.api) y Proyecto Logic (Stamps.logic).





**Proyecto Maven (Stamps)**


Este proyecto contiene el archivo “pom.xml” que es el archivo general de la aplicación y en el cual se especifica que esta aplicación consta de dos módulos: stamps-logic y stamps-api.

<modules>
        <module>stamps-logic</module>
        <module>stamps-api</module>
</modules>



![POM](https://github.com/jarias915/StampImages/blob/master/03POM.jpg)


![POM](https://github.com/jarias915/StampImages/blob/master/04POM.jpg)






















**Proyecto API (Stamps.api)**


Este proyecto contiene los servicios RESTful y el FrontEnd de la aplicación (páginas web).


![PaginasWeb](https://github.com/jarias915/StampImages/blob/master/05PaginasWebStampsAPI.jpg)
Páginas Web Stamps.api


En la carpeta “Web pages” se encuentran las respectivas páginas web para el artista, la categoría, el cliente, la lista de deseos de los clientes, las estampas y las camisetas.





![PaquetesStampsAPI](https://github.com/jarias915/StampImages/blob/master/06PaquetesStampsAPI.jpg)
Paquetes Stamps.api


Dentro de los paquetes del proyecto Stamps.api se encuentran los siguientes:

- co.edu.uniandes.csw.stamps.dtos.detail: Este paquete contiene los DTO (Data Transfer Object).
- co.edu.uniandes.csw.stamps.dtos.minimum: Este paquete contiene los DTO (Data Transfer Object).
- co.edu.uniandes.csw.stamps.resources: Este paquete contiene clases que porporcionan varios servicios.



![Paquetes Pruebas Stamps API](https://github.com/jarias915/StampImages/blob/master/07PaquetesPruebasStampsAPI.jpg)
Paquetes de Pruebas Stamps.api


Dentro de los paquetes de pruebas del proyecto Stamps.api se encuentran los siguientes:

- co.edu.uniandes.csw.stamps.tests: Este paquete contiene una clase de utilidades para las demás pruebas automatizadas.
- co.edu.uniandes.csw.stamps.tests.rest: Este paquete contiene las pruebas para los servicios REST.
- co.edu.uniandes.csw.stamps.tests.selenium: Este paquete contiene las pruebas generales hechas en Selenium.
- co.edu.uniandes.csw.stamps.tests.selenium.pages: Este paquete contiene las pruebas generales hechas en Selenium para la página del login.
- co.edu.uniandes.csw.stamps.tests.selenium.pages.artist: Este paquete contiene las pruebas generales hechas en Selenium para el artista.
- co.edu.uniandes.csw.stamps.tests.selenium.pages.category: Este paquete contiene las pruebas generales hechas en Selenium para la categoría de las estampas.
- co.edu.uniandes.csw.stamps.tests.selenium.pages.client: Este paquete contiene las pruebas generales hechas en Selenium para los clientes.
- co.edu.uniandes.csw.stamps.tests.selenium.pages.item: Este paquete contiene las pruebas generales hechas en Selenium para los elementos de la lista de deseos de un cliente.
- co.edu.uniandes.csw.stamps.tests.selenium.pages.stamp: Este paquete contiene las pruebas generales hechas en Selenium para las estampas.
- co.edu.uniandes.csw.stamps.tests.selenium.pages.tShirt: Este paquete contiene las pruebas generales hechas en Selenium para las camisetas.


































**Proyecto Logic (Stamps.logic)**


Este proyecto contiene los EJBs y la persistencia de la aplicación.


![Paquetes Stamps Logic](https://github.com/jarias915/StampImages/blob/master/08PaquetesStampsLogic.jpg)
Paquetes Stamps.logic


Dentro de los paquetes del proyecto Stamps.logic se encuentran los siguientes:

- co.edu.uniandes.csw.stamps.api: Este paquete contiene las interfaces que se deben implementar por los EJBs.
- co.edu.uniandes.csw.stamps.ejbs: Este paquete contiene los EJBs.
- co.edu.uniandes.csw.stamps.entities: Este paquete contiene las entidades de los EJBs.
- co.edu.uniandes.csw.stamps.exceptions: Este paquete contiene las excepciones para la logica del negocio.
- co.edu.uniandes.csw.stamps.persistence: Este paquete contiene las clases de persistencia de los EJBs.


![Paquetes Pruebas Stamps Logic](https://github.com/jarias915/StampImages/blob/master/09PaquetesPruebasStampsLogic.jpg)
Paquetes de Pruebas Stamps.logic


Dentro de los paquetes de pruebas del proyecto Stamps.logic se encuentran los siguientes:

- co.edu.uniandes.csw.stamps.test.logic: Este paquete contiene las pruebas para los EJBs.
- co.edu.uniandes.csw.stamps.test.persistence: Este paquete contiene las pruebas para las clases de persistencia de los EJBs.

## VISTA DESPLIEGUE




![Despliegue](https://github.com/jarias915/StampImages/blob/master/10VistaDespliegue.jpg)
Vista Despliegue.


El servidor de aplicaciones y el servidor de base de datos se despliegan en el mismo servidor de aplicaciones. El cliente accederá a través de su navegador web a la aplicación usando protocolo HTTP.

