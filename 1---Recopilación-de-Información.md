# Asnlookup* 

**ATENCIÓN: la herramienta no es completamente compatible y se requieren de las siguientes acciones para que funcione correctamente en Windows**

Esta herramienta buscará en una base de datos actualizada el ASN de una organización específica y luego usará este último para buscar todas las direcciones IP (IPv4 e IPv6) registradas y propiedad de la organización.

## Agregar la licencia de Maxmind y adaptarlo a Windows

info: [https://github.com/yassineaboukir/Asnlookup#usage](https://github.com/yassineaboukir/Asnlookup#usage)

1. Crear una cuenta de usuario gratuita

* [https://www.maxmind.com/en/geolite2/signup](https://www.maxmind.com/en/geolite2/signup)

2. Generar una nueva clave de licencia

* `My Licenese Key > Generate new license key` > Elegir _No_ para _Will this key be used for GeoIP Update?_

3. Agregar clave de licencia al 'config.py'

4. Una vez introducida la licencia, editar el archivo _asnlookup.py_ , agregando después de _import os_ las siguientes lineas:

  Suponiendo que la herramienta se encuentre en el disco _C:_ ...

* `os.system('python C:\RelaTools\Asnlookup\asnlookup.py')`

* `os.system('python C:\RelaTools\Asnlookup\config.py')`

5. Ahora ir a la sección de descargas de [GEOIP](https://www.maxmind.com/en/accounts/361367/geoip/downloads) y descargar manualmente _GeoLite2 ASN: CSV Format_

6. Descomprimir los dos CSV en la carpeta de instalación de _Asnlookup_ (_C:\Relatools\Asnlookup_) y la herramienta estará lista para poder usarse.

## Uso básico

`python asnlookup.py -o twitter`

`python asnlookup.py -n="--top-ports 65535" -o twitter`