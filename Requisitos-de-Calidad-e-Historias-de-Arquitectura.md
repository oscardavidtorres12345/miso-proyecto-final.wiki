## ⚡ Escenarios de Calidad

### Escalabilidad

#### Escenario 1: Crecimiento de Tráfico en Promoción Especial

| ID: | EC001 | Versión | 1 |
|-----|-------|---------|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Campaña de marketing que genera incremento súbito de usuarios | Aumento de 150 TPM a 800 TPM en 15 minutos | Infraestructura de aplicación | Operación con pico de demanda no planificado |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema detecta el incremento de carga y automáticamente escala horizontalmente agregando instancias de servicios de búsqueda, reserva y pagos | El autoescalado debe completarse en menos de 3 minutos sin rechazar peticiones ni degradar tiempos de respuesta |

#### Escenario 2: Crecimiento Anual del Catálogo de Propiedades

| ID: | EC002 | Versión | 1 |
|-----|-------|---------|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Expansión del negocio que incorpora nuevos hoteles | Crecimiento de 1,200 a 2,500 propiedades (10,000 a 30,000 SKUs) en 3 años | Base de datos y sistema de búsqueda | Operación normal con crecimiento gradual |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema particiona datos geográficamente (sharding), optimiza índices y distribuye consultas entre réplicas de lectura | Los tiempos de búsqueda deben mantenerse en menos de 800ms (percentil 95) independientemente del tamaño del catálogo |

---

### Seguridad

#### Escenario 3: Intento de Fraude con Tarjeta Clonada

| ID: | EC003 | Versión | 1 |
|-----|-------|---------|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Atacante intentando realizar múltiples reservas con tarjetas de crédito robadas | 15 intentos de pago en 2 minutos desde misma IP con diferentes tarjetas | Sistema de detección de fraude | Operación normal |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema detecta el patrón anómalo (velocidad sospechosa), bloquea temporalmente la IP, registra el evento en logs de auditoría y genera alerta al equipo de seguridad | La detección y bloqueo deben ejecutarse en menos de 2 segundos desde el segundo intento sospechoso |

#### Escenario 4: Acceso No Autorizado a Datos de Clientes

| ID: | EC004 | Versión | 1 |
|-----|-------|---------|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Empleado de Colombia intentando acceder a datos personales de clientes de Argentina | Consulta a base de datos de información de clientes fuera de su región autorizada | Sistema de control de acceso (RBAC) | Operación normal |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema valida permisos basados en roles, rechaza la consulta, registra el intento en logs de auditoría con timestamp, usuario, IP y tipo de información solicitada | El rechazo debe ser inmediato (< 100ms) y debe generar alerta al equipo de seguridad si hay intentos repetidos (3+ en 1 hora) |

---

## 📖 Historias de Arquitectura

**HA001:** **Como** gerente de marketing ejecutando campaña promocional, **cuando** se genera un incremento súbito de usuarios que aumenta el tráfico de 150 TPM a 800 TPM en 15 minutos, **dado que** el sistema opera con pico de demanda no planificado, **quiero que** el sistema detecte el incremento de carga y automáticamente escale horizontalmente agregando instancias de servicios de búsqueda, reserva y pagos, **para** aprovechar la campaña sin perder ventas por rechazo de peticiones, **esto debe suceder** en menos de 3 minutos sin rechazar peticiones ni degradar tiempos de respuesta.

**HA002:** **Como** director de expansión del negocio, **cuando** el catálogo crece de 1,200 a 2,500 propiedades (10,000 a 30,000 SKUs) durante 3 años, **dado que** el sistema opera normalmente con crecimiento gradual, **quiero que** el sistema particione datos geográficamente (sharding), optimice índices y distribuya consultas entre réplicas de lectura, **para** mantener la competitividad sin inversiones masivas en refactorización, **esto debe suceder** manteniendo tiempos de búsqueda menores a 800ms (percentil 95) independientemente del tamaño del catálogo.

**HA003:** **Como** responsable de seguridad y cumplimiento, **cuando** un atacante intenta realizar 15 pagos en 2 minutos desde la misma IP con diferentes tarjetas, **dado que** el sistema de detección de anomalías opera normalmente, **quiero que** el sistema detecte el patrón anómalo, bloquee temporalmente la IP, registre el evento y genere alerta al equipo de seguridad, **para** proteger a la empresa de pérdidas por fraude y mantener cumplimiento PCI-DSS, **esto debe suceder** en menos de 2 segundos desde el segundo intento sospechoso.

**HA004:** **Como** director de cumplimiento regulatorio, **cuando** un empleado de Colombia intenta acceder a datos personales de clientes de Argentina, **dado que** el sistema opera normalmente con políticas RBAC configuradas, **quiero que** el sistema valide permisos basados en roles, rechace la consulta y registre el intento con timestamp, usuario, IP y tipo de información solicitada, **para** cumplir con regulaciones GDPR y LGPD evitando multas y daño reputacional, **esto debe suceder** con rechazo inmediato (menos de 100ms) y alerta si hay 3 o más intentos en 1 hora.