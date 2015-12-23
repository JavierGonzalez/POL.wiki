VirtualPol es software libre principalmente por transparencia. También ofrece su código de forma libre y gratuita.

## Requisitos:

* PHP 5.2+

* MySQL.

* Apache + Mod Rewrite (o equivalente, solo es una regla).

* Node.js (es un servidor javascript usando el motor V8 para hacer funcionar Etherpad Lite).

* CRON (para las ejecuciones de "public_html/source/cron/").

## Dependencias (ubicadas en "public_html/img/lib/"):

* jQuery + plugin validator.password (incluidos).

* Libreria md5.js (incluido).

* Animal Captcha (incluido).

* tractis identity PHP (incluido).

* kickstart (99lime) (incluido).

* TinyMCE (NO incluido).

* evercookie (NO incluido).

* Etherpad Lite (NO incluido).


## Otros requisitos:

* En linux lo mejor para poder trabajar es incluir en el fichero hosts (/etc/hosts) un nombre virtual para nuestro localhost, por ejemplo:

`
127.0.0.1	www.virtualpol2.com virtualpol2.com
127.0.0.1       hispania.virtualpol2.com rssv.virtualpol2.com
`

Es importante tener tanto www. como sin www. y un registro por cada "plataforma".

* En Apache debemos definir un virtual host para www.virtualpol2.com que apuntará a public_html y uno por cada plataforma que apuntará a public_html/source, aquí pongo el ejemplo de configuración en mi Apache bajo Gentoo:

Fichero /etc/apache2/vhosts.d/10_virtualpol_vhost.conf

`
<IfDefine DEFAULT_VHOST>

<VirtualHost *:80>
	ServerName www.virtualpol2.com
	Include /etc/apache2/vhosts.d/virtualpol_vhost.include

	<IfModule mpm_peruser_module>
		ServerEnvironment apache apache
	</IfModule>
</VirtualHost>

<VirtualHost *:80>
        ServerName rssv.virtualpol2.com
       Include /etc/apache2/vhosts.d/dev_virtualpol_vhost.include

        <IfModule mpm_peruser_module>
                ServerEnvironment apache apache
        </IfModule>
</VirtualHost>
<VirtualHost *:80>
        ServerName hispania.virtualpol2.com
      Include /etc/apache2/vhosts.d/dev_virtualpol_vhost.include

        <IfModule mpm_peruser_module>
                    ServerEnvironment apache apache
         </IfModule>
</VirtualHost>
<VirtualHost *:80>
        ServerName virtualpol2.com
       Include /etc/apache2/vhosts.d/virtualpol_vhost.include

       <IfModule mpm_peruser_module>
               ServerEnvironment apache apache
        </IfModule>
</VirtualHost>


</IfDefine>
`

En el fichero virtualpol_vhost.include

`ServerAdmin root@localhost

DocumentRoot "/var/www/localhost/htdocs/virtualpol/public_html"

<Directory "/var/www/localhost/htdocs/virtualpol/public_html">
	Options Indexes FollowSymLinks

	AllowOverride All

	Order allow,deny
	Allow from all
</Directory>

<IfModule alias_module>
	ScriptAlias /cgi-bin/ "/var/www/localhost/cgi-bin/"
</IfModule>

<Directory "/var/www/localhost/cgi-bin">
	AllowOverride None
	Options None
	Order allow,deny
	Allow from all
</Directory>`

Y el fichero dev_virtualpol_vhost.include:

`ServerAdmin root@localhost

DocumentRoot "/var/www/localhost/htdocs/virtualpol/public_html/source"

<Directory "/var/www/localhost/htdocs/virtualpol/public_html/source">
	Options Indexes FollowSymLinks

	AllowOverride All

	Order allow,deny
	Allow from all
</Directory>

<IfModule alias_module>
	ScriptAlias /cgi-bin/ "/var/www/localhost/cgi-bin/"
</IfModule>

<Directory "/var/www/localhost/cgi-bin">
	AllowOverride None
	Options None
	Order allow,deny
	Allow from all
</Directory>`


* Para que funcione el editor Etherpad Lite del sistema de Documentos ha de efectuarse la instalación estandar de Etherpad Lite. Toda la configuración estándar.

* Aquí dejo una instalación básica de la bd con los datos mínimos para "Hispania", "RSSV" y "15M", hispania y RSSV tienen un usuario cada uno "opor" y "pepe" con clave 1234. [VirtualPol Instalación inicial](http://box.jisko.net/d/cd7d6b91)