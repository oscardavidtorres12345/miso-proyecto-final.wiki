# Definición del problema de negocio a resolver.
El problema central es que la plataforma actual de TravelHub es monolítica, lenta y frágil, lo que impide el crecimiento del negocio y genera pérdidas económicas directas.
* Pérdida de ingresos por experiencia de usuario deficiente: Existe una tasa de abandono de carritos del 25-30% debido a tiempos de respuesta lentos (búsquedas de 3-5 segundos). Esto representa una pérdida de oportunidad de aproximadamente USD $300,000 anuales.
* Incapacidad de escalar (Disponibilidad): La infraestructura actual falla en temporadas altas (Semana Santa, Navidad), rechazando entre el 35-40% de las peticiones durante picos de tráfico debido a que la base de datos se satura.
* Fragmentación de inventario (Overbooking): La sincronización manual o por scripts (cada 2-3 horas) con los hoteles provoca sobreventa de habitaciones y pérdida de ofertas, dañando la relación con los partners.
* Vulnerabilidad de Seguridad: La plataforma no cumple con estándares PCI-DSS, almacena datos sensibles inseguros y sufre de fraudes y ataques que cuestan USD $180,000 anuales.
* Falta de Agilidad: La rigidez de la arquitectura actual impide la innovación comercial. Implementar cambios estratégicos sencillos (como nuevos métodos de pago) toma actualmente 6 a 8 semanas , cuando el estándar de la industria debería ser de máximo 40 horas. Esto frena la expansión a nuevos mercados y la adaptación a las necesidades del cliente.
# Definición de objetivos de los stakeholders.

**Negocio y Finanzas (María González):**

* Incrementar los ingresos anuales en un 25% durante los próximos 3 años.
* Recuperar los ingresos perdidos por abandonos de carrito.**Producto y Crecimiento (Laura Fernández):**
* Reducir la tasa de abandono de carritos del 25-30% actual al 8-10% mejorando los tiempos de respuesta.
* Lograr tiempos de búsqueda competitivos (menores a 1 segundo) similares a Booking o Airbnb.

**Infraestructura y Tecnología (Roberto Díaz / Carlos Mendoza):**
* Lograr una disponibilidad del 99.95% (máximo 21.6 min de downtime/mes).
* Reducir la deuda técnica y desacoplar el sistema (especialmente pagos) para permitir innovaciones rápidas (time-to-market).
* Soportar picos de hasta 800 transacciones por minuto mediante autoescalado.

**Seguridad y Cumplimiento (Javier Ríos):**
* Alcanzar cumplimiento total de PCI-DSS 3.2.1, GDPR y regulaciones locales en 12 meses.
* Implementar encriptación end-to-end y tokenización de pagos.

**Operaciones y Partners (Miguel Torres):**
* Sincronización de inventario en tiempo real (máximo 2 minutos) para eliminar el overbooking.

# Definición e identificación de riesgos.

## Riesgo Financiero

**Descripción:**
La plataforma presenta pérdidas económicas significativas derivadas de fraudes en transacciones (aproximadamente USD $180,000 anuales) y de un alto porcentaje de falsas declinaciones de pagos, que afectan cerca del 12% de transacciones legítimas.

**Impacto:**
Disminución directa de ingresos, pérdida de clientes frente a competidores y menor confianza de los stakeholders financieros. Además, estas fallas ponen en riesgo la viabilidad de la inversión si no se demuestra una solución efectiva durante el proyecto.

## Riesgo de Seguridad y Cumplimiento Legal

**Descripción:**
El manejo inseguro de información sensible (almacenamiento de datos de tarjetas en texto plano) y el incumplimiento parcial de normativas como PCI-DSS, GDPR y LGPD exponen a la organización a sanciones legales, demandas y bloqueos operativos por parte de proveedores de pago.

**Impacto:**
Riesgo legal y reputacional elevado, posible imposibilidad de operar pagos en la demo final y rechazo del proyecto por parte de inversionistas o entes reguladores.

## Riesgo Operacional y de Disponibilidad

**Descripción:**
La arquitectura actual, centralizada en un único servidor y región (AWS us-east-1), no soporta adecuadamente los picos de demanda en temporadas altas, generando caídas totales o degradaciones severas del servicio.

**Impacto:**
Interrupciones críticas del negocio, pérdida de transacciones en momentos clave, insatisfacción de clientes y hoteles asociados, y deterioro de los indicadores de confiabilidad del sistema.

## Riesgo de Mantenibilidad y Evolución del Sistema

**Descripción:**
El alto acoplamiento del código, la fragilidad ante cambios y la falta de documentación técnica actualizada provocan que modificaciones menores afecten funcionalidades no relacionadas, incrementando el riesgo de errores en producción y ralentizando la incorporación de nuevos desarrolladores.

**Impacto:**
Baja velocidad de entrega, aumento de errores, sobrecarga del equipo técnico y dificultad para adaptarse rápidamente a cambios en prioridades del negocio.

## Riesgo de Reputación y Confianza del Ecosistema

**Descripción:**
Las inconsistencias en la sincronización de inventario con sistemas hoteleros externos generan sobreventas y cancelaciones forzadas de reservas previamente confirmadas.

**Impacto:**
Pérdida de confianza de viajeros, hoteles y agencias asociadas, deterioro de la imagen de marca y riesgo de abandono de partners estratégicos.
# Descripción de restricciones de negocio y tecnología.

**Restricciones de negocio:**
* Tiempo: El proyecto tiene un límite estricto de 16 semanas en total (8 para arquitectura, 8 para desarrollo).
* Equipo: Máximo 4 personas por fase.
* Presupuesto: Es limitado, por lo que se debe evaluar la viabilidad técnica antes de grandes inversiones y valorar tecnologías open-source.
* Continuidad Operativa: El sistema actual no puede detenerse; la migración al nuevo sistema debe ser gradual mientras la operación continúa.

**Restricciones Tecnológicas:**
* Rendimiento (Latencia):o Búsqueda de hospedaje: <= 800ms (percentil 95).
* Consulta de disponibilidad: <= 200ms (percentil 99).
* Procesamiento de pago: <= 3s.

**Infraestructura:** Debe ser cloud-agnostic (evaluar portabilidad fuera de AWS) y contar con redundancia geográfica (mínimo 2 regiones). 

**Seguridad:** Uso obligatorio de TLS 1.2+ para tránsito, AES-256 para reposo y tokenización para pagos (PCI-DSS).

**Móvil:** La solución móvil debe soportar modo offline con sincronización posterior.

# Descripción de esfuerzo estimado y plan de trabajo

Contexto de planificación

El plan de trabajo se estructura bajo un enfoque iterativo e incremental, alineado a las Historias de Usuario priorizadas y a la capacidad real del equipo.
Cada sprint tiene como objetivo entregar incrementos funcionales y demostrables, manteniendo una carga aproximada de 15–16 puntos de historia por sprint.
La última semana se reserva exclusivamente para estabilización, pruebas integrales y preparación de la demo final, sin incorporación de nuevas funcionalidades.

Capacidad del equipo

* Equipo: 4 ingenieros

* Dedicación individual: 24 horas/semana

* 20 horas (lunes a viernes)

* 4 horas (sábado, uso estratégico)

* Capacidad total del equipo: 96 horas-hombre por semana

* Duración Fase 2: 8 semanas

* Presupuesto total de esfuerzo: 768 horas-hombre

* Las horas de los sábados se utilizarán prioritariamente para:

1. Integración entre servicios

2. Resolución de deuda técnica

3. Corrección de defectos críticos con el fin de minimizar bloqueos durante la semana laboral.


# Sprint 1 — Core Services & Seguridad

* Objetivo: establecer la base de autenticación y exploración del sistema.
* Carga estimada: ~15–16 puntos de historia

### Historias de Usuario cubiertas (ejemplos):

HU001 / HU010 / HU015 – Autenticación de usuarios (Web, Portal, Móvil)

HU002 – Búsqueda de hospedajes

HU025 – Control de acceso basado en roles

### Entregables:

Implementación del Identity Service:

Autenticación basada en JWT

Roles y permisos (RBAC)

Implementación del Catalog/Search Service:

Consulta de propiedades y habitaciones

Base de datos de lectura optimizada (Elastic/Mongo u equivalente)

Endpoints iniciales expuestos vía API Gateway

Validación básica de seguridad y acceso por rol

# Sprint 2 — Núcleo Transaccional (Inventario y Reservas)

* Objetivo: permitir disponibilidad confiable y reservas controladas.
* Carga estimada: ~15–16 puntos de historia

### Historias de Usuario cubiertas:

HU005 – Carrito provisional con hold temporal

HU006 – Cálculo automático de tarifa total

HU003 – Consulta de reservas

HU014 – Confirmación o rechazo de reservas por hotel

### Entregables:

Inventory Service:

Lógica de cupos y disponibilidad

Integración con PMS (webhooks)

Booking Service:

Carrito provisional con expiración (hold)

Máquina de estados de reserva

Cache para holds temporales

Persistencia transaccional alineada a sharding activo-activo

# Sprint 3 — Pagos, Eventos y Comunicación Asíncrona

* Objetivo: completar el flujo de compra y notificación end-to-end.
* Carga estimada: ~15–16 puntos de historia

### Historias de Usuario cubiertas:

HU008 – Integración con proveedor de pagos

HU009 – Cancelación con reembolso automático

HU007 – Confirmación de reserva por email

HU019 – Notificaciones push

HU024 – Detección y bloqueo de fraude

HU020 – Conversión automática multi-moneda

### Entregables:

Payment Service:

Integración mock con Stripe/PayPal

Idempotency keys para evitar cobros duplicados

Fraud Service:

Evaluación de riesgo previa a autorización

FX/Currency Service:

Conversión de moneda vía API externa

Notification Service:

Envío de emails y push notifications

Configuración del Message Broker:

Comunicación asíncrona entre servicios

Publicación y consumo de eventos de negocio

# Sprint 4 — Integración Final, Estabilización y Demo

* Objetivo: asegurar que todo el sistema funcione correctamente y esté listo para stakeholders.
* Carga estimada: solo hardening y pruebas (sin nuevas HUs)

### Actividades clave:

Integración completa de frontends (Web y Mobile):

Flujo de checkout

Consulta de “Mis Reservas”

Pruebas funcionales end-to-end

Pruebas de carga y resiliencia:

Simulación de caída de una región (chaos engineering básico)

Verificación de RTO < 15 minutos

Corrección de defectos críticos

Congelación de código (code freeze)

Preparación y ensayo de la demo final

# Modelo de contexto
![Modelo de Contexto](https://private-user-images.githubusercontent.com/178240148/546675344-852236d3-7f91-4ccc-8345-b811628d52a4.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzA1Mjk2NTAsIm5iZiI6MTc3MDUyOTM1MCwicGF0aCI6Ii8xNzgyNDAxNDgvNTQ2Njc1MzQ0LTg1MjIzNmQzLTdmOTEtNGNjYy04MzQ1LWI4MTE2MjhkNTJhNC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMjA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDIwOFQwNTQyMzBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iNjU2MmEyNzA1NzZhMjcwNWY3NWU4YTViY2ExNDhiNWEzYTdjMWEzMWYxZGRjMjI4YjdhMjUwYmU3NTY1YWVhJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.4pGeB3bhuxB0PKTB1eRNl2iuZ4eCG2hoJ_b6k60K_Aw)

[Si no puede visualizar correctamente la imagen, haga clic aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/e_herediar_uniandes_edu_co/IQCRUAoaCvLqSawKlXphQGGqAeBkkUrPGh6yEJ1M16UyGW4?e=Zprgxo)

# Modelo de dominio
![Modelo de Dominio](https://private-user-images.githubusercontent.com/178240148/546675295-353dcb43-eef3-4b3f-b6b6-b4c0b305b25c.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzA1Mjk2NTAsIm5iZiI6MTc3MDUyOTM1MCwicGF0aCI6Ii8xNzgyNDAxNDgvNTQ2Njc1Mjk1LTM1M2RjYjQzLWVlZjMtNGIzZi1iNmI2LWI0YzBiMzA1YjI1Yy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMjA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDIwOFQwNTQyMzBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wYTRhOTFhZDg4OGIwNmIzYmIxNjAwZjAwNjIzYTVjMjI1N2YyN2NiNjg0ZjQwYzMzYWY0YjY1OGJlM2M3Y2I0JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.rOmPKKsrs0PrFjycr1dgKp4XG1LIN60DL6ie3pj6jfs)

[Si no puede visualizar correctamente la imagen, haga clic aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/e_herediar_uniandes_edu_co/IQA1saM1zGCRR6oEHObZ354mAWe-g6Uk2dTmUJnYuRDsBn4?e=su8rNC)

# Modelo de componentes
![Modelo de Componentes](https://private-user-images.githubusercontent.com/178240148/546676878-18c59011-daed-40c9-885a-820eb1aaa8e5.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzA1Mjk2NTAsIm5iZiI6MTc3MDUyOTM1MCwicGF0aCI6Ii8xNzgyNDAxNDgvNTQ2Njc2ODc4LTE4YzU5MDExLWRhZWQtNDBjOS04ODVhLTgyMGViMWFhYThlNS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMjA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDIwOFQwNTQyMzBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03ZGJmZDdjZjFlMTNlZDE5ZjAyZWQ1ODNiYjc5MmVjNzI2NTIxNDUxMDE0OWZhNGViZmM5NGY2MzVkYWYwODY1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.ZIXgRkliNFtAOGBkKP_wxmHRdRnGjAKzizGxR-MRJ2k)

[Si no puede visualizar correctamente la imagen, haga clic aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/e_herediar_uniandes_edu_co/IQCmGPABJeaUSrX70vakrZv3ARaJNN83odMf5egurp6WcAc?e=DlixBe)

# Modelo de despliegue
![Modelo de Despliegue](https://private-user-images.githubusercontent.com/178240148/546702339-5dab7efb-60dd-40ac-bf52-077c2e3316aa.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzA1Mjk2NTAsIm5iZiI6MTc3MDUyOTM1MCwicGF0aCI6Ii8xNzgyNDAxNDgvNTQ2NzAyMzM5LTVkYWI3ZWZiLTYwZGQtNDBhYy1iZjUyLTA3N2MyZTMzMTZhYS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMjA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDIwOFQwNTQyMzBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kYjcwODgyNTcwYjVjZjE2MzE3M2EyNzliZDQxNzhiOWQzOTNmNjMyYmNiMmY2NzdjMWY3MTU1OWNiNDlmYWQ5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9._17-V4ZzVxTBXtB-jjBpfxGV1deICMMWJ2xqusO0Fjg)

[Si no puede visualizar correctamente la imagen, haga clic aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/e_herediar_uniandes_edu_co/IQBUO-w3L2ALTrFDruOTVXJUAawy5BAPoLs7lM2KNLvoM0U?e=xIceX8)