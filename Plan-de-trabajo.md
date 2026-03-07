# Plan de Trabajo y Distribución de Sprints

## Resumen de Capacidad del Equipo
Para la ejecución del proyecto, se ha planificado una capacidad basada en horas efectivas de trabajo (80% del tiempo de delivery), estableciendo un límite de **16 puntos de historia por semana**. 

| Semana | Horas Delivery | Horas Efectivas (80%) | Puntos Planificados |
| :---: | :---: | :---: | :---: |
| 1 | 40 | 32 | 16 |
| 2 | 40 | 32 | 16 |
| 3 | 40 | 32 | 16 |
| 4 | 40 | 32 | 16 |
| 5 | 40 | 32 | 16 |
| 6 | 40 | 32 | 16 |
| 7 | 40 | 32 | 16 |
| **Total** | **280** | **224** | **112** |

* **Total de puntos a desarrollar:** 109 Puntos
* **Capacidad total del equipo:** 112 Puntos
* **Margen de maniobra:** 3 Puntos

---

## Distribución de Historias de Usuario por Sprint

La estrategia de agrupación prioriza la entrega de **valor de negocio progresivo** y la **mitigación temprana de riesgos arquitectónicos**. Se abordan primero las bases web y de búsqueda, seguidos por el motor transaccional, y finalizando con el ecosistema móvil y reportes.

### 🏃‍♂️ Sprint 1: Fundamentos Web, Búsqueda y Arquitectura Base (Semanas 1-2)
* **Capacidad del Sprint:** 32 Puntos
* **Puntos Planificados:** 32 Puntos
* **Objetivo:** Desplegar un MVP web funcional donde el usuario pueda autenticarse, buscar hoteles con alta eficiencia y retener una habitación temporalmente.

| ID | Historia de Usuario | Puntos | Justificación Estratégica |
| :--- | :--- | :---: | :--- |
| [**HU001**](https://misopopcorn.atlassian.net/browse/PF-50) | Autenticación de Usuarios en Web | 5 | Base funcional para todo el flujo de usuarios. |
| [**HU025**](https://misopopcorn.atlassian.net/browse/PF-89) | Control de acceso basado en roles para protección de datos | 3 | Define la seguridad desde el día 1 junto a HU001. |
| [**HU002**](https://misopopcorn.atlassian.net/browse/PF-5) | Búsqueda de Hospedajes | 8 | Representa el *core* del negocio de TravelHub. |
| [**HU023**](https://misopopcorn.atlassian.net/browse/PF-85) | Mantener performance de búsqueda con crecimiento de catálogo | 3 | Táctica de arquitectura (caché/índices) que debe nacer con el buscador. |
| [**HU004**](https://misopopcorn.atlassian.net/browse/PF-9) | Visualización de detalles de propiedad | 5 | Siguiente paso natural en el embudo de conversión. |
| [**HU005**](https://misopopcorn.atlassian.net/browse/PF-10) | Carrito provisional con hold temporal | 8 | Cierra el flujo de inicio de reserva y prepara el motor transaccional. |

### 🏃‍♂️ Sprint 2: Transaccionalidad, Portal Base y Resiliencia (Semanas 3-4)
* **Capacidad del Sprint:** 32 Puntos
* **Puntos Planificados:** 30 Puntos *(Margen: 2 pts)*
* **Objetivo:** Completar el flujo de pago con su respectiva seguridad, habilitar la gestión básica para los administradores de hoteles y garantizar la elasticidad de la infraestructura.

| ID | Historia de Usuario | Puntos | Justificación Estratégica |
| :--- | :--- | :---: | :--- |
| **HU006** | Cálculo Automático de Tarifa Total | 2 | Continuación inmediata del "Hold" desarrollado en el Sprint 1. |
| **HU008** | Integración con Proveedor de Pagos | 5 | Cierre de la venta y habilitación de ingresos. |
| **HU024** | Detección y bloqueo de fraude en tiempo real | 3 | Táctica de seguridad que se integra en paralelo con el pago. |
| **HU007** | Confirmación de Reserva por email | 2 | Flujo de notificación y comprobante post-pago. |
| **HU003** | Consulta de Reservas de Usuario | 3 | Cierra el ciclo de autogestión del usuario web. |
| **HU010** | Autenticación de Usuarios en Portal | 3 | Habilita el acceso al B2B (administradores de hoteles). |
| **HU013** | Gestión de Tarifas | 5 | Permite a los hoteles configurar sus precios y disponibilidad. |
| **HU014** | Detalle de Reserva con Confirmación o rechazo | 2 | Permite a los hoteles visualizar y gestionar sus ventas. |
| **HU022** | Autoescalado automático ante incrementos súbitos de tráfico | 5 | Infraestructura crítica para soportar el lanzamiento de nuevos canales. |

### 🏃‍♂️ Sprint 3: Ecosistema Móvil, Analítica y Flujos Alternos (Semanas 5-7)
* **Capacidad del Sprint:** 48 Puntos
* **Puntos Planificados:** 47 Puntos *(Margen: 1 pt)*
* **Objetivo:** Lanzar las aplicaciones móviles reutilizando las APIs construidas, implementar herramientas ejecutivas en el portal y habilitar casos de uso complejos como reembolsos.

| ID | Historia de Usuario | Puntos | Justificación Estratégica |
| :--- | :--- | :---: | :--- |
| **HU015** | Autenticación de Usuarios Móvil | 3 | Reutiliza la lógica del servicio de identidad (HU001). |
| **HU016** | Búsqueda de Hospedaje (Móvil) | 5 | Consumo del servicio de catálogo optimizado en Sprint 1. |
| **HU017** | Gestión de Reservas desde Móvil | 3 | Consumo de las APIs transaccionales del Sprint 2. |
| **HU018** | Check-in con Código QR | 8 | Innovación y diferenciador principal de la app móvil. |
| **HU019** | Notificaciones Push Inteligentes | 5 | Mejora la retención y experiencia en el canal móvil. |
| **HU011** | Dashboard Ejecutivo de Reservas | 5 | Analítica de valor para el Portal de Hoteles. |
| **HU012** | Reportes de Ingresos por mes | 5 | Analítica financiera y exportación de datos. |
| **HU021** | Visualización de Feedback de Clientes | 5 | Cierra la experiencia post-viaje y mejora la calidad. |
| **HU009** | Cancelación con Reembolso Automático | 5 | Flujo alterno complejo; ideal abordarlo con el "Happy Path" ya estable. |
| **HU020** | Conversión Automática Multi-Moneda | 3 | Mejora de presentación avanzada para usuarios internacionales. |

---

## Beneficios del Modelo Propuesto
1. **Desbloqueo de Frontend:** Al finalizar las APIs core (Búsqueda, Pagos, Reservas) en las primeras 4 semanas, el desarrollo móvil se puede trabajar en el Sprint 3 consumiendo *endpoints* estables y sin bloqueos.
2. **Mitigación de Riesgos:** Las historias de arquitectura (Seguridad, Performance, Escalabilidad) se desarrollan de manera temprana (Sprints 1 y 2), evitando cuellos de botella e incidentes críticos al final del proyecto.