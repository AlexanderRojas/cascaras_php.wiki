Este es el archivo de configuración principal del servidor Apache. Contiene las directivas de configuración que dan instrucciones al servidor. Consulte http://httpd.apache.org/docs/2.4/ para obtener información detallada sobre las directivas y /usr/share/doc/apache2/README.Debian acerca de las sugerencias específicas de Debian.

# Resumen de cómo funciona la configuración de Apache 2 en Debian:

La configuración del servidor web de Apache 2 en Debian es bastante diferente a la sugerida para configurar el servidor web. Esto se debe a que la instalación predeterminada de Debian por parte de Debian intenta que la adición y eliminación de módulos, hosts virtuales y directivas de configuración adicionales sean lo más flexibles posible, para que la automatización de los cambios y la administración del servidor sea lo más fácil posible.

Se divide en varios archivos que forman la jerarquía de configuración descrita a continuación, todos ubicados en el directorio /etc/apache2/:

/etc/apache2 /

       | -- apache2.conf
       
       |       '- ports.conf
          
       | -- mods-enabled
       
       |       |-- *.load
       
       |       '-- *.conf
       
       | --conf-enabled
       
       |        '-- *.conf
       
       '-- sites-enabled

               '--* .conf
Este archivo apache2.conf es el archivo de configuración principal. Pone las piezas juntas incluyendo todos los archivos de configuración restantes al iniciar el servidor web.

* ports.conf siempre se incluye desde el archivo de configuración principal. Se supone que determina los puertos de escucha para las conexiones entrantes que se pueden personalizar en cualquier momento.

* Los archivos de configuración de los directorios mods-enabled/, conf-enabled/ y sites-enabled/ contienen fragmentos de configuración particulares que gestionan módulos, fragmentos de configuración global o configuraciones de host virtual, respectivamente.

Se activan mediante enlaces simbólicos de los archivos de configuración disponibles desde sus respectivas homólogos *-availables. Estos deben ser manejados usando nuestros ayudantes a2enmod/a2dismod, a2ensite/a2dissite y a2enconf/a2disconf. Consulte sus respectivas páginas de manual para obtener información detallada.

* El binario se llama apache2. Debido al uso de variables de entorno, en la configuración predeterminada, apache2 debe started/stopped con /etc/init.d/apache2 o apache2ctl. Llamar a /usr/bin/apache2 directamente no funcionará con la configuración predeterminada.


Configuración global:

ServerRoot: La parte superior del árbol de directorios en el que se guardan los archivos de configuración, error y registro del servidor.

¡NOTA! Si tiene la intención de colocarlo en un sistema de archivos montado en NFS (o de otra manera en red), lea la documentación de Mutex (disponible en <URL: http: //httpd.apache.org/docs/2.4/mod/core.html#mutex> ); usted se ahorrará muchos problemas.

No agregue una barra diagonal al final de la ruta del directorio.

ServerRoot "/ etc / apache2"

El archivo de bloqueo de serialización de aceptación DEBE SER ALMACENADO EN UN DISCO LOCAL.

Archivo Mutex: $ {APACHE_LOCK_DIR} por defecto

PidFile: El archivo en el que el servidor debe registrar su número de identificación de proceso cuando se inicia.
Esto debe establecerse en / etc / apache2 / envvars

PidFile $ {APACHE_PID_FILE}

Timeout: El número de segundos antes de recibir y envía tiempo de espera.

Tiempo de espera 300

KeepAlive: Permite o no permitir conexiones persistentes (más de una solicitud por conexión). Ajuste a "Off" para desactivar.
KeepAlive On

MaxKeepAliveRequests: El número máximo de solicitudes que se deben permitir durante una conexión persistente. Establecer en 0 para permitir una cantidad ilimitada.
Le recomendamos que deje este número alto, para obtener el máximo rendimiento.

MaxKeepAliveRequests 100

KeepAliveTimeout: Número de segundos que se esperan para la siguiente solicitud del mismo cliente en la misma conexión.

KeepAliveTimeout 5


Éstas deben definirse en / etc / apache2 / envvars
Usuario $ {APACHE_RUN_USER}
Grupo $ {APACHE_RUN_GROUP}

HostnameLookups: Anote los nombres de los clientes o simplemente sus direcciones IP, por ejemplo, www.apache.org (on) o 204.62.129.132 (desactivado).
El valor predeterminado está desactivado porque sería mejor para la red si la gente tuviera que activar a sabiendas esta característica, ya que habilitarla significa que cada solicitud de cliente resultará en al menos una solicitud de búsqueda al servidor de nombres.

HostnameLookups Off

ErrorLog: La ubicación del archivo de registro de errores.
Si no especifica una directiva ErrorLog dentro de un contenedor <VirtualHost>, los mensajes de error relacionados con ese host virtual se registrarán aquí. Si * do * define un archivo de registro de error para un contenedor <VirtualHost>, los errores del host se registrarán allí y no aquí.

ErrorLog $ {APACHE_LOG_DIR} /error.log

LogLevel: controla la gravedad de los mensajes registrados en error_log.
Valores disponibles: trace8, ..., trace1, debug, info, aviso, warn, error, crit, alert, emerg. También es posible configurar el nivel de registro para módulos particulares, p. "Información de LogLevel ssl: warn"

Advertencia de LogLevel

Incluir lista de puertos para escuchar en
Incluye ports.conf


Establece el modelo de seguridad predeterminado del servidor Apache2 HTTPD. No permite el acceso al sistema de archivos raíz fuera de / usr / share y / var / www.
El primero es utilizado por las aplicaciones web empaquetadas en Debian, este último puede ser utilizado para los directorios locales servidos por el servidor web. Si
su sistema está sirviendo el contenido de un sub-directorio en / srv usted debe permitir el acceso aquí, o en cualquier anfitrión virtual relacionado.
<Directorio>
       Opciones Índices FollowSymLinks
       AllowOverride Ninguno
       Requiere todo negado
</ Directory>

<Directorio / usr / share>
        AllowOverride Ninguno
        Requiere todo concedido
</ Directory>

<Directory /var/www/cascaras_php.com/public_html>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
  <IfModule mod_rewrite.c>
        Options -Multiviews
        RewriteEngine On
        RewriteRule ^([a-zA-Z_-]*)$ public_html/index.php?action=$1
        RewriteRule ^([a-zA-Z_-]*)/([0-9]+) public_html/index.php?action=$1&id=$2 [L,QSA]
  </IfModule>

</Directory>

<Directorio / srv />
       Opciones Índices FollowSymLinks
       AllowOverride Ninguno
       Requiere todo concedido
</ Directory>




AccessFileName: nombre del archivo que se busca en cada directorio para directivas de configuración adicionales. Véase también la directiva AllowOverride.

AccessFileName .htaccess

Las siguientes líneas impiden que los archivos .htaccess y .htpasswd se
consultados por los clientes Web.

<FilesMatch "^ \. Ht">
Requiere todo negado
</ FilesMatch>

Las directivas siguientes definen algunos apodos de formato para su uso con una directiva CustomLog.

Éstas se desvían de las definiciones de formato de registro común en que utilizan% O (los bytes reales enviados incluidos los encabezados) en lugar de% b (el tamaño del archivo solicitado), ya que este último hace imposible detectar peticiones parciales.

Tenga en cuenta que no se recomienda el uso de% {X-Forwarded-For} i en lugar de% h.
En su lugar, utilice mod_remoteip.

LogFormat "% {% v:% p% h% l% u% t \"% r \ "%
LogFormat "% {% {% {% {% {% {% {% {\ '
LogFormat "% h% l% u% t \"% r \ "%> s% O" común
LogFormat "% {Referer} i ->% U" referer
LogFormat "% {Agente de usuario} i" agente

La inclusión de directorios ignora los archivos de copia de seguridad de los editores y dpkg,
vea README.Debian para más detalles.

Incluir fragmentos genéricos de extractos
IncludeOptional conf-enabled / * .conf

Incluya las configuraciones de host virtual:
IncludeOptional sites-enabled / * .conf

vim: sintaxis = apache ts = 4 sw = 4 pts = 4 sr noet

