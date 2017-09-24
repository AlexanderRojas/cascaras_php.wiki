Resumen de cómo funciona la configuración de Apache 2 en Debian:
La configuración del servidor web de Apache 2 en Debian es bastante diferente a la sugerida por upstream para configurar el servidor web. Esto se debe a que la instalación predeterminada de Debian por parte de Debian intenta que la adición y eliminación de módulos, hosts virtuales y directivas de configuración adicionales sean lo más flexibles posible, para que la automatización de los cambios y la administración del servidor sea lo más fácil posible.

Se divide en varios archivos que forman la jerarquía de configuración descrita a continuación, todos ubicados en el directorio / etc / apache2 /:

/ etc / apache2 /
       | - apache2.conf
       | `- ports.conf
       | - mods-enabled
       | carga
       | `- * .conf
       | --conf habilitado
       | `- * .conf
      `- sitios habilitados
               `- * .conf
apache2.conf es el archivo de configuración principal (este archivo). Pone las piezas juntas incluyendo todos los archivos de configuración restantes al iniciar el servidor web.

* ports.conf siempre se incluye desde el archivo de configuración principal. Se supone que determinar los puertos de escucha para las conexiones entrantes que se pueden personalizar en cualquier momento.

* Los archivos de configuración de los directorios mods-enabled /, conf-enabled / y sites-enabled contienen fragmentos de configuración particulares que gestionan módulos, fragmentos de configuración global o configuraciones de host virtual, respectivamente.

Se activan mediante enlaces simbólicos de los archivos de configuración disponibles de sus respectivas partes disponibles. Estos deben ser manejados usando nuestros ayudantes a2enmod / a2dismod, a2ensite / a2dissite y a2enconf / a2disconf. Consulte sus respectivas páginas de manual para obtener información detallada.

* El binario se llama apache2. Debido al uso de variables de entorno, en la configuración predeterminada, apache2 debe iniciarse / detenerse con /etc/init.d/apache2 o apache2ctl. Llamar a / usr / bin / apache2 directamente no funcionará con la configuración predeterminada.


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
