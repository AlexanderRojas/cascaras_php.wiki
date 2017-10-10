```PHP
<?php
/* Mientras esperamos Revisa éste código...
 *    "Introducción a RESTFull" 
 * Alexánder Rojas <MEDELLÍN PHP>
 *     12 de octubre de 2017
 *
 */

$respuesta = $_GET["respuesta"];  //SI o NO

eresFeliz($respuesta);

function eresFeliz($respuesta){    
    
    if ($respuesta=="SI"){

    	echo "Sigue haciendo lo mismo";

    } 
    else if ($respuesta=="NO"){

    	echo "Cambia algo en tu vida, 
    		por ejemplo empieza a estudiar Symfony";
    }
} 
```   
