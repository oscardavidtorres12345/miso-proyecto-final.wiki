# Modelo de componentes

|Proyecto|ID|Versión|Vista|Modelo|
|---|---|---|---|---|
|TravelHub|VF-001| 2.0 | Funcional | Componentes |

-------
![Modelo de componentes](https://github.com/user-attachments/assets/3c3b3212-eca3-4a15-a3a3-93e4bb3f2ca7)

Para ver la imagen con mayor detalle puede ir a este [enlace](https://uniandes-my.sharepoint.com/:i:/g/personal/cd_suarez_uniandes_edu_co/IQAZpx5btOc4Q7X5ij5pGN5xAdr7PiMxDRisv0g6LE83hdY?e=ZGsHIa).

------

## Tácticas para favorecer la **escalabilidad**

* Gestión de recursos (aumento de recursos)

## Tácticas para favorecer la **seguridad**
* Detección de ataques (detección de instrusión)
* Detección de ataques (audit)
* Reacción de ataques (revocar accesos)

## Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo
* Descomposición en microservicios como patrón de diseño principal que resuelve directamente el problema de negocio planteado: el sistema monolítico obsoleto que no podía manejar altos volúmenes transaccionales. Al descomponer por dominio de negocio, cada servicio puede evolucionar, desplegarse y escalar de forma independiente. La táctica de aumento de recursos complementa esta decisión, ya que la arquitectura de microservicios facilita el escalamiento selectivo. Esto se evidencia en la HU022, que exige escalar de 150 a 800 TPM en menos de 3 minutos: el orquestador de contenedores puede agregar instancias solo de los servicios de búsqueda, reserva y pagos sin replicar toda la aplicación, algo inviable en una arquitectura monolítica tanto por costo como por tiempo.
* El API Gateway como punto único de entrada actúa como orquestador y mediador, desacoplando los clientes de la topología interna de microservicios. Esta decisión habilita las tácticas de seguridad de forma centralizada: es el punto natural para aplicar detección de intrusión, auditoría de operaciones y revocación de accesos antes de que las peticiones lleguen al Core System. En la HU022, el Gateway distribuye el tráfico incremental hacia las nuevas instancias escaladas, actuando como balanceador de carga; sin él, los canales tendrían que conocer las direcciones de cada instancia nueva, haciendo inviable el escalamiento transparente. En la HU024, es el punto donde se detecta que una misma IP realiza 15 pagos en 2 minutos con diferentes tarjetas antes de que esas peticiones lleguen al Payment Service, permitiendo el bloqueo temporal de IP en menos de 2 segundos al no requerir consultar cada microservicio individualmente.
* Segregación de datos por servicio: cada microservicio tiene su propia base de datos especializada, lo cual favorece tanto la escalabilidad como la autonomía. En la HU022, cuando se escalan instancias del Search & Ranking Service, estas acceden a un Search Index/Read Store optimizado para lecturas concurrentes masivas que no compite por recursos con la Ledger DB del Payment Service, evitando cuellos de botella cruzados. En la HU024, la Ledger DB registra cada intento de pago de forma independiente, permitiendo consultar el historial reciente de transacciones por IP sin afectar las consultas de búsqueda o inventario simultáneas.
* Identity Service dedicado con RBAC (Role Based Access Control) que responde a la necesidad de controlar accesos diferenciados entre los múltiples canales: los huéspedes (Web App, Mobile App) tienen permisos distintos a los hoteleros (Web Portal). Este servicio es consumido transversalmente a través del API Gateway, habilitando la táctica de revocar accesos de forma centralizada. En la HU024, cuando se detecta el patrón anómalo, el RBAC permite revocar el acceso bloqueando la IP a nivel del Identity Service, y esa restricción se propaga inmediatamente a través del Gateway impidiendo el acceso a cualquier servicio. En la HU022, el RBAC garantiza que las nuevas instancias creadas por el autoescalado apliquen las mismas políticas de acceso, evitando que bajo alta carga se relajen controles de seguridad.

