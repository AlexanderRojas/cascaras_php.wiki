# REST
## Transferencia de Estado Representacional (REpresentational State Transfer)
Es un estilo de arquitectura software para sistemas hipermedia distribuidos como la World Wide Web. El término se originó en el año 2000, en una tesis doctoral sobre la web escrita por Roy Fielding, uno de los principales autores de la especificación del protocolo HTTP y ha pasado a ser ampliamente utilizado por la comunidad de desarrollo.

## Protocolo HTTP
HTTP fue desarrollado por el World Wide Web Consortium y la Internet Engineering Task Force, colaboración que culminó en 1999 con la publicación de una serie de RFC, el más importante de ellos es el RFC 2616 que especifica la versión 1.1. HTTP define la sintaxis y la semántica que utilizan los elementos de software de la arquitectura web (clientes, servidores, proxies) para comunicarse. HTTP es un protocolo sin estado, es decir, no guarda ninguna información sobre conexiones anteriores. El desarrollo de aplicaciones web necesita frecuentemente mantener estado. Para esto se usan las cookies, que es información que un servidor puede almacenar en el sistema cliente. Esto le permite a las aplicaciones web instituir la noción de sesión, y también permite rastrear usuarios ya que las cookies pueden guardarse en el cliente por tiempo indeterminado.

# SOAP
SOAP (originalmente las siglas de Simple Object Access Protocol) es un protocolo estándar que define cómo dos objetos en diferentes procesos pueden comunicarse por medio de intercambio de datos XML. Este protocolo deriva de un protocolo creado por Dave Winer en 1998, llamado XML-RPC. SOAP fue creado por Microsoft, IBM y otros. Está actualmente bajo el auspicio de la W3C. Es uno de los protocolos utilizados en los servicios Web.

# Servicios SOAP (Web Services)
son servicios que basan su comunicación bajo el protocolo SOAP (Simple Object Access Protocol) el cual este definido por Wikipedia como “protocolo estándar que define cómo dos objetos en diferentes procesos pueden comunicarse por medio de intercambio de datos XML”. Por lo tanto, queda claro que la comunicación se realiza mediante XML, lo cual nos debe de quedar muy claro, pues es en este aspecto donde radican las principales diferencias contra REST. Los servicios SOAP funcionan por lo general por el protocolo HTTP que es lo más común cuando invocamos un Web Services, sin embargo, SOAP no está limitado a este protocolo, si no que puede ser enviado por FTP, POP3, TCP, Colas de mensajería (JMS, MQ, etc). Pero como comentaba, HTTP es el protocolo principal.

## ¿Cuándo y Por qué Usar REST en vez de SOAP?
REST ya tiene unos años, pero en realidad tiene poco que se le empezó a dar la importancia que hoy tiene. REST es una tecnología mucho más flexible que transporta datos por medio del protocolo HTTP, pero este permite utilizar los diversos métodos que proporciona HTTP para comunicarse, como lo son GET, POST, PUT, DELETE, PATCH y a la vez, utiliza los códigos de respuesta nativos de HTTP (404,200,204,409). REST es tan flexible que permite transmitir prácticamente cualquier tipo de datos, ya que el tipo de datos está definido por el Header Content-Type, lo que nos permite mandar, XML, JSON, Binarios (imágenes, documentos), Text, etc. que contrasta con SOAP que solo permite la transmisión de datos en formato XML. A pesar de la gran variedad de tipos de datos que podemos mandar con REST, la gran mayoría transmite en JSON por un motivo muy importante, JSON es interpretado de forma natural por JavaScript, lo que ha hecho que frameworks como Angular y React se aprovechen al máximo, pues pueden enviar peticiones directas al servidor por medio de AJAX y obtener los datos de una forma nativa. Los formularios de HTML pueden ser apuntados a los servicios REST sin ningún problema (por ejemplo).
Otra de las grandes ventajas que presenta JSON sobre SOAP es el performance, ya que los JSON son considerablemente más livianos en peso y mucho más rápido en su procesamiento. Pero como ya vimos, el performance tiene un costo, y es la robustez del mensaje como tal.

Ahora bien, desde mi punto de vista REST debería ser utilizado para obtener datos en aplicaciones WEB que funcionan principalmente con el Modelo MVC del lado del cliente, es decir, que todos los procesamientos se realizan desde el navegador y que solo va al backend para obtener o actualiza la base de datos. Otra de las situaciones es cuando tenemos aplicaciones donde los recursos de procesamiento son bajos y con ancho de banda limitado, como sería el caso de las aplicaciones móviles o robótica.

## SOAP vs REST
Desafortunadamente, hay un montón de información errónea y conceptos erróneos alrededor de REST. No solo su pregunta y la respuesta de @cmd reflejan esas, sino la mayoría de las preguntas y respuestas relacionadas con el tema sobre Desbordamiento de pila.

SOAP y REST no se pueden comparar directamente, ya que el primero es un protocolo (o al menos trata de ser) y el segundo es un estilo arquitectónico. Esta es probablemente una de las fuentes de confusión alrededor, ya que la gente tiende a llamar a REST cualquier API HTTP que no sea SOAP.

Empujando las cosas un poco y tratando de establecer una comparación, la principal diferencia entre SOAP y REST es el grado de acoplamiento entre las implementaciones de cliente y servidor. Un cliente SOAP funciona como una aplicación de escritorio personalizada, estrechamente acoplada al servidor. Hay un contrato rígido entre el cliente y el servidor, y se espera que todo se rompa si cualquiera de los dos cambia algo. Necesita actualizaciones constantes después de cualquier cambio, pero es más fácil determinar si el contrato se está siguiendo.

Un cliente REST es más como un navegador. Es un cliente genérico que sabe cómo usar un protocolo y métodos estandarizados, y una aplicación tiene que encajar dentro de eso. No viola los estándares de protocolo creando métodos adicionales, aprovecha los métodos estándar y crea las acciones con ellos en su tipo de medio. Si se hace bien, hay menos acoplamiento, y los cambios pueden ser tratados con más gracia. Se supone que un cliente ingresa un servicio REST con cero conocimiento de la API, excepto para el punto de entrada y el tipo de medio. En SOAP, el cliente necesita conocimientos previos sobre todo lo que utilizará, o incluso no iniciará la interacción. Además, un cliente REST puede ser extendido por el código a petición suministrado por el propio servidor, siendo el ejemplo clásico el código JavaScript utilizado para impulsar la interacción con otro servicio en el lado del cliente.

Creo que estos son los puntos cruciales para entender qué es REST y cómo se diferencia de SOAP:

REST es independiente del protocolo. No está acoplado a HTTP. Bastante como usted puede seguir un acoplamiento del ftp en un Web site, una aplicación de REST puede utilizar cualquier protocolo para el cual hay un esquema URI estandarizado.
REST no es una asignación de CRUD a métodos HTTP. Lea esta respuesta para una explicación detallada sobre eso.
REST está tan estandarizado como las piezas que está utilizando. La seguridad y la autenticación en HTTP están estandarizadas, por lo que eso es lo que se usa al hacer REST sobre HTTP.
REST no es REST sin hipermedia y HATEOAS. Esto significa que un cliente sólo conoce el punto de entrada URI y se supone que los recursos devuelven los vínculos que el cliente debe seguir. Los generadores de documentación de fantasía que dan patrones URI para todo lo que puede hacer en un REST API perder el punto por completo. No sólo documentan algo que se supone que está siguiendo el estándar, sino que cuando lo hace, está acoplando el cliente a un momento en particular en la evolución de la API y cualquier cambio en la API tiene que ser documentado y aplicado, o se romperá.
REST es el estilo arquitectónico de la propia web. Cuando ingresa Desbordamiento de pila, sabe qué es un usuario, una pregunta y una respuesta, conoce los tipos de medios y el sitio web le proporciona los vínculos a ellos. Un REST API tiene que hacer lo mismo. Si diseñamos la web de la forma en que la gente piensa REST debe hacerse, en lugar de tener una página de inicio con enlaces a Preguntas y Respuestas, tendríamos una documentación estática explicando que para ver una pregunta, tienes que tomar el stackoverflow URI .com / questions / <id>, reemplazar id con el Question.id y pegarlo en su navegador. Eso es una tontería, pero eso es lo que mucha gente piensa que REST es.
Este último punto no puede enfatizarse lo suficiente. Si sus clientes están construyendo URIs a partir de plantillas en la documentación y no recibiendo enlaces en las representaciones de recursos, eso no es REST. Roy Fielding, autor de REST, dejó en claro en esta entrada del blog: Las API de REST deben estar basadas en el hipertexto.

Teniendo en cuenta lo anterior, te darás cuenta de que mientras REST no puede estar restringido a XML, para hacerlo correctamente con cualquier otro formato tendrás que diseñar y estandarizar algún formato para tus enlaces. Los hipervínculos son estándar en XML, pero no en JSON. Hay proyectos de normas para JSON, como HAL.

Finalmente, REST no es para todos, y una prueba de ello es cómo la mayoría de la gente resuelve sus problemas muy bien con las API HTTP que erróneamente llamaron REST y nunca aventurarse más allá de eso. REST es difícil de hacer a veces, especialmente al principio, pero se paga con el tiempo con una evolución más fácil en el lado del servidor, y la resistencia del cliente a los cambios. Si usted necesita algo hecho rápidamente y fácilmente, no se preocupa de conseguir el RESTO correcto. Probablemente no es lo que estás buscando. Si necesita algo que tendrá que permanecer en línea durante años o incluso décadas, entonces REST es para usted.

Como vimos en este análisis, no hay un claro ganador, pues tanto SOAP como REST siguen siendo muy útiles en condiciones diferentes, incluso existen aplicaciones que ya exponente todas sus API’s en SOAP y REST para asegurar que la integración con ellas sea lo más natural posible sin importar la aplicación con la que se estén integrado.

Cabe mencionar que REST ha estado tomando fuerza a una velocidad impresionante y más con la llegada de NodeJS y las bases de datos NoSQL como MongoDB. Sin embargo, el hecho de que REST tome fuerza, no significa que le esté quitando protagonismo a SOAP, pues recordemos que con la llegada del Internet de las cosas (IOT) cada vez se conectan más dispositivos a internet que necesitan ser integrados (una gran oportunidad para REST) y es donde REST está tomando la delantera.

La verdad es que el futuro no se ve claro, pero lo que, si es que a pesar de que REST siga tomando fuerza, SOAP sigue siendo una tecnología muy robusta y extremadamente utilizada por lo que una cosa si es segura, a SOAP todavía le queda un largo camino.


## Bibliografía:

www.wikipedia.org

www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm

www.oscarblancarteblog.com/2017/03/06/soap-vs-rest-2/

www.stackoverflow.com/questions/19884295/soap-vs-rest-differences







