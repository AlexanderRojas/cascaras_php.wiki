http://www.jc-mouse.net/proyectos/crea-un-servicio-web-rest-con-php-y-mysql

| Command | Description |
| --- | --- |
| ```PHP
<?php
/*
 *   Archivo parte de la charla:
 *    "Introducción a RESTFull" 
 * Alexánder Rojas <MEDELLÍN PHP>
 *     12 de octubre de 2017
 *
 */

$respuesta = $_GET["respuesta"];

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
```    |![hol](https://www.redeszone.net/app/uploads/2013/12/programacion_c.jpg?x=634&y=309)|
| `git diff` | Show file differences that **haven't been** staged |