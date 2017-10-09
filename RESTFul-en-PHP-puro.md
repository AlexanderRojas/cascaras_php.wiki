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