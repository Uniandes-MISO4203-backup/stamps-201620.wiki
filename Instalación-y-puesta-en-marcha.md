### Obtener el repositorio
1.	Clone el repositorio GitHub del proyecto utilizando el siguiente comando
Git clone https://github.com/Uniandes-MISO4203/stamps-201620.git

### Instalación de NVM,NODE,NPM, Bower
1.	Descargar la última versión de NVM (Set up) que se encuentra comprimida en Zip desde el siguiente enlace https://github.com/coreybutler/nvm-windows/releases descomprimala.
2.	Ejecute el instalador
3.	Utilice el comando nvm –v para verificar la instalación (puede que necesite reiniciar la línea de comandos)
4.	Instale Node utilizando el siguiente comando nvm install 4.4.0 64  es importante recalcar que este comando se utiliza para una arquitectura de 64 bit
5.	Ejecute el siguiente comando nvm use 4.4.0 64 para indicar al sistema que la versión de Node que vamos a usar es la anteriormente instalada
6.	 Use el siguiente comando para instalar bower npm install  –g bower, si saca error intente utilizar este otro comando: npm install bower -v

### Instalación de dependencias a través de Bower
1.	En la ruta donde realizo el clone del proyecto en la carpeta stamps-api digite el siguiente comando bower install

### Creación de cuenta en StormPath
**ATENCION!!: La creación de la cuenta en StormPath solo la tiene que realizar un integrante del grupo, omita estos pasos si otro integrante del grupo ya los realizó e hizo push del proyecto en Git.**

1.	Ingrese a https://stormpath.com/ y registrese.
2.	En la pestaña aplicaciones ,cree una nueva aplicación indicando su nombre y descripción
3.	En la pestaña grupos, cree 3 grupos con nombres ADMIN,ARTIST,CLIENT indicando que pertenecen a la aplicación anteriormente creada
4.	En la pestaña accounts, cree una nueva cuenta (esta será la cuenta de pruebas así que utilice un username y un password sencillo).
5.	En la cuenta creada cree una nueva API-KEY 
6.	En la cuenta creada en la pestaña Custom Data en la opción JSON agregue el valor  {  "apacheShiroPermissions": [    "*"  ]}


### Cambio de referencias en los proyectos
1.	En StormPath ingrese a la aplicación creada y copie el valor del href, en el proyecto busque el archivo shiro.ini y cambie el href por el valor anteriormente copiado

2.	En la línea 12 del mismo archivo cambie la referencia por la siguiente co.edu.uniandes.csw.auth.stormpath.ApiKeyProperties
3.	En stormPath vaya a cada grupo copie las referencias y péguelas en las clases resourses (ClientResource y ArtistResource)

###Variables de entorno
1.      En el sistema operativo agregue las variables de entorno con los valores de la api key usuario y cuenta lo puede hacer de la siguiente manera en la línea de comandos.

setx STORMPATH_API_KEY_ID XXXXX

setx STORMPATH_API_KEY_SECRET XXXXXX

setx USERNAME_USER user

setx PASSWORD_USER Password1
