...  en proceso de creación  ----
imgen APY conteniendo a ws

http://quediferenciahay.com/que-diferencia-hay-entre-api-y-servicio-web/   
https://www.youtube.com/watch?v=SXZ0kDZbOas    
https://code.tutsplus.com/tutorials/http-headers-for-dummies--net-8039    

## API --> Application Programming Interface.
Es un conjunto de funciones y procedimientos (o métodos, en la programación orientada a objetos) para ser utilizadas por otro software. La ofrecen ciertas bibliotecas como una capa de abstracción.


## WEB SERVICE --> Servicio Web
Un Servicio Web es un tipo de API, que casi siempre opera a través de HTTP.

Definición de servicio web por https://www.w3.org/TR/ws-gloss/:

"
Hay muchas cosas que podrían llamarse "servicios web" en el mundo en general. Sin embargo, a los efectos de este Grupo de Trabajo y de esta arquitectura, y sin perjuicio de otras definiciones, utilizaremos la siguiente definición:
Un servicio Web es un sistema de software diseñado para soportar la interoperabilidad de la interacción máquina-máquina en una red. Tiene una interfaz descrita en un formato procesable por máquina (específicamente WSDL). Otros sistemas interactúan con el servicio Web de una manera prescrita por su descripción utilizando mensajes SOAP, normalmente transmitidos utilizando HTTP con una serialización XML junto con otros estándares relacionados con la Web.
"
## Protocolo HTTP
HTTP fue desarrollado por el World Wide Web Consortium y la Internet Engineering Task Force, colaboración que culminó en 1999 con la publicación de una serie de RFC, el más importante de ellos es el RFC 2616 que especifica la versión 1.1. HTTP define la sintaxis y la semántica que utilizan los elementos de software de la arquitectura web (clientes, servidores, proxies) para comunicarse. HTTP es un protocolo sin estado, es decir, no guarda ninguna información sobre conexiones anteriores. 

## SOAP
SOAP (originalmente las siglas de Simple Object Access Protocol) es un protocolo estándar que define cómo dos objetos en diferentes procesos pueden comunicarse por medio de intercambio de datos XML. Este protocolo deriva de un protocolo creado por Dave Winer en 1998, llamado XML-RPC. SOAP fue creado por Microsoft, IBM y otros. Está actualmente bajo el auspicio de la W3C. Es uno de los protocolos utilizados en los servicios Web.

## Servicios SOAP (Web Services) ? 
Son servicios que basan su comunicación bajo el protocolo SOAP (Simple Object Access Protocol) el cual este definido por Wikipedia como “protocolo estándar que define cómo dos objetos en diferentes procesos pueden comunicarse por medio de intercambio de datos XML”. Los servicios SOAP funcionan por lo general por el protocolo HTTP que es lo más común cuando invocamos un Web Services, sin embargo, SOAP no está limitado a este protocolo, si no que puede ser enviado por FTP, POP3, TCP, Colas de mensajería (JMS, MQ, etc).

Resumen
Todos los servicios Web son API, pero todas las API no son servicios Web.
Es posible que los servicios Web no realicen todas las operaciones que realizaría una API.
Un servicio Web utiliza sólo tres estilos de uso: SOAP, REST y XML-RPC.
Mientras que la API puede utilizar cualquier estilo para la comunicación.
Un servicio web siempre necesita una red para su funcionamiento mientras que una API no necesita una red para su funcionamiento.
Una API facilita la interfaz directamente con una aplicación.