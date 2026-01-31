# Aplicación bajo pruebas
* Nombre de la aplicación: TravelHub
* Versión: 1.0.0
* Descripción: La solución de propone una transformación digital integral de TravelHub mediante una arquitectura moderna basada en microservicios en la nube, capaz de soportar 800 transacciones por minuto y garantizar disponibilidad del 99.95%. Incluye una plataforma web optimizada, aplicaciones móviles iOS/Android, y un portal hotelero con sincronización de inventario en tiempo real (cada 2 minutos). El sistema incorpora pagos seguros cumpliendo PCI-DSS 3.2.1, GDPR y LGPD, reduciendo fraude y overbooking significativamente. Esta infraestructura escalable permitirá implementar nuevas funcionalidades en 5 días vs 6-8 semanas actuales, recuperando USD $300K en ingresos perdidos por abandono de carrito.

## Funcionalidades: 

|Identificador|Funcionalidad|Descripción|
|---|---|---|
|F001|Autenticación de usuarios (web)|Sistema de login y registro para viajeros en la plataforma web con validación de credenciales y gestión de sesiones.|
|F002|Busqueda rapida de hospedajes (web)|Motor de búsqueda que permite filtrar hospedajes por ubicación, fechas, capacidad, amenidades y rango de precio con resultados en menos de 800ms.|
|F003|Gestión de reserva y carrito de compra (web)| Sistema de carrito provisional con hold de 15 minutos que permite crear, modificar y confirmar reservas con cálculo automático de tarifas e impuestos.|
|F004|Servicio de pagos (web)|Procesamiento seguro de pagos a través de múltiples proveedores (Stripe, Mercado Pago, PayPal) con tokenización y cumplimiento PCI-DSS 3.2.1.|
|F005|Sincronización continua de inventarios (web)|Integración en tiempo real con sistemas PMS de hoteles mediante webhooks para actualizar disponibilidad cada 2 minutos máximo.|
|F006|Autenticación de usuarios (móvil)|Sistema de login y registro para viajeros en aplicaciones móviles iOS/Android con gestión de sesiones persistentes.|
|F007|Busqueda de hospedajes (móvil)|Funcionalidad de búsqueda con filtros en aplicación móvil, incluyendo modo offline con caché sincronizado.|
|F008|Gestión de reservas (móvil)|Visualización y administración de reservas desde la app móvil con opciones para modificar o cancelar.|
|F009|Check-in con código QR (móvil)|Sistema de check-in digital mediante escaneo de código QR para acceso sin contacto al hospedaje.|
|F010|Notificaciones push inteligentes (móvil)|Sistema de alertas en tiempo real para confirmaciones, cambios de estado, recordatorios y promociones relevantes.|
|F011|Autenticación de usuarios (portal)|Sistema de login seguro con autenticación multifactor (MFA) para hoteles y personal administrativo.|
|F012|Gestión de cambios (portal)|Herramienta para que hoteles procesen modificaciones de reservas, cambios de fecha y cancelaciones con aplicación automática de políticas.|
|F013|Dashboard ejecutivo de reservas (portal)|Panel de control con visualización consolidada de reservas, filtros avanzados y búsqueda para gestión hotelera.|
|F014|Reporte de ocupación e ingresos (portal)|Generación automática de reportes detallados de ocupación, ingresos y métricas de desempeño exportables en PDF/Excel.|
|F015|Gestión de politicas y términos (portal)|Administración de políticas de cancelación, términos y condiciones, y requisitos especiales por propiedad.|
|F016|Visualización de feedback clientes (portal)|Sistema integrado para que hoteles visualicen reseñas, ratings y comentarios de huéspedes.|
|F017|Gestión de comisiones y facturación (portal)| Cálculo automático de comisiones para agencias, reconciliación de pagos y generación de facturas.|


## Escenarios
| Identificador Funcionalidad | Funcionalidad | Identificador Escenario | Escenario |
|----------------------------|---------------|------------------------|-----------|
| F001 | Autenticación de usuarios (web) | E001 | Usuario nuevo se registra exitosamente con datos válidos |
| F001 | Autenticación de usuarios (web) | E002 | Usuario existente inicia sesión con credenciales correctas |
| F001 | Autenticación de usuarios (web) | E003 | Sistema rechaza inicio de sesión con credenciales incorrectas |
| F001 | Autenticación de usuarios (web) | E004 | Sistema valida formato de email y fortaleza de contraseña en registro |
| F001 | Autenticación de usuarios (web) | E005 | Sesión expira automáticamente después del tiempo de inactividad |
| F002 | Búsqueda rápida de hospedajes (web) | E006 | Búsqueda por ciudad y fechas retorna resultados en menos de 800ms |
| F002 | Búsqueda rápida de hospedajes (web) | E007 | Filtros combinados (precio, amenidades, capacidad) funcionan correctamente |
| F002 | Búsqueda rápida de hospedajes (web) | E008 | Sistema maneja búsquedas sin resultados de forma adecuada |
| F002 | Búsqueda rápida de hospedajes (web) | E009 | Búsqueda con fechas inválidas muestra mensaje de error apropiado |
| F002 | Búsqueda rápida de hospedajes (web) | E010 | Sistema mantiene rendimiento bajo carga de múltiples búsquedas simultáneas |
| F003 | Gestión de reserva y carrito de compra (web) | E011 | Usuario agrega hospedaje al carrito y se genera hold de 15 minutos |
| F003 | Gestión de reserva y carrito de compra (web) | E012 | Sistema calcula correctamente tarifa total con impuestos y descuentos |
| F003 | Gestión de reserva y carrito de compra (web) | E013 | On hold expira después de 15 minutos y libera la habitación |
| F003 | Gestión de reserva y carrito de compra (web) | E014 | Usuario puede modificar fechas o capacidad antes de confirmar |
| F003 | Gestión de reserva y carrito de compra (web) | E015 | Sistema previene overbooking cuando dos usuarios intentan reservar simultáneamente |
| F004 | Servicio de pagos (web) | E016 | Pago exitoso procesa transacción y confirma reserva |
| F004 | Servicio de pagos (web) | E017 | Sistema rechaza tarjeta con fondos insuficientes apropiadamente |
| F004 | Servicio de pagos (web) | E018 | Tokenización protege datos de tarjeta (nunca se almacenan en texto plano) |
| F004 | Servicio de pagos (web) | E019 | Sistema detecta y bloquea transacciones duplicadas/fraudulentas |
| F004 | Servicio de pagos (web) | E020 | Fallo en proveedor de pago no afecta búsquedas ni otras funcionalidades |
| F005 | Sincronización continua de inventarios (web) | E021 | Actualización de disponibilidad desde PMS se refleja en menos de 2 minutos |
| F005 | Sincronización continua de inventarios (web) | E022 | Sistema maneja correctamente conflictos de sincronización simultánea |
| F005 | Sincronización continua de inventarios (web) | E023 | Conversión automática de tarifas en múltiples monedas funciona correctamente |
| F005 | Sincronización continua de inventarios (web) | E024 | Fallo en webhook de un hotel no afecta sincronización de otros hoteles |
| F005 | Sincronización continua de inventarios (web) | E025 | Sistema registra y notifica discrepancias de inventario detectadas |
| F006 | Autenticación de usuarios (móvil) | E026 | Usuario inicia sesión en app móvil y sesión persiste entre cierres de app |
| F006 | Autenticación de usuarios (móvil) | E027 | Logout cierra sesión de forma segura y limpia datos locales |
| F006 | Autenticación de usuarios (móvil) | E028 | App maneja correctamente pérdida de conexión durante autenticación |
| F007 | Búsqueda de hospedajes (móvil) | E029 | Búsqueda online retorna resultados con filtros aplicados correctamente |
| F007 | Búsqueda de hospedajes (móvil) | E030 | Modo offline permite búsqueda en caché sincronizado previamente |
| F007 | Búsqueda de hospedajes (móvil) | E031 | Resultados se actualizan automáticamente al recuperar conexión |
| F007 | Búsqueda de hospedajes (móvil) | E032 | Imágenes de propiedades cargan progresivamente sin bloquear interfaz |
| F008 | Gestión de reservas (móvil) | E033 | Usuario visualiza todas sus reservas activas y pasadas |
| F008 | Gestión de reservas (móvil) | E034 | Modificación de fecha de reserva procesa correctamente con nueva tarifa |
| F008 | Gestión de reservas (móvil) | E035 | Cancelación aplica política correcta y procesa reembolso |
| F008 | Gestión de reservas (móvil) | E036 | Cambios se sincronizan inmediatamente con versión web |
| F009 | Check-in con código QR (móvil) | E037 | Escaneo exitoso de código QR válido completa check-in |
| F009 | Check-in con código QR (móvil) | E038 | Sistema valida que el check-in se realiza en fechas correctas de reserva |
| F009 | Check-in con código QR (móvil) | E039 | Código QR inválido o expirado muestra mensaje de error apropiado |
| F009 | Check-in con código QR (móvil) | E040 | Check-in actualiza estado de reserva en tiempo real |
| F009 | Check-in con código QR (móvil) | E041 | Sistema funciona offline y sincroniza cuando recupera conexión |
| F010 | Notificaciones push inteligentes (móvil) | E042 | Usuario recibe notificación de confirmación inmediatamente después de reservar |
| F010 | Notificaciones push inteligentes (móvil) | E043 | Recordatorio se envía 24 horas antes de check-in |
| F010 | Notificaciones push inteligentes (móvil) | E044 | Usuario recibe alerta cuando hotel modifica o rechaza reserva |
| F010 | Notificaciones push inteligentes (móvil) | E045 | Sistema respeta preferencias de notificaciones del usuario |
| F010 | Notificaciones push inteligentes (móvil) | E046 | Notificaciones incluyen deep links que abren la reserva correspondiente |
| F011 | Autenticación de usuarios (portal) | E047 | Hotel inicia sesión con credenciales y MFA obligatorio |
| F011 | Autenticación de usuarios (portal) | E048 | Sistema valida segundo factor (código SMS/app autenticador) |
| F011 | Autenticación de usuarios (portal) | E049 | Múltiples intentos fallidos bloquean cuenta temporalmente |
| F011 | Autenticación de usuarios (portal) | E050 | Roles diferentes (administrador, recepcionista) tienen permisos apropiados |
| F011 | Autenticación de usuarios (portal) | E051 | Sesión expira y requiere re-autenticación después de período de inactividad |
| F012 | Gestión de cambios (portal) | E052 | Hotel confirma reserva pendiente y sistema notifica al viajero |
| F012 | Gestión de cambios (portal) | E053 | Hotel rechaza reserva con razón válida y sistema procesa reembolso |
| F012 | Gestión de cambios (portal) | E054 | Modificación de fecha aplica políticas y recalcula tarifa automáticamente |
| F012 | Gestión de cambios (portal) | E055 | Cancelación iniciada por hotel aplica penalizaciones según términos |
| F012 | Gestión de cambios (portal) | E056 | Todos los cambios quedan registrados en historial auditable con timestamp |
| F013 | Dashboard ejecutivo de reservas (portal) | E057 | Dashboard carga todas las reservas del hotel con filtros funcionales |
| F013 | Dashboard ejecutivo de reservas (portal) | E058 | Búsqueda por nombre de huésped, fecha o ID retorna resultados correctos |
| F013 | Dashboard ejecutivo de reservas (portal) | E059 | Vista se actualiza en tiempo real cuando llegan nuevas reservas |
| F013 | Dashboard ejecutivo de reservas (portal) | E060 | Exportación de datos a Excel/PDF genera archivo correctamente |
| F013 | Dashboard ejecutivo de reservas (portal) | E061 | Dashboard mantiene rendimiento con más de 1000 reservas |
| F014 | Reporte de ocupación e ingresos (portal) | E062 | Reporte mensual calcula ocupación y ingresos totales correctamente |
| F014 | Reporte de ocupación e ingresos (portal) | E063 | Gráficos visualizan tendencias de ocupación por día/semana/mes |
| F014 | Reporte de ocupación e ingresos (portal) | E064 | Comparación con períodos anteriores muestra variación porcentual |
| F014 | Reporte de ocupación e ingresos (portal) | E065 | Filtros por tipo de habitación o rango de fechas funcionan correctamente |
| F014 | Reporte de ocupación e ingresos (portal) | E066 | Exportación genera reporte profesional en PDF con branding del hotel |
| F015 | Gestión de políticas y términos (portal) | E067 | Hotel crea nueva política de cancelación con reglas específicas |
| F015 | Gestión de políticas y términos (portal) | E068 | Modificación de política se aplica solo a reservas futuras |
| F015 | Gestión de políticas y términos (portal) | E069 | Términos y condiciones se actualizan y viajeros ven versión vigente |
| F015 | Gestión de políticas y términos (portal) | E070 | Requisitos especiales (depósito, documentación) se configuran por propiedad |
| F015 | Gestión de políticas y términos (portal) | E071 | Sistema valida que políticas cumplan con regulaciones locales |
| F016 | Visualización de feedback clientes (portal) | E072 | Hotel visualiza todas las reseñas y ratings recibidos |
| F016 | Visualización de feedback clientes (portal) | E073 | Filtros por calificación o fecha funcionan correctamente |
| F016 | Visualización de feedback clientes (portal) | E074 | Sistema calcula y muestra rating promedio actualizado |
| F016 | Visualización de feedback clientes (portal) | E075 | Hotel puede responder a reseñas y respuesta se publica |
| F016 | Visualización de feedback clientes (portal) | E076 | Métricas de satisfacción se visualizan en gráficos de tendencia |
| F017 | Gestión de comisiones y facturación (portal) | E077 | Sistema calcula comisiones correctamente según porcentaje configurado |
| F017 | Gestión de comisiones y facturación (portal) | E078 | Factura se genera automáticamente con todos los detalles de transacciones |
| F017 | Gestión de comisiones y facturación (portal) | E079 | Reporte de comisiones pendientes muestra montos adeudados a agencias |
| F017 | Gestión de comisiones y facturación (portal) | E080 | Reconciliación de pagos actualiza estados de facturas correctamente |
| F017 | Gestión de comisiones y facturación (portal) | E081 | Exportación de facturas en formato requerido por regulaciones fiscales locales |

## Arquitectura

## Diagrama de contexto
![Diagrama de contexto](https://private-user-images.githubusercontent.com/178240148/543141172-f60af4da-b121-43fb-89e7-7a5991b77109.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Njk4MTkyMTIsIm5iZiI6MTc2OTgxODkxMiwicGF0aCI6Ii8xNzgyNDAxNDgvNTQzMTQxMTcyLWY2MGFmNGRhLWIxMjEtNDNmYi04OWU3LTdhNTk5MWI3NzEwOS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMTMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDEzMVQwMDIxNTJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iNmM0NmY2M2RlY2Q5YjY4ZmFjMTUwZGI5MjRlOWVmMTYwYWE3MTQ0NDBiMTFlNTkxZjhiMDkyYjIyOTE1M2E2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.lXoNiTwjqRUIMWeD_W6ogwcWp9SVfZE6qKOzlNy-qaw)

## Modelo de datos
![Modelo de datos](https://private-user-images.githubusercontent.com/178240148/543141405-08f27e92-0176-4386-9817-775f28165915.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Njk4MTk0OTQsIm5iZiI6MTc2OTgxOTE5NCwicGF0aCI6Ii8xNzgyNDAxNDgvNTQzMTQxNDA1LTA4ZjI3ZTkyLTAxNzYtNDM4Ni05ODE3LTc3NWYyODE2NTkxNS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMTMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDEzMVQwMDI2MzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iYzY2NTE2MDg0NDI1NzljNTgxNDg0OTkwYmE2YTFkZmMzNzcwMTRhZWViNzhkMjlkYzgwM2QwMDdkZjFmNmUzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.yuNriZ0Bo54_vPINks-g2rP0XSk9N-ioDvfRHdwDC7E)
## Modelo de GUI
Por definir cuando se llegue a la semana 4.

# Contexto de la estrategia de pruebas
## Objetivos
* Simular el comportamiento real de un usuario en escenarios escogidos de las funcionalidades implementadas en la aplicación web y portal web de TravelHub, a través de pruebas de extremo a extremo automatizadas con la API de automatización escogida (Playwright) y con una estrategia de generación de datos pseudoaleatoria, con el presupuesto otorgado y durante cada sprint, aplicando una estrategia de pruebas, para validar que el sistema se comporta como es esperado.
* Simular el comportamiento real de un usuario en escenarios escogidos de las funcionalidades implementadas en las aplicaciones móviles Android/iOS de TravelHub, a través de pruebas de extremo a extremo automatizadas con la API de automatización escogida (Detox) y con una estrategia de generación de datos pseudoaleatoria, con el presupuesto otorgado y durante cada sprint, aplicando una estrategia de pruebas, para validar que el sistema se comporta como es esperado.
* Asegurar que el sistema TravelHub mantiene una disponibilidad mínima del 99.95% mensual, en escenarios escogidos, mediante pruebas de monitoreo continuo con health checks automatizados cada 10 segundos, complementado con pruebas de carga sostenida que mantengan 150-200 TPM para detectar degradación gradual, memory leaks o fallos intermitentes, dentro del presupuesto disponible y durante cada sprint.
* Imitar la capacidad de recuperación y resiliencia del sistema TravelHub mediante pruebas de picos que simulen incrementos súbitos de tráfico durante temporadas altas alcanzando hasta 800 TPM con 1000 usuarios concurrentes, pruebas de estrés que identifiquen el punto de quiebre del sistema sobrepasando su capacidad nominal, pruebas de capacidad para determinar los límites máximos de usuarios y transacciones soportadas, y pruebas de concurrencia que validen la integridad de datos bajo operaciones simultáneas, dentro del presupuesto disponible y durante cada sprint.

## Duración de la iteración de pruebas
La iteración de pruebas se realizará dentro de cada sprint, asignando 1 día para construcción de artefactos de pruebas (funcionales y no funcionales), 1 día para la ejecución de pruebas, junto con un reporte de estas y 1 día para la corrección de escenarios fallidos.

## Presupuesto de pruebas

* Recursos humanos: El equipo está compuesto por cuatro ingenieros automatizadores senior, cada uno con 8 horas disponibles para cada iteración, los cuales cuentan con conocimiento en realización de pruebas exploratorias manuales y automatizadas, además experiencia con pruebas automatizadas de extremo a extremo con herramientas como Playwright y Cypress, estas con diferentes estrategias de generación de datos (pool de datos a-priori, pool de datos pseudo-aleatorio y aleatorio). Además cuentan con experiencia en construcción y ejecución de pruebas de estrés, capacidad, carga, picos de estrés y concurrencia con JMeter. Los cuatro ingenieros tienen experiencia con lenguajes de programación como Javascript y Python, cuentan con conocimiento en manejo de terminales UNIX y tienen certificaciones de AWS Certified Developer - Associate, además de experiencia trabajando bajo metodologías ágiles.
Referencia: [Habilidades para el ingeniero automatizador](https://recluit.com/habilidades-para-el-ingeniero-automatizador/)
Referencia: [Certificación - Certified Developer Associate](https://aws.amazon.com/es/certification/certified-developer-associate/)

* Recursos computacionales: Cada ingeniero automatizador senior, cuenta con su propio equipo de trabajo para la ejecución de pruebas, con las siguientes especificaciones:

|Equipo|Sistema Operativo|Especificaciones|
|---|---|---|
|Ing. automatizador 1|MacOS Tahoe 26.2|RAM: 8GB, Procesador: Apple M1, SSD|
|Ing. automatizador 2|MacOS Tahoe 26.2|RAM: 18GB, Procesador: Apple M3 Pro, SSD|
|Ing. automatizador 3|MacOS Tahoe 26.2|RAM: 18GB, Procesador: Apple M1 Pro, SSD|
|Ing. automatizador 4|MacOS Tahoe 26.2|RAM: 48GB, Procesador: Apple M4 Pro, SSD|

## TNT (Tecnicas, niveles y tipos) de pruebas

|Objetivo|Tipo|Nivel|Técnica|
|---|---|---|---|
|Simular el comportamiento real de un usuario en escenarios escogidos de las funcionalidades implementadas en la aplicación web y portal web de TravelHub, a través de pruebas de extremo a extremo automatizadas con la API de automatización escogida (Playwright) y con una estrategia de generación de datos pseudoaleatoria, con el presupuesto otorgado y durante cada sprint, aplicando una estrategia de pruebas, para validar que el sistema se comporta como es esperado.|Funcionales|Sistema|APIs de automatización (Playwright)|
|Simular el comportamiento real de un usuario en escenarios escogidos de las funcionalidades implementadas en las aplicaciones móviles Android/iOS de TravelHub, a través de pruebas de extremo a extremo automatizadas con la API de automatización escogida (Detox) y con una estrategia de generación de datos pseudoaleatoria, con el presupuesto otorgado y durante cada sprint, aplicando una estrategia de pruebas, para validar que el sistema se comporta como es esperado.|Funcionales|Sistema|APIs de Automatización (Detox)|
|Asegurar que el sistema TravelHub mantiene una disponibilidad mínima del 99.95% mensual, en escenarios escogidos, mediante pruebas de monitoreo continuo con health checks automatizados cada 10 segundos, complementado con pruebas de carga sostenida que mantengan 150-200 TPM para detectar degradación gradual, memory leaks o fallos intermitentes, dentro del presupuesto disponible y durante cada sprint.|No funcionales|Sistema|APIs de Automatización (JMeter)|
|Imitar la capacidad de recuperación y resiliencia del sistema TravelHub mediante pruebas de picos que simulen incrementos súbitos de tráfico durante temporadas altas alcanzando hasta 800 TPM con 1000 usuarios concurrentes, pruebas de estrés que identifiquen el punto de quiebre del sistema sobrepasando su capacidad nominal, pruebas de capacidad para determinar los límites máximos de usuarios y transacciones soportadas, y pruebas de concurrencia que validen la integridad de datos bajo operaciones simultáneas, dentro del presupuesto disponible y durante cada sprint.|No funcionales|Sistema|APIs de Automatización (JMeter)|

## Distribución del esfuerzo
<img width="1185" height="573" alt="Screenshot 2026-01-29 at 6 16 02 PM" src="https://github.com/user-attachments/assets/96721008-0a12-4e66-a032-641443363591" />



