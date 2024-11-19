La necesidad de mover nuestro software a distintos ambientes nos lleva a evaluar las siguientes alternativas:

#### Maquinas virtuales
* La virtualizacion permite enfrentar el problema, y las MV son las mas populares.
* Cada MV es un SO independiente con recursos virtuales, pero **es costoso**
* Logran el aislamiento de la maquina host.
* Mayor tamaño, generalmente para apps monolíticas. **apps pequeñas deben ser más ligeras**

#### Contenedores
* Comparten kernel con maquina host
* Los procesos del docker "se ejecutan en el host"
* No necesita cargar todas las dependencias del SO (mas ligero)
* No hay overhead por acceder al hardware
* Pueden compartir liberias
La desventaja uso de kernel compartido se compensa con el nulo overhead.

| Maquinas virtuales | COntenedores |
|--------------------|---------|
| Cada MV es un SO independiente con recursos virtuales| Los procesos del docker "se ejecutan en el host"|
| Logran el aislamiento de la maquina host.| Comparten kernel con maquina host |
|Mayor tamaño, generalmente para apps monolíticas. **apps pequeñas deben ser más ligeras** | No necesita cargar todas las dependencias del SO (mas ligero)|
| |No hay overhead por acceder al hardware |
| | Pueden compartir liberias |


# Contenedores
> Les digo docker pq es mas rapido, pero docker es la herramienta y por deformacion se le dice asi a volver algo a un contenedor :P 

Unidad de software que empaqueda una pp con todas sus dependencias (librerias, configuraciones, datos, etc)
Permite consistencia y predictibilidad en distintos entornos
Aislamiento, portabilidad y eficiencia en el uso de recursos
Separacion de responsabilidades entre desarrolladores
Escalado rapido y flexible de apps
Permite hacer pruebas de conceptos o prototipos mas rapidamente, ya que no se afecta la maquina del testeo (?

## Partes de un contenedor
** Imagen**
Paquete inmutable que contiene la app y todo lo necesario para ejecutarla.
Sirven como plantillas para crear instancias de dockers en ejecucion
Se pueden almacenar y compartir a traves de registros de dockers (pagina web)

** Capas**
Las imagenes se construyen en capas &rarr; versiones incrementales de la imagen
Cada capa es una serie de cambios (commits)
Permiten uso eficiente de recursos ya que se puede compartir entre varias imagenes, reduciendo el espacio utilizado y tiempo de transferencia de datos

**Docker en ejecucion**
Es una instancia de una imagen ejecutada en un host
Proporcionan un entorno de ejecucion aislado para apps, usando namespaces y cgroups para aislar procesos y recursos

**Volumen**
Mecanismos de almacenamiento persistente que se puede utilizar para lamacenar y compartir datos entre contenedores y el host
Permiten que mantengan su estado y datos a traves de reinicios y actualizaciones, util para apps que requieren almacenamiento duradero (?

**Redes**
Las configuraciones de red permiten comunicacion de docker y host o red externa
Puede incluir direcciones IP, puertos, reglas firewall y enlaces entre dockers

**Orquestador**
Herramienta que gestiona el despliegue, escalabilidad y disponibilidad de contenedores en un cluster de servidores (?

> ## Tecnologias
> **Contenedores**
> Docker, OpenVZ, LXC linux containers
> **Orquestador**
> Kubernetes
> Docker Swarm
> VMware Tanzu

## Casos de uso

**Microservicios**
Como los docker son pequenos y ligeros son ideales para las arquitecturas de microservicios, son desplegables de forma independiente, pequenos y debilmente acoplados

**Integracion y entrega continua (CI/CD)**
Facilitan implementacion de pipelines CI/CD permitiendo asi la construccion, prueba y despliegue automatizado de apps en distintos entornos

**Modernizacion y migracion**
Dockerizar las apps para preparar la migracion a la nube es lo mas comun para este proposito.



