Esta página contiene errores de instalación y su solución:

#### Invalid command 'Header', perhaps misspelled or defined by a module not included in the server configuration

Debes activar “mod_headers.so” en Apache

#### Warning: include(C:\wamp\www\virtualpol/config-pwd.php) [function.include]: failed to open stream: No such file or directory in C:\wamp\www\virtualpol\config.php on line 13

Renombra el archivo "config-pwd-sample.php" a "config-pwd.php" y establece en el la configuración de la base de datos

#### Notice: Use of undefined constant PAIS - assumed 'PAIS' in C:\wamp\www\virtualpol\config.php on line 72

La constante "PAIS" es uno de muchos parámetros de cada plataforma independiente (o paises) que existen dentro del sistema VirtualPol. Este fallo indica que probablemente no hay ninguna configuración de esa plataforma en la tabla "config" de la base de datos.

Para crear esta información correctamente se debe seguir los siguientes pasos:

1. Solicitar una plataforma: http://www.DOMINIO/crear-plataforma.php

2. Aprobar/crear esa plataforma aqui: http://www.DOMINIO/crear-plataforma.php?a=admin Boton rojo "Crear".

Y ya está. Esto crea los cargos básicos, activa las elecciones primarias, crea un foro, examenes, un chat, y toda la configuración básica.

<< Falta CONFIRMAR

#### Fatal error: Call to undefined function _() in C:\wamp\www\virtualpol\index.php on line 13

En instalaciones normales PHP crea automaticamente una funcion "_()" alias de la funcion "gettext()". Pero en algunas instalaciones esto no se efectua correctamente. Esta funcion está por todo el codigo, sirve para traducir todos los textos. Para evitar errores en este tipo de instalaciones se ha creado un alias en "inc-functions.php" (linea 28 aprox) para resolver este atipico error. Así que no deberia suceder nunca más.