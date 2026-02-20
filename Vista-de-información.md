## Modelo de Información

|Proyecto|ID|Versión|Vista|Modelo|
|---|---|---|---|---|
|TravelHub|VI-001| 1.0 | Información | Información |

-------

![Information flow2](https://github.com/user-attachments/assets/107eadd1-cf90-468e-83a8-81c884abd955)

Para ver la imagen con mayor detalle puede ir a este [enlace](https://uniandes-my.sharepoint.com/:i:/g/personal/o_torress_uniandes_edu_co/IQCjncTz-1R_Q6T4gc5p9yRcAf3m2pgutqvqlLxTH9Ox9Q0?e=sOJTVL).

------

## Modelo de Dominio

|Proyecto|ID|Versión|Vista|Modelo|
|---|---|---|---|---|
|TravelHub|VI-002| 1.0 | Información | Dominio |

-------

<img width="851" height="734" alt="Modelo de dominio" src="https://github.com/user-attachments/assets/98419ed0-4cb3-4571-9810-e204be86d4f3" />

Para ver la imagen con mayor detalle puede ir a este [enlace]().

------

## Tácticas para favorecer la **escalabilidad**

* Gestión de recursos (aumento de recursos)

## Tácticas para favorecer la **seguridad**
* Detección de ataques (detección de instrusión)
* Detección de ataques (audit)
* Reacción de ataques (revocar accesos)

## Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo
La Vista de Información de TravelHub se centra en cómo circula, se protege y se audita la información sensible a través de la arquitectura, respondiendo principalmente a los requisitos de seguridad. La decisión arquitectónica fundamental es la clasificación de información por niveles de sensibilidad, lo que determina rutas de flujo diferenciadas para datos críticos, personales, transaccionales y públicos. Los datos críticos de pago, por ejemplo, fluyen directamente del frontend al Payment Gateway externo sin pasar por servidores de TravelHub, retornando únicamente un token seguro que circula hacia el Payment Service.

El modelo implementa comunicación asíncrona mediante colas de mensajes (Kafka) como backbone de los flujos de información de seguridad. Cuando ocurre un evento de autenticación o acceso a recursos sensibles, la información fluye sincrónicamente hacia el Identity Service para validación inmediata, pero simultáneamente fluye asincrónicamente a través de la Cola de Eventos de Pagos hacia tres componentes especializados: Intrusion Detection, Audit y Access Revocation. Esta arquitectura de flujo dual garantiza que la detección de intrusión y la auditoría procesen información en tiempo real sin bloquear la respuesta al usuario, cumpliendo con el requisito de latencia adicional menor a 2 segundos. Si el servicio de auditoría está temporalmente caído, los eventos se acumulan en Kafka y se procesan al recuperarse, asegurando que no se pierde trazabilidad completa de cómo circula la información sensible.

El WAF (Web Application Firewall) actúa como primer punto de filtrado del flujo de información entrante, inspeccionando y sanitizando todo el tráfico HTTP antes de que llegue al API Gateway. Esta decisión protege los flujos internos al eliminar tráfico malicioso en el perímetro (< 10ms de latencia adicional), y los logs del WAF sobre tráfico bloqueado fluyen hacia el Security Monitoring y alimentan al Intrusion Detection Service, proporcionando visibilidad completa de amenazas en la capa de entrada. El Identity Service, por su parte, orquesta el flujo de validación de permisos RBAC de forma transversal: antes de que cualquier información sensible fluya desde un servicio (Booking, Hotel Portal) hacia el cliente, se realiza una consulta sincrónica al Identity Service. Esta centralización permite que cuando Access Revocation actualiza el estado de una cuenta a "bloqueada", se corte inmediatamente el flujo de información hacia ese usuario en todos los servicios sin necesidad de coordinar múltiples componentes, respondiendo a la táctica de reacción ante ataques.

Finalmente, la sincronización bidireccional de información de inventario optimiza tanto velocidad como consistencia. El flujo de disponibilidad sigue dos rutas complementarias: Inventory Service sincroniza datos con Elasticsearch Index para que Search & Ranking Service consulte disponibilidad con latencia menor a 100ms (flujo de lectura optimizado), y cuando el usuario confirma reserva, Booking Service consulta en tiempo real a Inventory Service para validar disponibilidad exacta antes de procesar pago (flujo de escritura transaccional). Esta arquitectura de flujo dual evita el problema de overbooking mientras mantiene velocidad de búsqueda competitiva. Cabe destacar que la táctica de escalabilidad (gestión de recursos mediante aumento de réplicas de servicios) no se refleja en este modelo, ya que la Vista de Información se enfoca exclusivamente en cómo circula y se protege la información entre componentes, no en decisiones de infraestructura física que se visualizan en la Vista de Despliegue.