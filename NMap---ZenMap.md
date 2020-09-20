Nmap ("Network Mapper") es una utilidad de código abierto para el descubrimiento de redes y la auditorías de seguridad. Sirve para tareas de inventariado de red o la supervisión del tiempo de actividad del host o del servicio. Nmap utiliza paquetes de IP sin procesar para determinar qué hosts están activos en una red, los nombres y versiones de las aplicaciones que ofrecen esos hosts, qué sistemas operativos y versiones se están ejecutando, qué tipo de filtros de paquetes/firewalls están en uso y docenas de otras características. Fue diseñado para escanear rápidamente redes grandes, pero funciona bien con un único hosts.

ZenMap se trata de la aplicación gráfica(GUI) de NMap.

URL PROYECTO: [https://nmap.org/](https://nmap.org/)


## Uso básico

Nmap se ejecuta desde cualquier terminal en Relativity Tools.

`nmap -v -A scanme.nmap.org`

`nmap -v -sn 192.168.0.0/16 10.0.0.0/8`

`nmap -v -iR 10000 -Pn -p 80`


## Guía Avanzada

El Centro Cristológico Nacional ofrece una [Guía Avanzada NMAP](https://concienciat.gva.es/wp-content/uploads/2018/03/infor_guia_avanzada_nmap.pdf)



