## ⚡ Escenarios de Calidad

### Performance (Desempeño)

#### Escenario 1: Búsqueda Rápida de Hospedaje

| ID: | EC001 | Versión | 1 |
|-----|-------|---------|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Viajero que busca hospedaje en la plataforma web | Búsqueda de hoteles por ciudad, fechas y capacidad | Sistema de búsqueda | Operación normal con carga promedio (150 TPM) |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema consulta el catálogo de propiedades, filtra según criterios, aplica ranking y retorna resultados paginados | La búsqueda debe completarse en menos de 800 milisegundos (percentil 95) |

#### Escenario 2: Procesamiento de Pago en Temporada Alta

| ID: | EC002 | Versión | 1 |
|-----|-------|---------|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Viajero confirmando una reserva durante Semana Santa | Solicitud de procesamiento de pago con tarjeta de crédito | Servicio de pagos | Pico de demanda estacional (800 TPM) |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema valida la tarjeta, procesa el pago mediante el proveedor (Stripe/MercadoPago), registra la transacción y confirma la reserva | El procesamiento completo debe ejecutarse en menos de 3 segundos (percentil 95) |

---

### Escalabilidad

#### Escenario 3: Crecimiento de Tráfico en Promoción Especial

| ID: | EC003 | Versión | 1 |
|-----|-------|---------|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Campaña de marketing que genera incremento súbito de usuarios | Aumento de 150 TPM a 800 TPM en 15 minutos | Infraestructura de aplicación | Operación con pico de demanda no planificado |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema detecta el incremento de carga y automáticamente escala horizontalmente agregando instancias de servicios de búsqueda, reserva y pagos | El autoescalado debe completarse en menos de 3 minutos sin rechazar peticiones ni degradar tiempos de respuesta |

#### Escenario 4: Crecimiento Anual del Catálogo de Propiedades

| ID: | EC004 | Versión | 1 |
|-----|-------|---------|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Expansión del negocio que incorpora nuevos hoteles | Crecimiento de 1,200 a 2,500 propiedades (10,000 a 30,000 SKUs) en 3 años | Base de datos y sistema de búsqueda | Operación normal con crecimiento gradual |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema particiona datos geográficamente (sharding), optimiza índices y distribuye consultas entre réplicas de lectura | Los tiempos de búsqueda deben mantenerse en menos de 800ms (percentil 95) independientemente del tamaño del catálogo |

---

### Disponibilidad

#### Escenario 5: Falla de Región Cloud Completa

| ID: | EC005 | Versión | 1 |
|-----|-------|---------|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Falla completa del datacenter en región AWS us-east-1 | Pérdida total de disponibilidad en región primaria | Infraestructura completa (aplicación, base de datos, caché) | Operación normal que sufre desastre total |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema detecta la falla mediante health checks, el DNS redirige tráfico a región secundaria (us-west-2), las réplicas de base de datos se promueven a primarias | El RTO (Recovery Time Objective) debe ser menor a 15 minutos y el RPO (Recovery Point Objective) menor a 5 minutos de datos perdidos |

#### Escenario 6: Despliegue de Nueva Versión del Sistema

| ID: | EC006 | Versión | 1 |
|-----|-------|---------|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Equipo de desarrollo desplegando actualización con nuevas funcionalidades | Despliegue de nueva versión del servicio de reservas | Servicio de reservas en producción | Operación normal en horario de alta demanda |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema ejecuta despliegue blue-green o canary, manteniendo versión anterior activa mientras valida la nueva versión con porcentaje pequeño de tráfico (5-10%) | El despliegue debe completarse sin ningún downtime y con rollback automático en menos de 5 minutos si se detectan errores |

---

### Seguridad

#### Escenario 7: Intento de Fraude con Tarjeta Clonada

| ID: | EC007 | Versión | 1 |
|-----|-------|---------|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Atacante intentando realizar múltiples reservas con tarjetas de crédito robadas | 15 intentos de pago en 2 minutos desde misma IP con diferentes tarjetas | Sistema de detección de fraude | Operación normal |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema detecta el patrón anómalo (velocidad sospechosa), bloquea temporalmente la IP, requiere validación 3D Secure, registra el evento en logs de auditoría y genera alerta al equipo de seguridad | La detección y bloqueo deben ejecutarse en menos de 2 segundos desde el segundo intento sospechoso |

#### Escenario 8: Acceso No Autorizado a Datos de Clientes

| ID: | EC008 | Versión | 1 |
|-----|-------|---------|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Empleado de Colombia intentando acceder a datos personales de clientes de Argentina | Consulta a base de datos de información de clientes fuera de su región autorizada | Sistema de control de acceso (RBAC) | Operación normal |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema valida permisos basados en roles, rechaza la consulta, registra el intento en logs de auditoría con timestamp, usuario, IP y tipo de información solicitada | El rechazo debe ser inmediato (< 100ms) y debe generar alerta al equipo de seguridad si hay intentos repetidos (3+ en 1 hora) |

---

## 📖 Historias de Arquitectura

**HA001:** **Como** viajero que busca hospedaje en la plataforma web, **cuando** realizo una búsqueda de hoteles por ciudad, fechas y capacidad, **dado que** el sistema opera en condiciones normales con carga promedio (150 TPM), **quiero que** el sistema consulte el catálogo de propiedades, filtre según criterios, aplique ranking y retorne resultados paginados, **para** obtener respuestas rápidas que no me hagan abandonar la búsqueda, **esto debe suceder** en menos de 800 milisegundos en el 95% de las búsquedas.

**HA002:** **Como** viajero confirmando una reserva durante Semana Santa, **cuando** solicito procesar un pago con tarjeta de crédito, **dado que** el sistema enfrenta un pico de demanda estacional (800 TPM), **quiero que** el sistema valide la tarjeta, procese el pago mediante el proveedor, registre la transacción y confirme la reserva, **para** completar mi reserva sin tiempos de espera frustrantes, **esto debe suceder** en menos de 3 segundos en el 95% de los casos.

**HA003:** **Como** gerente de marketing ejecutando campaña promocional, **cuando** se genera un incremento súbito de usuarios que aumenta el tráfico de 150 TPM a 800 TPM en 15 minutos, **dado que** el sistema opera con pico de demanda no planificado, **quiero que** el sistema detecte el incremento de carga y automáticamente escale horizontalmente agregando instancias de servicios de búsqueda, reserva y pagos, **para** aprovechar la campaña sin perder ventas por rechazo de peticiones, **esto debe suceder** en menos de 3 minutos sin rechazar peticiones ni degradar tiempos de respuesta.

**HA004:** **Como** director de expansión del negocio, **cuando** el catálogo crece de 1,200 a 2,500 propiedades (10,000 a 30,000 SKUs) durante 3 años, **dado que** el sistema opera normalmente con crecimiento gradual, **quiero que** el sistema particione datos geográficamente (sharding), optimice índices y distribuya consultas entre réplicas de lectura, **para** mantener la competitividad sin inversiones masivas en refactorización, **esto debe suceder** manteniendo tiempos de búsqueda menores a 800ms (percentil 95) independientemente del tamaño del catálogo.

**HA005:** **Como** director de tecnología responsable de continuidad del negocio, **cuando** ocurre una falla completa del datacenter en región AWS us-east-1, **dado que** el sistema sufre un desastre total perdiendo disponibilidad en región primaria, **quiero que** el sistema detecte la falla mediante health checks, redirija tráfico a región secundaria (us-west-2) y promueva réplicas de base de datos a primarias, **para** minimizar pérdida de ingresos y mantener confianza de clientes y hoteles, **esto debe suceder** con RTO menor a 15 minutos y RPO menor a 5 minutos de datos perdidos.

**HA006:** **Como** líder del equipo de desarrollo, **cuando** despliego una nueva versión del servicio de reservas, **dado que** el sistema opera en horario de alta demanda, **quiero que** el sistema ejecute despliegue blue-green o canary manteniendo versión anterior activa mientras valida la nueva con 5-10% de tráfico, **para** innovar continuamente sin afectar experiencia de usuarios activos, **esto debe suceder** sin downtime y con rollback automático en menos de 5 minutos si se detectan errores.

**HA007:** **Como** responsable de seguridad y cumplimiento, **cuando** un atacante intenta realizar 15 pagos en 2 minutos desde la misma IP con diferentes tarjetas, **dado que** el sistema de detección de anomalías opera normalmente, **quiero que** el sistema detecte el patrón anómalo, bloquee temporalmente la IP, requiera validación 3D Secure, registre el evento y genere alerta al equipo de seguridad, **para** proteger a la empresa de pérdidas por fraude y mantener cumplimiento PCI-DSS, **esto debe suceder** en menos de 2 segundos desde el segundo intento sospechoso.

**HA008:** **Como** director de cumplimiento regulatorio, **cuando** un empleado de Colombia intenta acceder a datos personales de clientes de Argentina, **dado que** el sistema opera normalmente con políticas RBAC configuradas, **quiero que** el sistema valide permisos basados en roles, rechace la consulta y registre el intento con timestamp, usuario, IP y tipo de información solicitada, **para** cumplir con regulaciones GDPR y LGPD evitando multas y daño reputacional, **esto debe suceder** con rechazo inmediato (menos de 100ms) y alerta si hay 3 o más intentos en 1 hora.