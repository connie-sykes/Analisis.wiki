## Definicion
&emsp;&emsp;&emsp;Application Programming Interface

Punto de encuentro entre dos... cosas 

Estas interfaces reciben entradas y exponen salidas 

Son disenadas para interactuar con otros programas, pero pueden ser entendidas por humanos 

Encapsulan el estado de los objetos para que solo se modifiquen a atraves de las APIS \
&rdsh; no nos dice info sobre logica de negocio ni nada importante sobre construccion interna

Focus en API Web, accedidas mediante protocolo HTTP

Puede exponer muchas funciones segun el backend 

Ofrece manera de gestionar rendimiento, escalamiento y evolucion 

API es la cascara que ofrecen las apps web

App web se pueden construir como colecciones de recursos en servidores accesadas con verbos HTTP

Objetivo es interoperabilidad y escalabilidad

### Tipos de APIS
* Publicas: Propuestas como servicio o producto
* Privadas: Solo son consumidas por apps de la misma empresa

## API Web
Permiten su uso en variados sistemas, pero no es su objetivo

**No aseguran reuso ni lo quieren** \
&rdsh; Desacoplar es mejor que reusar \
&rdsh; Arquitectura de microservicios usan muchas APIS

Existen las salidas indirectas, que no vienen de una entrada, como puede ser el manejo de errores.

NO es lo mismo que una pagina

Son un producto de software en si mismo

Pueden cambiar con el tiempo manteniendo la interfaz

El alcance e impacto de los cambios difiere con una pagina

***
# API REST
Son aquellas que cumplen con el estilo de arquitectura REST
> Rest = Representational State Transfer

Facilita la constuccion de sistemas distribuidos: 
* Comunicar y procesar peticiones **eficiencia**
* Manejar mas peticiones **escalabilidad**
* Resistir ante fallas **confiabilidad**

El consumidor de la API decide que hace con lo pedido
&emsp; Si una interfaz recibe PROFESOR, la interfaz decide cuanta info mostrar del PROFESOR segun dispositivo

## Principios

#### Identificacion de recursos en solicitudes
Se identifican los recursos y se separan de las representaciones enviadas al cliente (URIS)

#### Administracion de recursos mediente representaciones
Cliente recibe archivos que representan recursos, y deben tener la info suficiente como para ser modificadas o eliminadas

#### Mensajes autodescriptivos
El mensaje es claro sobre la manera en la que se debe procesar la informacion

#### Hipermedios como motor del estado de la app
Despues de que el cliente acceda a un recurso, pueda descubrir todo el catalogo de posiblidades mediante hipervinculos

## Restricciones

#### 1. Arquitectura cliente-servidor
Compuesta por clientes, servidores y recursos. Administra solicitudes con HTTP

#### 2. Sistema sin estado
Info del cliente esta en su posesion, no en el servidor

#### 3. Almacenamiento en cache
Esto elimina necesidad de interaccion cliete-servidor. Indica si se puede y por cuanto tiempo

#### 4. Sistema en capas
Interacciones cliente-servidor son mediadas por capas como equilibrio de carga, caches compartidos o seguridad.

#### 5. Disponibilidad de codigo on demand
**OPCIONAL** Pueden ampliar funciones del cliente transfiriendo codigo

#### 6. Interfaz uniforme
Verbo HTTP + recurso

***

> ### HTTP REQUESTS
> **Headers:** Informativo, indican lenguaje esperado (HTML o JSON)
> **Method:** Verbo asociado
> **Content-Length:**  Solicitud POST o PUT se envia para checkear truncamiento
> **Content-Type:** Formato del contenido del body (json)
> **Body:** Para GET puede ir vacio

> ### Formatos representaciones
> **Representan DATA TRANSFER OBJECTS (DTOs)**

> JSON
> * Datos van en pares {}
> * Datos son separados por comas
> * Llaves encapsulan objetos {}
> * Corchetes encapsulan arreglos []

> XML
> * Todo archivo tiene elemento raiz
> * Todo elmento tiene etiqueta de cierre
> * Etiquetas case sensitive
> * Elementos pueden anidarse
> * Atributos encerrados por comillas


***

## Diseno API RESTful
 Las acciones son implementadas con verbos GET, POST, PUT, DELETE

> ### URI (Uniform Resource Identifier)
> Indentifica un recurso sin revelar info (como el rut)

> Consiste de:
> * **Scheme:** info del protocolo
> * **Authority:** dominio \
> Usar subdominios para agrupar logicamente recursos

> * **Port number:** puerto
> * **Path:** ruta exacta \
> Usar "/" para jerarquia entre recursos \
> Usar "-" o "_" para lectura de nombres largos \
> Evitar extension archivos

> * **Query:** accion de consulta \
> Usar & para separar parametros

> > https://example.org/test/test1?search=test-question \
> > scheme = https, authority = example.org, path = test/test1, query = search=test-question

Las URIS deben opacas (no revelar info)

Errores que afectan esto:
* Usar headers personalizados para procesamiento (solo para info, no procesamiento)
* Usar recursos como gateways (NO usar recurso generico endpoint para solicitar filtrado de info) 
* Solicitar al cliente construir la URI para acceder a otro recurso (No usar parametros en respuesta, sino retornar el link completo)

## Seguridad e idempotencia
**Seguridad:** No causar efectos secundarios
**Idempotencia:** Proveer igual respuesta a igual parametro
**No son propiedades intrinsecas a los metodos** , sino garantias para los clientes.

| Metodo | Seguridad | Idempotencia|
|:-------|:---------:|:-----------:|
|GET|SI|SI
|HEAD|SI|SI|
|OPTIONS|SI|SI|
|PUT|NO|SI|
|DELETE|NO|SI|
|POST|NO|NO|

Seguro &rarr; read-only, pero no implica que el servidor deba responder lo mismo

Idempotente &rarr; repetir request es igual a enviarlo una sola vez \
&emsp; Da igual hacer 200 PUT, siempre responde con "Actualizado"
&emsp; En DELETE es complicado, la primera vez retorna "200 OK", pero luego como ya no existe retorna "404 Not Found"

## Asincronia
POST y DELETE puede ser asincronico, especificando un OK para en ejecucion, y Accpeted para enqueued

# Diseno APIS, paso a paso
Mal diseno &rarr; negocio no puede crecer

Debe existir un proceso riguroso, sistematico, eficaz y eficiente.

**Identificar Actores y Tareas**
* Objetivo: elaborar casos de uso y/o diagramas de secuencia en la busqueda de algun objetivo del actor primario
* Entradas: Requisitos funcionales y no funcionales
* Salidas esperadas: Casos de uso/Diagramas de secuencia

**Identificar Recursos y Candidatos a API**
* Objetivo: DEterminar recursos que el actor primario desea acceder para alcanzar su objetivo
* Entradas: Casos de uso y/o Diagramas de secuencias
* Salidas: Modelo de API beta

**Como identificamos recursos**
Analizar diagramas buscando sustantivos (susceptibles a ser creados, buscados, actualizados, borrados)

Granularidad debe estar en funcion de eficiencia en uso de red, tamano reprsentacion y conveniencia

Como su uso sera por un cliente desarrollador, evitar mapeo directo entre entidades y recursos

Recursos similares se agrupan en colecciones (user &rarr; users)

**Validar Modelos API**
* Objetivo: Revisar y aprobar modelos, sino, se revisa y promueve mejoras necesarias
* Entradas: Modelo API beta
* Salidas: Modelo de API :D 

**Elaborar estructura de recursos**
* Objetivo: Determinar relaciones (independencia, dependencia, asociatividad) entre recursos del modelo
* Entradas: Modelo API 
* Salidas: Diseno API beta

**Mapear ciclo de vida**
* Objetivo: Determinar operaciones fisicas (verbos HTTP) asociadas a recursos
* Entradas: Modelo API 
* Salidas: Diseno API beta

**Mapear codigos de respuesta**
* Objetivo: Determinar codigos de respuesta asociados a operaciones fisicas
* Entradas: Modelo API 
* Salidas: Diseno API beta

**Validar Diseno**
* Objetivo: Determinar si el diseno cumple con los requisitos. \
Contempla unificacion de recursos, estructura recursos, operaciones, ejemplos, especificacion formal (RAML), proceso de ser el caso.
* Entradas: Diseno API beta
* Salidas: Diseno de API :D   

**Documentar API**
* Objetivo: Elaborar documentacion formal, se hace de forma paralela (toda la info relevante se registra) \
Se puede hacer usando RAML (Restful API Modeling Languaje)
* Entradas: 
* Salidas: Documentacion API 

