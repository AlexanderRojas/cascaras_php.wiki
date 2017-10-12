
## Pasos a Seguir.

Cambiar en config el driver 
- No olvidar Crear BD con  bin/console doctrine:database:create
y crear el schema.

- Aunque hay alternativas tal vez la forma  más rapida es utilizando el bundle El cual instala los más conocidos  FOSRESBUNDLE  y JMSSeerializer

------------------------------------------------------

Pasos para lograr el ejemplo del proyecto que va adjunto no hay que reahacerlos ( clona y realiza un composer update )

1. Instalar Symfony 3 Starndard Edition
2. Configurar driver de la BD  y parámetros de conexión
3. Crear  la entity que para este caso es Pregunta.
4. Actualizar el Schema 
5. Instalar el Bundle  voryx/restgeneratorbundle 
    con:   composer.phar require voryx/restgeneratorbundle dev-master
 6.Generar el controlador
   bin/console voryx:generate:rest --entity="AppBundle:Preguntas"


Al seguir los pasos de la generación obtenemos:

1. Controlador preparado para recibir las peticiones REST
2. Los siguientes End-Points

cget_preguntas             GET      ANY      ANY    /api/preguntas.{_format}           
get_preguntas              GET      ANY      ANY    /api/preguntas/{entity}.{_format}  
post_preguntas             POST     ANY      ANY    /api/preguntas.{_format}           
put_preguntas              PUT      ANY      ANY    /api/preguntas/{entity}.{_format}  
patch_preguntas            PATCH    ANY      ANY    /api/preguntas/{entity}.{_format}  
delete_preguntas           DELETE   ANY      ANY    /api/preguntas/{entity}.{_format}  


Ejemplo con PostMan para un POST en el endpoint de preguntas para creacion

Inline image 1

GET el generador creo un controlador que devuelve en el "endpoint" distintos formatos 

http://127.0.0.1:8000/api/preguntas.json
http://127.0.0.1:8000/api/preguntas.xml