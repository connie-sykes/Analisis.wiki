**Entrega una solucion generica a un problema recurrente**

Tambien se entiende como una idea que ha sido util en la practica y probablemente es util en otros

Algunos patrones se pueden implementar en codigo, pero no siempre

Los mejores sistemas de software se construyen a traves de patrones

**Estructura**
* Contexto 
* Problema
* Fuerzas
* Solucion

## Fuerzas

Describe los problemas a abordar

Pueden entrar en conflicto, asi que no siempre se pueden resolver todos

Se deben **priorizar**

## Consecuencias
* Beneficios: ventajas del patron, incluidas, ademas las fuerzas resueltas
* Inconvenientes: desventajas del patron, ademas de fuerzas no resueltas
* Problemas: Problemas que surgieron

Proporciona una vision mas completa y menos sesgada &rarr; mejores desiciones de diseno

## Definiciones previas

El problema de los microservicios es que a veces se necesitan integrar los datos en mas de un microservicio &rarr: base de datos compartida &rarr; arruina el debilmente acoplado

Puede que necesitemos comunicacion sincronica o asincronica.

Algunos procesos de negocio requieren de mas de un microservicio (enrolar un cliente por ejemplo)
&rdsh; Se puede orquestar o coreografiar para solucionarlo

**Casos de uso para patrones** \
* Consultas que requieran multiples contextos\
* Mantener consistencia en multiples contextos

# Query Patrones
Realizar las consultas es simple generalmente

En separacion de contextos se necesita recurrir a multiples DB para responder a la consulta

| API Composition &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;| CQRS &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; |
|-------------------------|---------------------------------|
| Sincrona | Asincrona |
| Acceso es mas lento | Acceso rapido, no espero a nadie |
| Para pocos servicios | Para muchos servicios |
| Consultas simples | Consultas complejas |
| Genera overhead | Mas eficiente |
| Mas facil de implementar | Mas complejo de implementar | 
| Todo "junto" | Separacion de responsabilidades | 
## API Composition
Como se requiere consultar a varios servicios, se consultan a cada uno y luego se combinan los resultados

1. Revisar cada uno de los servicios a consultar 
2. Requiere realizar consultas por servicios y componer las respuestas

El patron no dice que elemento sera encargado de gestionar la composicion, pero hay opciones:
* App frontend para la consulta \
&rdsh; Mas lento el acceso a servicios, no es practica para clientes fuera del firewall

* Parte del API Gateway \
&rdsh; permite que el cliente recupere datos de multiples servicios con una sola llamada

* Servicio independiente \
&rdsh; Para operaciones cuya logica de agregacion es demasiado compleja para pertenecer a una API

Una api composer debe llamar a los servicios del proveedor en paralelo para minimizar tiempo de respuesta, pero a veces se necesita sincronia &rarr; genera latencia

| Ventajas | Desventajas |
| ---------|-------------|
| Simple e intuitivo| Consistencia |
| | Overhead por multiples llamadas |
| | Riesgo disponibilidad, la cual disminuye con cantidad de servicios llamdos |

## CQRS
**Command Query Responsability Segregation**
Utiliza eventos para mantener un pov de solo lectura, replicando los datos desde cada servicio

* Existen una o mas vistas
* Eventos que replican datos y actualizan vistas

> Se puede implementar dentro de un mismo servicio

Se crean servicios que solo consulten a la vista encargada

No indica como se disenan las vistas, pero da una idea

* Modulo de acceso a datos, los controladores consultan a este modulo para acceder a la base de datos

El tipo de base de datos y su diseno debe:

* Implementer eficientemente las operaciones de consulta
* Implementar eficientemente las operaciones de actualizacion 
* Depende de los datos que almacenamos
* Depente de la forma en que se consultan los datos

Se debe tener especial atencion con:
* Concurrencia
* Manejo de eventos e idempotencia
* Consistencia eventual

| Ventajas | Desventajas|
|----------|------------|
| Consultas complejas eficientes | Complejo de implementar |
| Permite vistas especializadas | |
| Refuerza separacion responsabilidades | Demoras de actualizacion |

# Patrones Consistencia
Como con los servicios los datos se encuentran repartidos, mantener la consistencia es dificil.

> Se va a trabajar desde los microservicios, pero no es exclusivo a esto

Desde el concepto ACID, una vez terminada la transaccion la base de datos debe quedar en estado consistente, pero nuestro contexto es distribuido, no una sola base de datos.

> Atomicidad, Consistencia, Aislamiento, Durabilidad

Hace referencia a tener el mismo valor %rarr; coherencia respecto al negocio

**Consistencia eventual** &rarr; Incoherencia actual **no implica** coherencia futura 

Muchas veces se prioriza disponibilidad ante consistencia

En este contexto distribuido se considera el **teorema CAP**
> Consistencia, Availability, Partition tolerance

**Consistencia:** Capacidad de dar la misma respuesta independiente de donde se consulte
**Availability:** Capacidad de entregar una respuesta ante una consulta
**Partition tolerance:** Ausencia de un nodo no afecta al sistema

Pero solo se pueden asegurar dos de los tres elementos.

* **CP:** Para cuidar consistencia, se mata un nodo hasta que se normalice \
Genera demora en respuestas 

* **AP:** Todos los nodos estan disponibles en particiones, pero hay problemas de sincronizacion \
Puede entregar respuestas incoherentes previo a resolver la particion

* **CA:** No puede garantizar disponibilidad si hay una particion \
No hay tolerancia a fallos

**OPCIONES PARA CONSISTENCIA** 

* Transacciones distribuidas (transaccion usando distintos recursos) \
Se liga a productos existentes, como el commit de dos fases 

| Commit de dos fases &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;       | Saga &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
|----------------------------------------------------------------------|-------------------------------------------------|
| Sistema compacto, recursos tienen su propia DB                       | Sistema distribuido, ta todo repartido           |
| Depende de disponibilidad de admin y participantes                   | Tiene herramientas para estas situaciones        |
| Rollback local                                                       | Compensaciones                                   |
| Sincrona                                                             | Mensajeria Asincrona                             |
|                                                                      | Necesita sincronizar respuestas al final         |
| Transaccion atomica                                                  | Transaccion compensable, pivote y recuperable    |
| Aisladas                                                             | NO aisladas, hay mezcla de datos                 | 
|

### Commit de dos fases
1. Participantes votan para informar al administrador si su transaccion fue exitosa
2. Si todos votan que si, el administrador ordena un commit, sino un rollback

Si se cae el administrador, si se cae un participante, si falla la transaccion aun con el voto si, o si los recursos no estan disponibles

### SAGA
Se utiliza en el caso de bases de datos distribuidas

Una solucion es utilizar modelos orientados al objetivo (DDD)

Se debe usar una secuencia coordinada mediante mensajeria asincrona para cada comando de actualizacion

Forma de administrar la consistencia de datos entre microservicios para **transacciones distribuidas**

Es una secuencia de transacciones que actualiza cda servicio y desencadena el siguiente paso de la transaccion. En caso de error, se **compensan las acciones** &ne; rollback !!

Cada trasaccion local se ejecuta INDEPENDIENTEMENTE 

* Mensajeria asincrona: permite que la ejecucion de los diferentes pasos a pesar de si se cae un participante

* No son aisladas entre si (transacciones ACID si)

* Deben ser revertidas con compensaciones

|          | One-to-One                                               | One-to-Many |
| ---------|----------------------------------------------------------|-------------|
| Sincrona | Request/responde                                         |       |
| Asincrona| Request/response asincrono, notificaciones de un sentido | Publicar/suscribir, Publicar/respuesta asincrona |

* Dado que una saga se compone de n pasos, no se puede hacer un rollback de todo
&rdsh; transacciones compensatorias (inversas)

**Pasos:**
1. Comando trigger de saga
2. Cada paso ejecuta transacciones locales en distintos servicios
3. Los participantes ejecutan transacciones en cierto orden
4. Si uno falla, trigger compensaciones

**Como coordinar una saga?**

| Coreografia &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Orquestar &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; |
|----------------------------------------|-------------------------------------------------|
| Garantiza orden especifico             | Segun las respuestas se elige el siguiente paso |
| Simplicidad, suscripciones al anterior | Separacion de responsabilidades hasta cierto punto|
| Cierto acoplamiento                    | Bajo acoplamiento                               |
| Desarrollo complejo de entender        | Concentra logica en orquestador                 |


> ##### Coreografiar
> Participante se comunican mediante eventos
> Cada uno se suscribe al evento de otro (espera el aviso de OK, ahora dale)

> | Ventajas                                                  | Desventajas                       |
> | --------------------------------------------------------- | ----------------------------------|
> | Simplicidad, evento al crear actualizar o eliminar        | Dificil de entender el desarrollo |
> | Acoplamiento flexible, se suscribe pero no saben de ellos | Puede crear cierto acoplamiento   |
> |                                                           | Puede generar dependencia ciclica (no necesariamente malo) |

> ##### Orquestar
> Hay un encargado de dar los avisos a los participantes

> Existen mensajes comandos

> Respuestas son procesadas y decide pasos a seguir

> | Ventajas | Desventajas |
> | -------- | ------------|
> | Dependencias simples | Concentra logica en orquestador |
> | Bajo acoplamiento |  |
> | Separacion responsabilidades y logica negocio simple|  |

**Transacciones**
Pueden ser:

* Compensables: Pueden anularse con compensacion \
> Crear orden, Verificar detalle del consumidor, Crear ticket
* Pivote: Si esta se confirma, saga continua ejecucion, es un **punto de control** . Puede no ser compensable ni recuperable
> Checkear tarjeta de credito
* Recuperables: Garantia de exito, siguen luego del pivote
> Aprobar orden restaurant, Aprobar orden

**Caracteristicas de SAGA** 
* Atomicidad: O se ejecutan o no
* Consistencia eventual: se asegura entre servicios y por cada una internamente
* Durabilidad: Efectos son duraderos en cada servicio
* **NO ASEGURA AISLAMIENTO**

Esto puede generar:
* Lost updates: actualizar datos sin leer los cambios en cola (se pierden cambios)
* Dirty reads: lee datos en medio de una modificacion de otra saga
* Fuzzy/nonrepeatable reads: lee datos en distintos momentos obteniendo distintos datos (se modifico entre medio por otra saga)

**Enfrentamiento de problemas**
* Se implementan flags para los datos que puedan cambiar (lock)
* Disenar actualizaciones para que se realicen en cualquier orden (orden update no afecta)
* Disenar pasos de la saga para disminuir riesgos
* Releer datos antes de actualizar (evitar dirty reads)
* Guardar registros de operaciones requeridas

![](https://github.com/connie-sykes/Analisis/blob/5f109d49cd724bc376a55e472725d0e4b26a84a7/Screenshot%20from%202024-11-19%2002-15-18.png)





 


