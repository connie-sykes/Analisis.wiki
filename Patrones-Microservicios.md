![](https://github.com/connie-sykes/Analisis/blob/5f109d49cd724bc376a55e472725d0e4b26a84a7/Screenshot%20from%202024-11-19%2002-15-18.png)

Entrega una solucion generica a un problema recurrente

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

## API Composition
Como se requiere consultar a varios servicios, se consultan a cada uno y luego se combinan los resultados

1. Revisar cada uno de los servicios a consultar 
2. Requiere realizar consultas por servicios y componer las respuestas



