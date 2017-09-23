# MySQL

Definir Collation utf8: 
- cambiar a usuario root  con: alexander@LinuxPC:/var/www$ sudo su
- Cambiar a carpeta /etc/mysql con: root@LinuxPC:/var/www# cd /etc/mysql
- Entrar, con vim, a los archivos de configuración de mysql para buscar collation
- Editar root@LinuxPC:/etc/mysql/mysql.conf.d# vim mysqld.cnf
- collation-server   =  utf8mb4_general_ci
- caracter-set-server = utf8mb4
  
Entrar a MySQL : alexander@LinuxPC:/var/www$ mysql -u root -p

Ver las bases de datos existentes: mysql> show databases;

Borrar base de datos: mysql> drop database cascaras_php;

Crearuna base de datos: mysql> CREATE DATABASE cascaras;

Crear un nuevo usuario: mysql> CREATE USER 'cascarasuser'@'localhost' IDENTIFIED BY 'C45c4r45.pass';

Dar Privilegios : mysql> GRANT ALL PRIVILEGES ON cascaras.* TO 'cascarasuser'@'localhost';

mysql> FLUSH PRIVILEGES;

El comando mencionado anteriormente fuerza la recarga de esta caché, leyéndola directamente de disco (o de la caché del sistema de archivos), tal y como el manual de referencia de MySQL indica claramente (teniendo incluso su propia sección When Privilege Changes Take Effect “Cuándo tienen efecto los cambios de privilegios”). Sin embargo, su ejecución es totalmente innecesaria en la mayoría de los casos prácticos porque: ... https://dbahire.com/dejad-de-usar-flush-privileges/

Salir: mysql> quit

Entrar con nuevo usuario: root@LinuxPC:/etc/mysql# mysql -u cascarasuser -p

Usar la base nueva: mysql> use cascaras;

Crear tabla: CREATE TABLE cascaras (preg VARCHAR(100), resp1 VARCHAR(100), resp2 VARCHAR(100), resp3 
VARCHAR(100), resp4 VARCHAR(100));

Comprobar la tabla:mysql> describe cascaras;

Añadir Registros: INSERT INTO cascaras VALUES ('PHP es un acrónimo recursivo que significa: ', 'Processador Hypermedia Professional', 'Processador HTTP', 'Processador Hypertext HTTP', 'Hypertext Preprocessor');
Comprobar los datos: mysql> SELECT * FROM cascaras;

# Git
Clonar: root@LinuxPC:/var/www# git clone https://github.com/Fullceng/cascaras_php.git
Comprobar: root@LinuxPC:/var/www# ls -lart

Cualquier proceso en Linux pertenece a un usuario. Ejecutanto el comando 'ps aux' se ven todos los procesos con sus propietarios y ejecutando 'top' se ven en tiempo real. 

Ver los usuarios: root@LinuxPC:/var/www# cat /etc/passwd

Ver los grupos: root@LinuxPC:/var/www# cat /etc/group

Cambiar usuario y grupo de la carpeta para no dejarla con root: root@LinuxPC:/var/www# chown alexander:alexander cascaras_php -R

Para ver quién lanza los servicios y saber a quien darle permisos: root@LinuxPC:/var/www/cascaras_php# ps aux | egrep '(apache|httpd)'

Dar permiso a apache sobre el proyecto: root@LinuxPC:/var/www# setfacl -R -m u:www-data:rX cascaras_php
En otras carpetas tal vez haya que dar permiso de escritura como en var/logs y var/cache

# Configurar Apache

Importante: Hacer copias de seguridad antes de modificar los archivos.

Activar rewrite: root@LinuxPC:/etc/apache2# a2enmod rewrite rewrite - service apache2 restart

Se aconseja NO usar archivos .htaccess
https://httpd.apache.org/docs/current/es/howto/htaccess.html

Más bien hacer configuraciones en los ficheros de configuración principal httpd.conf.

Buscar dónde está configurado el DocumentRoot en vim  es con /DocumentRoot. Primero en apache2.conf donde no lo encontramos pero aquí tendremos que volver porque el DocumentRoot está limitado a estas configuraciones de este archivo. Entramos a sites-available y abrimos el que está por defecto root@LinuxPC:/etc/apache2/sites-available# vim 000-default.conf  y modificamos  DocumentRoot /var/www/html/cascaras_php y volvemos al apache2.conf para configurar justamente ese directorio acabamos de apuntar a nuestro proyecto. Ubicamos:

<Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
</Directory>
Options Indexes FollowSymLinks,se elimina para que nadie que no sepa una dirección no va a poder seguir los directorios

Y lo cambiamos por:

      <IfModule mod_rewrite.c>
                Options -Multiviews
                RewriteEngine On
                RewriteRule ^([a-zA-Z_-]*)$ index.php?action=$1
                RewriteRule ^([a-zA-Z_-]*)/([0-9]+) index.php?action=$1&id=$2 [L,QSA]
#       </IfModule>


# vim 

vi / vim mostrar número de línea de comandos

Para mostrar números de línea en el lateral izquierdo de una ventana, escriba cualquiera de las siguientes:

:set number
o
:set nu

Para deshabilitar el número de línea nuevamente se debe entrar con el mismo comando:
:set nu!

Si usted necesita el número cada vez que inicia su vi / vim, añada la línea siguiente línea a su archivo ~/.vimrc:
set number
Guardar y cerrar el archivo.

Saltar a la línea particular de un intérprete de comandos, escriba:
$ vi +linenumber file.c
$ vi +300 initlib.c





                

