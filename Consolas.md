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

                

