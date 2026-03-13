# Modelo de despliegue

|Proyecto|ID|Versión|Vista|Modelo|
|---|---|---|---|---|
|TravelHub|VD-001| 3.0 | Despliegue | Despliegue |

<img alt="image" src="https://github.com/user-attachments/assets/19fc8539-67c6-425b-a986-092f140cbd14" />

Para ver la imagen con mayor detalle puede ir a este [enlace](https://uniandes-my.sharepoint.com/:i:/g/personal/cd_suarez_uniandes_edu_co/IQA-D1PhBDJDS4570Jd2Mm69ARRGmD_CWlCKTyZZ4rcre6w?e=ojfCof).

## Tácticas para favorecer la **escalabilidad**

* Gestión de recursos (aumento de recursos)

## Tácticas para favorecer la **seguridad**
* Detección de ataques (detección de instrusión)
* Detección de ataques (audit)
* Reacción de ataques (revocar accesos)


## Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo
Para satisfacer el atributo de calidad de Escalabilidad (HU022), se implementa la táctica de gestión de recursos mediante una arquitectura basada en microservicios desplegados en clústeres de Kubernetes en dos regiones activas. Esta decisión permite el escalado horizontal automático (HPA), incrementando el número de réplicas de los servicios ante picos de demanda. El uso de un Global Load Balancer distribuye el tráfico entre regiones, mientras que el Ingress Controller gestiona el balanceo interno hacia los pods disponibles, garantizando tiempos de respuesta menores a 800ms y una disponibilidad del 99.95%.

En cuanto al atributo de Seguridad (HU024), la detección de intrusión se implementa en múltiples capas. Un Web Application Firewall (WAF) actúa como primera línea de defensa filtrando tráfico malicioso antes de ingresar al clúster. Posteriormente, el API Gateway centraliza validaciones y auditoría de solicitudes, asegurando que únicamente peticiones autorizadas alcancen los microservicios internos.

La táctica de audit se materializa mediante el registro de eventos en el Identity Service y la replicación de datos entre regiones, garantizando trazabilidad completa de accesos y operaciones sensibles.

Finalmente, la reacción ante ataques se implementa a través del Identity Service, el cual aplica el patrón RBAC (Role Based Access Control) para gestionar roles diferenciados (huéspedes y hoteleros) y permitir la revocación centralizada de accesos mediante invalidación de tokens y bloqueo de cuentas comprometidas. Esta decisión asegura control granular y coherente en toda la arquitectura distribuida.

La segregación física de bases de datos por servicio refuerza tanto la escalabilidad como la seguridad, evitando contención entre dominios y reduciendo el impacto ante posibles incidentes.

