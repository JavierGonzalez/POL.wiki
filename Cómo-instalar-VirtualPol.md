VirtualPol es software libre principalmente por transparencia. También ofrece su código de forma libre y gratuita.

Requisitos:

* PHP 5.2 o mayor.

* MySQL.

* Apache + Mod Rewrite (o equivalente, solo es una regla).

* Node.js (para que funcione Etherpad Lite).

* CRON (3 reglas).

Dependencias (ubicadas en "public_html/img/lib/"):

* jQuery (incluido).

* Libreria md5.js (incluido).

* Animal Captcha (incluido).

* TinyMCE (no incluido).

* Etherpad Lite (no incluido).

Otros requisitos:

* El subdominio "www" apunta a "public_html/". En cambio los subdominios de cada plataforma deben ejecutarse en "public_html/source/".

* Para que funcione el editor Etherpad Lite del sistema de Documentos ha de efectuarse la instalación estandar de Etherpad Lite.