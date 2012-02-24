VirtualPol es software libre principalmente por transparencia. También ofrece su código de forma libre y gratuita.

## Requisitos:

* PHP +5.2

* MySQL.

* Apache + Mod Rewrite (o equivalente, solo es una regla).

* NODE.js (es un servidor javascript usando el motor V8 para hacer funcionar Etherpad Lite).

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

* El subdominio "www" debe apuntar a "public_html/". En cambio los subdominios de cada plataforma deben ejecutarse en "public_html/source/".

* Para que funcione el editor Etherpad Lite del sistema de Documentos ha de efectuarse la instalación estandar de Etherpad Lite. Toda la configuración estándar.

* La estructura de la base de datos está vacía, y esto dificulta la tarea de la primera instalación, especialmente al ser necesarios los registro de "[sql]_config".

# ESTE DOCUMENTO ESTA SIN TERMINAR.....