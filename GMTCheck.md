La herramienta extrae del certificado la zona horaria donde supuestamente vive el desarrollador.

Lee un fichero jar o apk y, si está firmado:

* Intentará extraer el fichero UTC de un certificado.

* Intentará leer la hora del último fichero creado en la compilación (normalmente el fichero .sf en el directorio META-INF).

* Hará las cuentas y dirá en qué zona horaria vive el desarrollador, asumiendo que la creación del certificado y la compilación han ocurrido en el mismo momento (minuto arriba, minuto abajo).

Masi info: [https://www.elevenpaths.com/es/labstools/gmtchecksp/index.html](https://www.elevenpaths.com/es/labstools/gmtchecksp/index.html)