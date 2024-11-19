> ## Domain-drive-design (DDD)
> * Focus en corazon del dominio
> * Colaboracion
> * Entender aplicabilidad (contexto)
> * Modelamiento cientifico (exploracion y experimentacion)
> * Evolucion constante
> * Comunicacion!! Lenguaje obicuo

> Se separan los modelos tal de que crezcan de forma independiente, sin hiper focus en cada uno sino en el general tambien. &rarr; **bounded context**

# Microservicios

Busca atacar el problema de un ambiente mas dinamico, crecimiento del negocio, cambios en este o variaciones en su flujo de usuarios en ciertos periodos

**_¡¡¡Microservicios &ne; Servicio &ne; Base de datos!!!_**

Los microservicios son
* Pequeños y autonomos
* Independientes que responden a un objetivo común
* Una app se puede desarrollar con un conjunto de pequeños servicios
* Encapsulan unidades de negocio

_Estilo de arquitectura compuesto de microservicios debilmente acoplados con alcance bien definido y comunicacion liviana como HTTP_
> La comunicacion ligera mejora la mantenibilidad pero genera latencia

Un servicio actua como una la unidad del sistema, como las celulas; _~Componentes en arq monolitica_ &rarr; flexibilidad en organización

| Ventajas  | Desventajas |
| ------------- | ------------- |
| Usan poco codigo  | Arq. distribuidas usan otras consideraciones?  |
| Simples, un puro objetivo  | Info esta distribuida en distintos contextos (Revisar consistencia enevutal, comunicacion entre servicios) |
| Escalables - independientes| Dificiles de administrar (solvable) |
| Independientes de tecnología | |
| Aislamiento ante fallas | Operaciones mas complejas (Observabilidad y solucion de problemas)|
| Pipeline despliegue mas rapido | | 

> Gateway: Expone conjunto microservicios **internos** a aplicaciones **externas**

**¡ Puede generar replicación !**
> ## Microservicios + DDD

> ¿Como migrar de sistema monolítico a microservicios?
> 1. Identificamos dominios de negocio independizables
> 2. Separamos las bases de datos, **Cada MS es dueño de sus datos**
> 3. Permitimos que el **sistema** simplemente **llame a los microservicios** (Tal como hacemos con las librerias)
> **Recordar INDEPENDENCIA entre MS**

No son balas de plata, no siempre es adecuado

Evaluarlo mediante el uso de patrones es lo mejor

## Arquitectura tipica
* Adaptador entrante (maneja solicitudes e invoca logica)
* Adaptador saliente (invocado por logica, invoca servicios y apps)

** Adaptador API REST: \
Entrante, implementa API REST que invoca logica

** OrderCommandHandlers: \
Entrante, consume mensajes de comando e invoca logica

** Adaptador DataBase: \
Salida, invocada por logica para acceder a la DB

** Adaptador de publicacion de eventos de dominio: \
Saliente, publica eventos en intermediario de mensajes.




