# Permisos 

En el proyecto, la cuenta de servicio y la cuenta de google que este ejecutando el código deben tener los siguientes permisos:
* logging.entries.creator
* logging.viewer
* logging.writer

Para la visualización de los registros, edición y creación desde el código.

El rol **logging.admin** concede acceso completo a la API de logging en el producto.

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/c1ff08d91a06d031bd3a5c06ea98785f.png)


>[!important]
>Para más detalle respecto de los permisos que se pueden conceder, visitar
>https://cloud.google.com/logging/docs/access-control?hl=es-419#overview
>https://cloud.google.com/logging/docs/access-control?hl=es-419#console_permissions


# Requerimientos
	google-cloud-logging
	fastapi-cloud-logging
Es necesario tener alguna extension de donde extraer las credenciales de la cuenta de servicio de google a utilizar en el ambiente de código, como **Google Cloud Code**


# Explorador de registros

## Acceso al explorador
Para acceder al explorador de registros, te diriges a la consola de google cloud correspondiente a tu proyecto (https://console.cloud.google.com/)

Seleccionas tu proyecto

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/059a71d7cc4135e4edb5e3338fc9c020.png)

Y te diriges a la barra de búsqueda en el borde superior. Allí buscas "Explorador de registros"

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/7d24db7349ace0e226ed5150f895434e.png)

Para ver como fijar este producto en tu menu del proyecto, dirigirse a [Fijar el producto](#Fijar-el-producto)


### Fijar el producto

Desplegando el listado de productos de google, clickeando el icono de hamburguesa de la esquina superior derecha de la pagina, te diriges al botón del final que indica "Ver todos los productos"

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/71b41c7e147b73efb052fb2d6819757d.png)

En esta nueva pagina, en el listado de la izquierda, te diriges a observabilidad y clickeas el pin que se encuentra a la izquierda de logging

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/44ad3fec20a7ded75b332566e60ec18b.png)

Y listo, de esta forma tendras a mano el acceso al explorador de registros de tu producto

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/9803d45646ee454016037a9745f9f464.png)

## Vista general

Este es el explorador que vas a encontrar antes de ejecutar cualquier consulta, 

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/57baf24d81a39321d00e9f174672a403.png)

Y así se vera cuando tengas tu logger funcionando

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/4b08e4692810b1ea751aded1050fe666.png)


>[!important]
>Favor consultar la siguiente documentación para un recorrido en detalle y mejor explicado de la interfaz del explorador: https://cloud.google.com/logging/docs/view/logs-explorer-interface?hl=es-419#logs-viewer-interface

## "Etiquetas" en registros

Si quieres que tus consultas tengan una etiqueta extra, por ejemplo, que cierto campo de la consulta aparezca (En el caso de compensador, nos puede interesar mostrar al lado de la consulta el orgpath asociado a la ejecucion)

Para esto, nos dirijimos a `Preferencias` y a `Administrar campos de resumen`

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/a7311063327a58044b4cb71ff9836c9d.png)

Ya aquí puedes ingresar el campo del registro que prefieras, y truncar este para una mejor visualizacion

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/51775ca2621f6029fae235e8b84733b6.png)

Siguiendo el caso de Compensador, este es el campo de interes, asi que lo agregamos ![](https://github.com/connie-sykes/Analisis/blob/main/attachment/abc2df1599e1053b6606378ce1a83c31.png)

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/b31c481aff66795d9fec7227b65cf8fe.png)

Resultando asi en nuestro explorador:

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/d0ed8218aa498afce4eb2f6a356d4310.png)

## Filtrado de registros

En el [panel de consulta][https://cloud.google.com/logging/docs/view/logs-explorer-interface?hl=es-419#query-builder], puedes filtrar los registros según el campo que necesites, gravedad, nombre, algún campo dentro del JSONPayload de algún log, etc.

Por ejemplo, si agregas la consulta `severity>=ERROR`, se mostrará una lista con solo las entradas de registro que tengan un nivel de gravedad de al menos `ERROR`.


> Idealmente, cuando el logger este lleno de registros, se realizan las consultas especificando el campo a filtrar, ya que si bien si solo busco una palabra en el panel, me va a traer todo aquel registro que contenga esa palabra, y con miles de registros no es el enfoque más óptimo. 
> Por ejemplo, si quieres buscar algún mensaje en especifico, en la consulta escribes `jsonPayload.message = [consulta]`, o si buscas algún tiempo en especifico, especificas `receiveTimestamp = [consulta]`, tal como se vera más adelante

### Buscando texto en todos los campos

Si busco "Acho" En el buscador, me va a devolver todos los registros que algun campo coincida extactamente con el termino o que contengan Acho en alguna de las cadenas

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/ba33ace4c88f834f50cd343309bb8808.png)

Y si quieres agregar condiciones, puedes acudir a los operadores booleanos.

Si quisiera buscar un registro que contenga Acho y CSV, realizo la consulta `Acho AND csv`

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/fdcdece11f7bed5e1d12b4e922dbc4e7.png)

Pero si necesitamos que solo se muestren los registros que contengan ACHO en el mensaje, o algun campo en particular...

### Consultas avanzadas

Que campos puedes filtrar del registro?

Todos estos, que son los campos que vienen por default en los registros.

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/e1c070ce984e19599f8f57edf01ddab7.png)

Pero por este documento, nos enfocaremos en `jsonPayload`, donde existe un poco más de libertad con la creación de campos arbitrarios y dinámicos, pero también existe la opción de crear `Labels`, las cuales son fijas y limitadas. ([Más información sobre Labels][https://cloud.google.com/logging/docs/logs-based-metrics/labels?hl=es-419])

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/f06fb91e4f947b57aa5461dcc34aa9d9.png)

Entonces, abajo del boton de ejecutar consulta, clickeamos `Mostrar consulta`

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/1f93f849314739ee833f549ac3fc8c34.png)

Y se nos desplegara un panel para ingresar nuestras consultas mediante texto

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/0fc216e077288f988a334d3dec4715bf.png)

Aqui entra en juego lo que mencionamos anteriormente de "Especificar el campo a buscar", pero ojo que aqui no realiza busquedas en subcadenas, sino que busca coincidencias exactas.

>[!important]
>Para búsquedas más generales en campos especificos, o contenidas en subcadenas, se deben utilizar las expresiones regulares, favor consultar la siguiente documentacion para más información: https://github.com/google/re2/wiki/Syntax :
>
>![](https://github.com/connie-sykes/Analisis/blob/main/attachment/a350c691549543f1ffe55f731216592a.png)

#### Filtro por campos

Todos estos menus desplegables son algunos de los filtros que tenemos a nuestra disposicion, que podemos aplicar sin escribir consultas manualmente

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/ece3d63eec745e046682d57697bd9913.png)

 Por ejemplo, para filtrar por nivel de gravedad 

 ![](https://github.com/connie-sykes/Analisis/blob/main/attachment/4d26b585dab71db6e9874035fec2118c.png)

 Al seleccionar cualquiera de las opciones, automaticamente escribe la consulta en texto correspondiente, entonces, para filtrar con una gravedad mayor o igual a `Advertencia`:

 ![](https://github.com/connie-sykes/Analisis/blob/main/attachment/8a347aec31722edd0872eb92d27d14b6.png)

Si queremos buscar registros que su mensaje sea `Obteniendo Forecast` o `Ejecutando days`, utilizamos los operadores booleanos ([Más información sobre la sintaxis de consultas][https://cloud.google.com/logging/docs/view/logging-query-language?hl=es-419#syntax-notation])

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/03188f48d2f26f4ca88bdc836165b235.png)


#### Filtros por intervalo de tiempo

Para filtrar por intervalos de tiempo, como es este caso (desde el 1 de abril a las 12:00 am hasta el 7 de abril a las 12:00 am), nos dirigimos a este boton con el reloj, que al clickear despliega el siguiente menu:

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/b4cc47aacefd48a7a47d5d7eea2619da.png)

Y si solo quieres ir a los registros recientes, puedes clickear el botón a la derecha de `CLT` 

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/37866716b1bd425ba30d9149a9cfdcf7.png)

#### Guardado de consultas

Si notas que hay consultas que se te repiten constantemente, tienes la opción de guardarlas en una biblioteca de consultas.
Mas información en https://cloud.google.com/logging/docs/view/building-queries?hl=es_419#saved-queries








# Implementación 

## Configuración inicial

Google Cloud Logging esta integrado con la librería Logging nativa de Python.

En el archivo principal del proyecto (por lo general main.py) se realizara la configuración del logger.
````
	from fastapi_cloud_logging import FastAPILoggingHandler, RequestLoggingMiddleware
	from google.cloud.logging import Client
	from google.cloud.logging_v2.handlers import setup_logging
	import logging

	logging.basicConfig( level=logging.INFO, format="%(asctime)s - %(levelname)s - %(message)s")
````
Donde en level se ingresa el nivel de logs que quieres mostrar en el explorador de registros, es decir, el nivel más bajo a mostrar. Ingresando INFO, DEBUG no se mostraría por caer bajo el limite.

El formato sera el mostrado en el explorador de registros, se recomienda no cambiarlo ya que cualquier otro campo extra lo más probable es que el explorador de google no lo muestre.

Para dejar el logger funcionando, luego de definir la linea **app = FastAPI()** se inserta:
```
try:
	app.add_middleware(RequestLoggingMiddleware)
	handler = FastAPILoggingHandler(Client())
	setup_logging(handler)
except Exception as e:
logging.exception(e)
```

Que es lo que hace?

Como GC utiliza la librería logging, debemos adjuntar el handler (quien se encarga de gestionar la salida del log) de google al del framework, y este adjuntarlo al de python.

Ya con esto listo, puedes empezar a crear tus logs en tu codigo, ingresando
```
logging.[level]("mensaje")
```
Siendo [level] el nivel del log a enviar, y mensaje aquello que queremos que muestre el log.

Por ejemplo, ejecutar
```logging.info("Creating tables...")```
Se muestra asi en el explorador de registros:
![](https://github.com/connie-sykes/Analisis/blob/main/attachment/8e75e9177cab26a2e68ee0a8bcfdf811.png)

Puedes cambiar el nivel del log aprovechando los métodos de la librería logging:
```logging.getLogger().setLevel(logging.WARNING)```
```logging.getLogger().setLevel(logging.DEBUG)```
```logging.getLogger().setLevel(logging.INFO)```

>[!important] 
>Para más informacion respecto de un uso basico del logger, favor visitar https://cloud.google.com/python/docs/reference/logging/latest/direct-lib-usage

## Logs personalizados

Para logs personalizados, o forzados, dado que GC no muestra en los registros más información aparte del mensaje, se puede enviar un registro estructurado con campos extra para poder filtrar en el explorador de registros.

**La ventaja de esto es, que como solo muestra cosas especificas, es más económico al no crear tantos registros.**
Una forma de hacer resto un poco más sencillo es crear un schema con los campos deseados en el log.

Por ejemplo:
```
class LogStruct(BaseModel):
message: str

orgpath: Optional[str] = 'N/A'
start: Optional[str] = 'N/A'
end: Optional[str] = 'N/A'
debug: bool = 'N/A'
```
Siendo el campo message obligatorio.

Ahora para utilizarlo, en cada funcion que se desee utilizar, se debe instanciar el schema con ciertos campos traidos de la funcion, adjuntar el mensaje y finalmente crear el log, aprovechando de reutilizar el schema con los campos fijos y solo modificando el mensaje.

```
log = LogStruct(message="",orgpath=orgpath["orgpath"], start=start, end=end, debug=debug)

log.message="Ejecutando run"

logging.info(log.json())
```
	Es importante enviar el log con un formato JSON, sino los campos no se van a mostrar.

## Loggear sys.stdout

También es una opción, si no quieres hacer los logs a mano, registrar todo lo que al ejecutar el código se muestra en la terminal como los prints realizados.

[Esto en el caso de compensador, imprime TODO, incluso los prints de iteraciones del modelo MIP. Ojo por el lado de costos a largo plazo]

Luego de configurar el logger, se agrega este bloque de código.
```
# Redirigir print a logger
class PrintLogger:
    def write(self, message):
        if message.strip():
            logging.info(message.strip())

    def flush(self):
        pass

sys.stdout = PrintLogger()
sys.stderr = PrintLogger() 
```

![image](https://github.com/connie-sykes/Analisis/blob/main/attachment/Pasted%20image%2020250410234951.png)


## Middlewares útiles

Los middleware te permitirán automatizar el registro de ciertas ejecuciones, facilitando la implementacion y mantencion.

### Interceptacion de peticiones HTTP

En el archivo principal, se define la siguiente función:

```
async def log_request_info(request: Request):
request_body = await request.json()

logging.info(
f"{request.method} request to {request.url}\n"
f"\tHeaders: {request.headers}\n"
f"\tBody: {request_body}\n"
f"\tPath Params: {request.path_params}\n"
f"\tQuery Params: {request.query_params}\n"
f"\tCookies: {request.cookies}\n"
)
```
y luego de crear la variable app=FastAPI() añadimos el middleware como una dependencia en cada endpoint.

Si los endpoints estan en @app, se debe agregar individualmente a cada uno de esta forma
``` @app.post('/days', dependencies=[Depends(log_request_info)]) ```

Pero si se incluyen otros router, se puede agregar ahí mismo la dependencia en la ruta.
```
app.include_router(workflows_router, prefix='/workflows', tags=['Workflows'], dependencies=[Depends(log_request_info)])

app.include_router(reports_router, prefix='/reports', tags=['Reports'], dependencies=[Depends(log_request_info)])
```

También es necesario, dado errores con el envío del Body, añadir el siguiente middleware, para asegurarnos de que se envíe la petición completa:
```
class LoggingMiddleware:
    def __init__(self, app: FastAPI):
        self.app = app

    async def __call__(self, request: Request, receive, send):
        # Llamamos al siguiente middleware o ruta
        response = await self.app(request, receive, send)
        return response
```
Este middleware se agrega con el metodo add_middleware()
``` app.add_middleware(LoggingMiddleware) ```

### Interceptacion de querys a la base de datos

En el archivo principal, definimos:
```
# Enlazar el evento para registrar consultas SQL
@event.listens_for(engine, "before_cursor_execute")
def before_cursor_execute(conn, cursor, statement, parameters, context, executemany):
	logging.info(LogStruct(message=f"Executing SQL: {statement} with parameters: {parameters}").json())
```
Siendo el mensaje a enviar en el log totalmente a criterio del desarrollador.

Una vez implementado, estas consultas se verían así en el explorador de registros:

![](https://github.com/connie-sykes/Analisis/blob/main/attachment/ff11c0d51aafef3b6612286fa4150081.png)
![](https://github.com/connie-sykes/Analisis/blob/main/attachment/c1ce4f93578a43574b6a8c470a9863c9.png)

#### Multiples bases de datos

Cabe mencionar que, en el caso de que se utilice mas de una base de datos en el producto, es importante crear uno de estos eventos para cada una de ellas, ya que como se puede apreciar, el decorador se enlaza al `engine`, el cual es definido con la url especifica de una base de datos.

En resumen, la solución a esta situación seria crear multiples eventos para los multiples `engines` que van a existir, dado las multiples bases de datos manejadas. 

```
@event.listens_for(engine1, "before_cursor_execute")
def before_cursor_execute(conn, cursor, statement, parameters, context, executemany):
	logging.info(LogStruct(message=f"Executing SQL: {statement} with parameters: {parameters}").json())
```

```	
@event.listens_for(engine2, "before_cursor_execute")
def before_cursor_execute(conn, cursor, statement, parameters, context, executemany):
	logging.info(LogStruct(message=f"Executing SQL: {statement} with parameters: {parameters}").json())
```
etc.

>[!tip]
>Crear un nuevo schema para los registros de las consultas SQL, para así poder filtrar según la base de datos que recibió la consulta
### Exception Handlers 

>	Créditos a Sergio Mora

Estos se encargarían de capturar cualquier excepción en el código y devolverla en el cliente que realizo la peticion.

Se creara un archivo llamado error_handler.py en una carpeta llamada "middleware" 
```
import traceback
from typing import Dict, List, Any
from fastapi import Request
from fastapi.responses import JSONResponse
from src.config import config

async def handle_http_exception(request: Request, exc: Exception, status_code: int = 500, detail: str = None, error: str = None):
    error_traceback = traceback.format_exc().splitlines()
    context = await get_context(request)
    if not detail:
        detail = str(exc)
    if not error:
        error = repr(exc)
    content = create_error_content(error_traceback, context, detail, error)
    return JSONResponse(
            status_code=status_code,
            content=content,
        )

async def get_context(request: Request):
    """Obtiene contexto de la solicitud"""
    method = request.method
    url = str(request.url)
    query_params = dict(request.query_params)
    body: bytes = request.state.body
    # form = request.state.form
    headers = dict(request.headers)
    client = str(request.client)
    user = request.user.__dict__
    auth = request.auth.__dict__

    context = {
            "method": method,
            "url": url,
            "query_params": query_params,
            "body": body.decode().splitlines(True),
            # "form": dict(form),
            "headers": headers,
            "client": client,
            "user": user,
            "auth": auth,
        }
    return context

def create_error_content(error_traceback: List[str], context: Dict[str, Any], detail: str, error:str):
    content = {
            "detail": detail,
            "error": error,
            "request": context,
            "traceback": error_traceback,
        }
    # if not config.debug:
    #     context.pop("request")
    #     content.pop("traceback")
    return content
 ```

Luego, en el archivo principal,

Importando 
``` from src.middleware.error_handler import handle_http_exception```

```
@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
try:
	return await handle_http_exception(request, exc)
except Exception as e:
	logging.exception(e)
	raise e
```

```
@app.exception_handler(HTTPException)
async def httpexception_handler(request: Request, exc: HTTPException):
try:
	return await handle_http_exception(
	request,
	exc,
	status_code=exc.status_code,
	detail=str(exc.detail),
	error=str(exc)
)
except Exception as e:
	logging.exception(e)
	raise e
```

Global exception handler se encarga de manejar todos los tipos de excepciones que heredan de la clase [`Exception`][https://docs.python.org/3/library/exceptions.html#BaseException] de Python, asi que mientras esta sea levantada, como por ejemplo

```raise ValueError("This is a value error")```

o en un bloque try-except, ambos decoradores ```@app.exception_handler(Exception)``` y ```@app.exception_handler(HTTPException)``` recibirían la excepción, pero según el tipo son los campos que se pueden extraer, por ejemplo, en una excepción HTTP se incluye un ```status_code``` que no viene en el resto.

De igual forma que en el anterior, este handler captura el error y lo devuelve al cliente correspondiente que hizo la peticion.
En caso de que Google Cloud Logging no detecte la peticion fallida, en las funciones dentro del decorador @app.exception_handler, luego del return puedes loggear como excepcion (logging.exception()) el JSON devuelto por el handler.

