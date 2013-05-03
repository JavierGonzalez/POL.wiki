#Instalar wamp server (aparecerá un aviso para descargar Microsoft Visual C++) http://www.wampserver.com/en/ 
#Durante la instalación preguntará qué explorador quieres usar, y después acepta el permiso del firewall.
#Si al iniciarse el icono de wamp aparece de color naranja seguir esta solución: http://www.viruzblog.com/2012/05/solucion-wampserver-icono-naranja.html
#Instalar GitHub: https://github.com/ 
#Entrar en el repositorio de VirtualPOL: https://github.com/JavierGonzalez/VirtualPol 
#Pulsar en "Clone in Windows" para que se añada este repositorio a la aplicación de GitHub instalada. Si no quieres estar sincronizado con GitHub simplemente pulsa en el botón de descargar como ZIP.
#Accedemos al icono de wamp en verde > phpMyAdmin
#Podemos cambiar el idioma a español haciendo click derecho en el icono del WAMP de la barra de tareas y desplegando el menú de la casilla “language”.
#Acceder al menú Usuarios.
#Para cada usuario "root" debemos clickar en “editar los privilegios”, en la ventana que se abre debemos bajar hasta el campo “cambio de contraseña”, escribir la contraseña en los dos campos habilitados para ello y clickar en “continuar”.
#Si al refrescar la página (o volver a acceder a phpMyAdmin) os da el siguiente error:<br><code>#1045 - Access denied for user 'root'@'localhost' (using password: NO)</code> <br> Hay que solucionarlo de la siguiente manera:
##Acceder a la carpeta de phpMyAdmin: C:\wamp\apps\phpmyadminX.X.X (las X serán el número de tu versión)
##Editar el archivo config.inc.php
##Buscar la línea <code>$cfg['Servers'][$i]['password'] = '';</code>
##Poner tu contraseña entre las comillas simples de después del "=".
##Guardar y volver a abrir la página de phpMyAdmin.
#Icono Wamp > MySQL > my.ini
#Buscar la línea <code>#password = </code> eliminar el "#" y poner la contraseña a continuación del "=".
