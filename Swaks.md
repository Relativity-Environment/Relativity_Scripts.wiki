Swaks es una herramienta para pruebas SMTP funcional, flexible, programable y orientada a transacciones. Las características incluyen: extensiones SMTP que incluyen TLS, autenticación, canalización, PROXY, PRDR y XCLIENT Protocolos que incluyen SMTP, ESMTP y LMTP Transportes que incluyen sockets de dominio UNIX, sockets de dominio de Internet (IPv4 e IPv6) y conductos a procesos generados .

URL PROYECTO: [https://github.com/jetmore/swaks](https://github.com/jetmore/swaks) || [https://jetmore.org/john/code/swaks/](https://jetmore.org/john/code/swaks/)

Guía uso x-conocimientos: [https://x-conocimientos.blogspot.com/2013/07/kali-linux-information-gathering-smtp.html](https://x-conocimientos.blogspot.com/2013/07/kali-linux-information-gathering-smtp.html)

## Uso básico

`perl .\swaks --to "alguna_cuenta@gmail.com" --from "tu_cuenta@tu_dominio.com" --server "tu_dominio.com:587" --auth LOGIN --auth-user "tu_cuenta@tu_dominio.com" --auth-password "tu_password" -tls`
