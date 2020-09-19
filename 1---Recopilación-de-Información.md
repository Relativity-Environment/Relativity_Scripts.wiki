# Asnlookup (Como hacerlo trabajar en Windows)

Esta herramienta buscará en una base de datos actualizada el ASN de una organización específica y luego usará este último para buscar todas las direcciones IP (IPv4 e IPv6) registradas y propiedad de la organización.

## Agregar la licencia de Maxmind

info: [https://github.com/yassineaboukir/Asnlookup#usage](https://github.com/yassineaboukir/Asnlookup#usage)

1. Crear una cuenta de usuario gratuita

* [https://www.maxmind.com/en/geolite2/signup](https://www.maxmind.com/en/geolite2/signup)

2. Generar una nueva clave de licencia

* `My Licenese Key > Generate new license key` > Elegir _No_ para _Will this key be used for GeoIP Update?_

3. Agregar clave de licencia al 'config.py'

4. Una vez introducida la licencia, editar el archivo _asnlookup.py_ , agregando después de _import os_:

   - en caso de que 'RELATOOLS' se encuentre en el disco _C:_ 

* `os.system('python C:\RelaTools\Asnlookup\asnlookup.py')`

* `os.system('python C:\RelaTools\Asnlookup\config.py')`

5. Ahora ir a la sección de descargas de [GEOIP](https://www.maxmind.com/en/accounts/361367/geoip/downloads)


