## SOAP vs REST

Recodar: SOAP y REST no se pueden comparar directamente, ya que el primero es un protocolo (o al menos trata de ser) y el segundo es un estilo arquitectónico. 

SOAP requiere de un contrato server-cliente  **WSDL** que indica a un cliente cómo componer una solicitud de servicio web y describe la interfaz que proporciona el proveedor del servicio. (licencias Nokia)

```xml
<? xml version = "1.0"?>
<application xmlns: xsd = "http://www.w3.org/2001/XMLSchema"
  xmlns: yn = "urn: yahoo: yn"
  xmlns: ya = "urn: yahoo: api"
  xmlns = "http://research.sun.com/wadl">
 
  <gramáticas>
    <incluyen href = "NewsSearchResponse.xsd" />

    <incluyen href = "NewsSearchError.xsd" />
  </ grammars>
  
  <resources base = "http://api.search.yahoo.com/NewsSearchService/V1/">
    <resource uri = "newsSearch">
      <method href = "# search" />
    </ resource>

  </ resources>
    
  <method name = "GET" id = "search">
    <request>
      <query_variable name = "appid" type = "xsd: string" required = "true" />
      <query_variable name = "query" tipo = "xsd: string" required = "true" />
      <query_variable name = "tipo" tipo = "xsd: string" />

      <query_variable name = "results" type = "xsd: int" />
      <query_variable name = "start" type = "xsd: int" />
      <query_variable name = "sort" type = "xsd: string" />
      <query_variable name = "language" type = "xsd: string" />
    </ request>
    <respuesta>

      <representación mediaType = "application / xml" element = "yn: ResultSet" />
      <fault id = "SearchError" status = "400" mediaType = "application / xml"
        element = "ya: Error" />
    </ response>
  </ method>

</ application>
```
Entonces SOAP ...
![Diagrama SOAP](https://github.com/AlexanderRojas/cascaras_php/blob/master/img/soap_ws.png)

REST va simple y llanamente sobre HTTP.
![Diagrama REST](https://github.com/AlexanderRojas/cascaras_php/blob/master/img/rest_ws.png)

La principal diferencia entre SOAP y REST es el grado de acoplamiento entre las implementaciones de cliente y servidor.   
### Cliente SOAP ---> Aplicación de escritorio personalizada, estrechamente acoplada al servidor. Logica negocio.   
### Cliente REST ---> Navegador. Es un cliente genérico que sabe cómo usar un protocolo y métodos estandarizados. Quítele la capa de red soap.     
### REST no es REST sin **hipermedia y HATEOAS**.    
### REST es el estilo arquitectónico de la **propia web.** 

Sin embargo podemos desglosar en:

![Cuadro comparativo](https://github.com/AlexanderRojas/cascaras_php/blob/master/img/res_soap.jpg)



  


