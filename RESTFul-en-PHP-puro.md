El objetivo de este ejemplo es repasar los conceptos de RESTFul.

Se tiene una base de datos con preguntas sobre PHP. Para cada pregunta se tiene la respuesta correcta y otras 3 respuestas incorrectas. Es decir cada registro consta de un id tipo entero y 5 campos tipo texto.

### Tabla cascaras
|nombre_campo|Tipo_dato|
|----|-----|
|id|entero|
preg|texto|
resp1|texto|
resp2|texto|
resp3|texto|
resp4|texto|

### MySQL 
CREATE TABLE cascaras (preg VARCHAR(100), resp1 VARCHAR(100), resp2 VARCHAR(100), resp3 VARCHAR(100), resp4 VARCHAR(100));

CREATE TABLE `cascaras`.`cascaras` ( `id` INT NOT NULL , `preg` VARCHAR(100) NOT NULL , `resp1` VARCHAR(100) NOT NULL , `resp2` VARCHAR(100) NOT NULL , `resp3` VARCHAR(100) NOT NULL , `resp4` VARCHAR(100) NOT NULL ) ENGINE = MyISAM CHARSET=utf8mb4 COLLATE utf8mb4_general_ci;

SELECT * FROM `cascaras`;

SELECT * FROM `cascaras` WHERE 1

UPDATE `cascaras` SET `resp1` = 'PHP 6.5' WHERE `cascaras`.`id` = 1;

INSERT INTO `cascaras` (`id`, `preg`, `resp1`, `resp2`, `resp3`, `resp4`) VALUES (NULL, 'Pregunta prueba', 'Respuesta1 prueba delete', 'Respuesta2 prueba delete', 'Respuesta3 prueba delete', 'Respuesta4 prueba delete');

INSERT INTO `cascaras` (`id`, `preg`, `resp1`, `resp2`, `resp3`, `resp4`) VALUES (NULL, 'Cuál es la última versión Estable de PHP (12 de octubre 2017).', 'PHP 6', 'PHP 5.6.31', 'PHP 7.1.9', 'PHP 7.1.10'), (NULL, 'El creador de PHP es:', 'Mark R. Zuckerberg', 'Thomas R. Torvalds ', 'Lerdorf T. Rasmus', 'Rasmus Lerdorf');

DELETE FROM `cascaras` WHERE `cascaras`.`id` = 3;

***

### ENDPOINTS

[OPTIONS] /cascaras ------->  Lista los Endpoins con métodos permitidos y formatos ofrecidos.      
[HEAD] /cascaras -------------->  recorre todos los enlaces para chequear que no estén rotos.   
[GET] / ----------------------->  host documentación.      
[GET] /cascaras/{formato} ----->  Lista de todas las preguntas y respuestas.   
[GET] /cascaras/{id}/{formato}->  Una única pregunta cuyo cascaras.id = id con sus respuestas.   
[POST] /cascaras -------------->  Crea una nueva pregunta y sus respuestas.    
[PUT] /cascaras/{id} ---------->  Modificar una pregunta o respuesta.   
[DELETE] /cascaras/{id} ------->  Borrar una pregunta totalmente.     

***

Formatos:  

1. html
2. xml
3. JSON

[Código ](https://github.com/AlexanderRojas/cascaras_php)




         



 


