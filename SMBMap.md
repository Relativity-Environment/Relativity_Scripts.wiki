SMBMap permite enumerar las unidades de red compartidas por samba en un dominio y fue diseñada para detectar archivos sensibles dentro de una organización compartidos por SMB. 

Enumera las unidades compartidas, los permisos de las unidades, los contenidos compartidos, la funcionalidad de load/download, la coincidencia de patrones de descarga automática de nombres de archivo y la ejecución de comandos remotos. 

URL PROYECTO: [https://github.com/ShawnDEvans/smbmap](https://github.com/ShawnDEvans/smbmap)

## Uso básico

Ejemplos:

`./smbmap.py -u jsmith -p password1 -d workgroup -H 192.168.0.1`

`./python smbmap.py -u jsmith -p 'aad3b435b51404eeaad3b435b51404ee:da76f2c4c96028b7a6111aef4a50a94d' -H 172.16.0.20`

`./python smbmap.py -u 'apadmin' -p 'asdf1234!' -d ACME -Hh 10.1.3.30 -x 'net group "Domain Admins" /domain'`