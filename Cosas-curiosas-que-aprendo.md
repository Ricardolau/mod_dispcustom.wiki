# $_SERVER['HTTP_USER_AGENT']
La información de la petición actual que recibe el servidor, que proporciona el navegador de nuestro sistema operativo y dispositivo.

Me doy cuenta que el cliente web ( que genera la peticion) es decir nuestro navegador ,proporciona unos datos, pero según el navegador proporciona más omenos informacion de nuestro sistema y dispositivo.

Realice varias pruebas, como:

**DISPOSITIVO: TABLE SONY**
  -Navegador FIREFOX de table sony, no muestra version de android
  -Navegador defecto android, nos proporciona la version de android

DISPODITIVO: WINDOWS 8
- Explorer: No muestra nombre navegador, muestra sistema operativo y …
- Chorme: Muestra sistema operativo,  version y nombre de Navegador con su version.

DISPOSITIVO IPHONE:
- Navegador SAFARI muestra sistema operativo , con version, navegador y version.

DISPOSITIVO MOVIL BQ
- Navegador CHROME muestra sistemas operativo, nombre de movil , sistema operativo y version...



POR ESO HAY UN PROYECTO DE IMENSO QUE TRATA ESTA INSTRUCCION.
 https://github.com/browscap/browscap-php

Hay una web que nos informa de todos los datos que envia cliente web.
http://ifconfig.me/

En conclusión, hay navegadores que son mucho más seguros que otros,lo que tomán la mínima información posible de nosotros y otros que obtienen infomación que realmente no le es necesaria y incluso mucho **más intrusivo** con nuestra privacidad y seguridad.