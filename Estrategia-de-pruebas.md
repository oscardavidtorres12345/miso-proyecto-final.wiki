# Aplicación bajo pruebas
* Nombre de la aplicación: TravelHub
* Versión: 1.0.0
* Descripción: La solución de propone una transformación digital integral de TravelHub mediante una arquitectura moderna basada en microservicios en la nube, capaz de soportar 800 transacciones por minuto y garantizar disponibilidad del 99.95%. Incluye una plataforma web optimizada, aplicaciones móviles iOS/Android, y un portal hotelero con sincronización de inventario en tiempo real (cada 2 minutos). El sistema incorpora pagos seguros cumpliendo PCI-DSS 3.2.1, GDPR y LGPD, reduciendo fraude y overbooking significativamente. Esta infraestructura escalable permitirá implementar nuevas funcionalidades en 5 días vs 6-8 semanas actuales, recuperando USD $300K en ingresos perdidos por abandono de carrito.

## Funcionalidades: 

|Identificador|Funcionalidad|Descripción|
|---|---|---|
|F001|Autenticación de usuarios (web)|Sistema de login y registro para viajeros en la plataforma web con validación de credenciales y gestión de sesiones.|
|F002|Busqueda de hospedajes (web)|Motor de búsqueda que permite filtrar hospedajes por ubicación, fechas, capacidad, amenidades y rango de precio.|
|F003|Consulta de reservas de usuario (web)|Sección en donde el usuario puede ver sus reservas pasadas y futuras.|
|F004|Visualización de detalles de propiedad (web)|Detalle de una propiedad a alquilar o rentar.|
|F005|Carrito provisional con hold temporal (web)|Reserva temporal de 15 minutos hasta que se complete el pago.|
|F006|Calculo automatico de tarifa total (web)|Detalle de costo final de una reserva, incluyendo impuestos y descuentos.|
|F007|Confirmación de reserva por mail (web)|Cuando el usuario ha completado una reserva, debe llegar un correo de confirmación con detalles de esta.|
|F008|Integración con proveedor de pagos (web)|La transacción del pago de la reserva será a través de un proveedor o tercero.|
|F009|Cancelación con reembolso automatico (web)|El usuario desea cancelar su reserva de acuerdo a las politicas del hotel y el proceso de reembolso del dinero debe ser automatico.|
|F010|Autenticación de usuarios en el portal (portal)|Sistema de login y registro para hoteles en el portal web con validación de credenciales y gestión de sesiones.|
|F011|Dashboard ejecutivo de reservas (portal)|Visibilidad del estado del hotel en cuando a reservas.|
|F012|Reporte de ingresos por mes (portal)|Ingresos visualizados en graficos y tablas para descargar.|
|F013|Gestión de tarifas (portal)|Creación, edición y aplicación de descuestos en las tarifas del hotel.|
|F014|Detalle de reserva con confirmación o rechazo (portal)|Visualización del detalle de una reserva para que el hotel pueda confirmar o rechazar.|
|F015|Autenticación de usuarios móvil (móvil)|Sistema de login para viajeros en la aplicación móvil con validación de credenciales y gestión de sesiones.|
|F016|Busqueda de hospedaje (móvil)|El usuario puede buscar hospedajes a traves de la aplicación móvil, aplicando filtros como ubicación, fechas y amenidades.|
|F017|Gestión de reservas desde móvil (móvil)|Crear, consultar y modificar las reservas del usuario.|
|F018|Check-in con código QR (móvil)|Hacer check-in en un hospedaje a traves de un código QR o botón en la aplicación móvil.|
|F019|Notificaciones push inteligentes (móvil)|Al haber cambios en el estado de una reserva el usuario recibe notificaciones en su telefono de estos.|
|F020|Conversión automatica multi-moneda (web)|Visualizar precios en la moneda local o seleccionada en medio de una reserva.|
|F021|Visualización integrada de feedback de clientes (portal)|Visualizar las reseñas, calificaciones y comentarios de los huespedes sobre una propiedad.|
|F022|Autoescalado automatico ante incrementos subitos del trafico (arquitectura)|Funcionalidad escogida para soportar la escalabilidad del sistema.|
|F023|Mantener performance de búsqueda con crecimiento del catalogo (arquitectura)|Funcionalidad escogida para soportar la escalabilidad del sistema.|
|F024|Detección y bloqueo de fraude en tiempo real (arquitectura)|Funcionalidad escogida para soportar la seguridad del sistema.|
|F025|Control de acceso basado en roles para protección de datos (arquitectura)|Funcionalidad escogida para soportar la seguridad del sistema.|

## Escenarios
| ID | Funcionalidad | Escenario de Prueba |
|---|---|---|
| E001 | F001 - Autenticación de usuarios (web) | Registro exitoso de nuevo usuario con datos válidos (email, contraseña segura, datos personales completos) |
| E002 | F001 - Autenticación de usuarios (web) | Login exitoso con credenciales válidas y verificación de sesión activa |
| E003 | F001 - Autenticación de usuarios (web) | Rechazo de registro con email duplicado o contraseña que no cumple políticas de seguridad |
| E004 | F002 - Búsqueda de hospedajes (web) | Búsqueda exitosa filtrando por ubicación, fechas y capacidad con resultados relevantes |
| E005 | F002 - Búsqueda de hospedajes (web) | Aplicación de filtros combinados (precio, amenidades, calificación) y ordenamiento de resultados |
| E006 | F002 - Búsqueda de hospedajes (web) | Búsqueda sin resultados disponibles para criterios muy restrictivos |
| E007 | F002 - Búsqueda de hospedajes (web) | Modificación dinámica de filtros y actualización inmediata de resultados sin recargar página |
| E008 | F003 - Consulta de reservas de usuario (web) | Visualización correcta de listado de reservas futuras con información completa |
| E009 | F003 - Consulta de reservas de usuario (web) | Consulta de historial de reservas pasadas con detalles y estados finales |
| E010 | F003 - Consulta de reservas de usuario (web) | Filtrado de reservas por estado (confirmadas, canceladas, completadas) |
| E011 | F004 - Visualización de detalles de propiedad (web) | Visualización completa de información de propiedad (fotos, descripción, amenidades, ubicación) |
| E012 | F004 - Visualización de detalles de propiedad (web) | Carga correcta de galería de imágenes con navegación entre fotos |
| E013 | F004 - Visualización de detalles de propiedad (web) | Visualización de calendario de disponibilidad en tiempo real |
| E014 | F004 - Visualización de detalles de propiedad (web) | Consulta de políticas de cancelación y reglas de la propiedad |
| E015 | F005 - Carrito provisional con hold temporal (web) | Creación exitosa de hold temporal de 15 minutos sobre habitación disponible |
| E016 | F005 - Carrito provisional con hold temporal (web) | Liberación automática de inventario al expirar el tiempo de hold sin completar pago |
| E017 | F005 - Carrito provisional con hold temporal (web) | Visualización de contador regresivo durante el período de hold activo |
| E018 | F005 - Carrito provisional con hold temporal (web) | Prevención de doble reserva sobre la misma habitación durante hold activo |
| E019 | F006 - Cálculo automático de tarifa total (web) | Cálculo correcto de tarifa base multiplicada por número de noches |
| E020 | F006 - Cálculo automático de tarifa total (web) | Aplicación correcta de impuestos según legislación local |
| E021 | F006 - Cálculo automático de tarifa total (web) | Aplicación de descuentos promocionales y validación de cupones |
| E022 | F006 - Cálculo automático de tarifa total (web) | Actualización dinámica del total al modificar fechas o número de huéspedes |
| E023 | F007 - Confirmación de reserva por mail (web) | Envío exitoso de email de confirmación inmediatamente después de completar pago |
| E024 | F007 - Confirmación de reserva por mail (web) | Verificación de contenido completo del email (datos de reserva, propiedad, fechas, total pagado) |
| E025 | F007 - Confirmación de reserva por mail (web) | Inclusión de código de confirmación único y enlaces útiles en el email |
| E026 | F008 - Integración con proveedor de pagos (web) | Procesamiento exitoso de pago con tarjeta de crédito válida |
| E027 | F008 - Integración con proveedor de pagos (web) | Rechazo de transacción con tarjeta inválida o sin fondos |
| E028 | F008 - Integración con proveedor de pagos (web) | Manejo de timeout en comunicación con proveedor de pagos |
| E029 | F008 - Integración con proveedor de pagos (web) | Validación de cumplimiento PCI-DSS (no almacenamiento de datos sensibles) |
| E030 | F009 - Cancelación con reembolso automático (web) | Cancelación exitosa dentro del período permitido con reembolso del 100% |
| E031 | F009 - Cancelación con reembolso automático (web) | Aplicación correcta de penalización según política de cancelación del hotel |
| E032 | F009 - Cancelación con reembolso automático (web) | Procesamiento automático de reembolso al método de pago original |
| E033 | F009 - Cancelación con reembolso automático (web) | Rechazo de cancelación fuera del período permitido según políticas |
| E034 | F010 - Autenticación de usuarios en el portal (portal) | Login exitoso de hotel con credenciales válidas y acceso al dashboard |
| E035 | F010 - Autenticación de usuarios en el portal (portal) | Recuperación de contraseña mediante email verificado |
| E036 | F010 - Autenticación de usuarios en el portal (portal) | Validación de permisos según rol de usuario del hotel (administrador vs empleado) |
| E037 | F010 - Autenticación de usuarios en el portal (portal) | Cierre automático de sesión por inactividad prolongada |
| E038 | F011 - Dashboard ejecutivo de reservas (portal) | Visualización de métricas clave (ocupación, ingresos, reservas pendientes) en tiempo real |
| E039 | F011 - Dashboard ejecutivo de reservas (portal) | Actualización automática de datos al confirmar o rechazar reservas |
| E040 | F011 - Dashboard ejecutivo de reservas (portal) | Filtrado de información por rango de fechas personalizado |
| E041 | F012 - Reporte de ingresos por mes (portal) | Generación correcta de reporte mensual con totales y desglose por día |
| E042 | F012 - Reporte de ingresos por mes (portal) | Visualización de gráficos de tendencias de ingresos |
| E043 | F012 - Reporte de ingresos por mes (portal) | Comparación de ingresos entre diferentes períodos (mes actual vs anterior) |
| E044 | F012 - Reporte de ingresos por mes (portal) | Descarga de reporte en múltiples formatos (PDF, Excel, CSV) |
| E045 | F013 - Gestión de tarifas (portal) | Creación exitosa de nueva tarifa con precio base y condiciones |
| E046 | F013 - Gestión de tarifas (portal) | Modificación de tarifas existentes con aplicación inmediata o programada |
| E047 | F013 - Gestión de tarifas (portal) | Aplicación de descuentos por temporada o promociones especiales |
| E048 | F014 - Detalle de reserva con confirmación o rechazo (portal) | Visualización completa de detalles de reserva pendiente de confirmación |
| E049 | F014 - Detalle de reserva con confirmación o rechazo (portal) | Confirmación exitosa de reserva con notificación automática al cliente |
| E050 | F014 - Detalle de reserva con confirmación o rechazo (portal) | Rechazo de reserva con motivo y reembolso automático al cliente |
| E051 | F014 - Detalle de reserva con confirmación o rechazo (portal) | Historial de acciones sobre la reserva (quién y cuándo confirmó/rechazó) |
| E052 | F015 - Autenticación de usuarios móvil (móvil) | Login exitoso en app móvil con credenciales válidas |
| E053 | F015 - Autenticación de usuarios móvil (móvil) | Mantenimiento de sesión activa entre cierres de app |
| E054 | F015 - Autenticación de usuarios móvil (móvil) | Sincronización de sesión entre app móvil y web |
| E055 | F016 - Búsqueda de hospedaje (móvil) | Búsqueda con filtros básicos (ubicación, fechas) con resultados optimizados para móvil |
| E056 | F016 - Búsqueda de hospedaje (móvil) | Uso de geolocalización para búsqueda de hospedajes cercanos |
| E057 | F017 - Gestión de reservas desde móvil (móvil) | Creación de nueva reserva completa desde app móvil |
| E058 | F017 - Gestión de reservas desde móvil (móvil) | Consulta de reservas activas con información actualizada |
| E059 | F017 - Gestión de reservas desde móvil (móvil) | Modificación de fechas de reserva existente con recálculo de tarifa |
| E060 | F017 - Gestión de reservas desde móvil (móvil) | Cancelación de reserva desde app con confirmación inmediata |
| E061 | F018 - Check-in con código QR (móvil) | Generación exitosa de código QR único para reserva confirmada |
| E062 | F018 - Check-in con código QR (móvil) | Escaneo y validación exitosa de código QR en el establecimiento |
| E063 | F018 - Check-in con código QR (móvil) | Check-in mediante botón en app sin código QR |
| E064 | F018 - Check-in con código QR (móvil) | Rechazo de check-in con código QR expirado o ya utilizado |
| E065 | F019 - Notificaciones push inteligentes (móvil) | Recepción de notificación push al confirmar reserva |
| E066 | F019 - Notificaciones push inteligentes (móvil) | Alerta push ante cambio de estado de reserva (confirmada, cancelada) |
| E067 | F019 - Notificaciones push inteligentes (móvil) | Recordatorio push 24 horas antes del check-in |
| E068 | F019 - Notificaciones push inteligentes (móvil) | Configuración de preferencias de notificaciones por el usuario |
| E069 | F020 - Conversión automática multi-moneda (web) | Detección automática de ubicación del usuario y conversión a moneda local |
| E070 | F020 - Conversión automática multi-moneda (web) | Selección manual de moneda preferida con conversión en tiempo real |
| E071 | F020 - Conversión automática multi-moneda (web) | Actualización de tipos de cambio con frecuencia apropiada |
| E072 | F020 - Conversión automática multi-moneda (web) | Mantenimiento de moneda seleccionada durante todo el proceso de reserva |
| E073 | F021 - Visualización integrada de feedback de clientes (portal) | Visualización de todas las reseñas y calificaciones de una propiedad |
| E074 | F021 - Visualización integrada de feedback de clientes (portal) | Filtrado de comentarios por calificación o fecha |
| E075 | F021 - Visualización integrada de feedback de clientes (portal) | Cálculo correcto de calificación promedio global |
| E076 | F021 - Visualización integrada de feedback de clientes (portal) | Respuesta del hotel a comentarios de huéspedes |
| E077 | F022 - Autoescalado automático ante incrementos súbitos del tráfico (arquitectura) | Escalado automático al detectar incremento 150 TPM a 800 TPM en tráfico en 15 minutos |
| E078 | F022 - Autoescalado automático ante incrementos súbitos del tráfico (arquitectura) | Reducción de recursos cuando el tráfico regresa a niveles normales |
| E079 | F023 - Mantener performance de búsqueda con crecimiento del catálogo (arquitectura) | Tiempo de respuesta menor a 800 ms con catálogo de 30.000 propiedades |
| E080 | F023 - Mantener performance de búsqueda con crecimiento del catálogo (arquitectura) | Performance de búsqueda con filtros complejos sobre catálogo completo |
| E081 | F023 - Mantener performance de búsqueda con crecimiento del catálogo (arquitectura) | Uso efectivo de índices y caché para consultas frecuentes |
| E082 | F024 - Detección y bloqueo de fraude en tiempo real (arquitectura) | Detección de múltiples intentos de reserva con tarjetas diferentes desde misma IP|
| E083 | F024 - Detección y bloqueo de fraude en tiempo real (arquitectura) | Bloqueo automático de transacciones con patrones sospechosos |
| E084 | F025 - Control de acceso basado en roles para protección de datos (arquitectura) | Validación de permisos de acceso según rol (viajero, hotel, administrador) |
| E085 | F025 - Control de acceso basado en roles para protección de datos (arquitectura) | Bloqueo de acceso a datos de pago para roles no autorizados |
| E086 | F025 - Control de acceso basado en roles para protección de datos (arquitectura) | Auditoría de accesos a información sensible (logs de quién accede a qué) |

## Arquitectura

### Diagrama de contexto

![contexto](https://private-user-images.githubusercontent.com/178240148/546675344-852236d3-7f91-4ccc-8345-b811628d52a4.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzA1MjkyODksIm5iZiI6MTc3MDUyODk4OSwicGF0aCI6Ii8xNzgyNDAxNDgvNTQ2Njc1MzQ0LTg1MjIzNmQzLTdmOTEtNGNjYy04MzQ1LWI4MTE2MjhkNTJhNC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMjA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDIwOFQwNTM2MjlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mMWRlMDRjODA3ZDZkODk2OGRiZjExNTY3ODYyNDRjNDA0MjVkNDVhMjYzNjQ1ZWIxZjQ4ZjI0MWNkZjYwMzUwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.Ww88_JJYWaqomLGq05pHo6L4URFAZ7bgOhCWeibnox8)

[Si no puede visualizar correctamente la imagen, haga clic aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/e_herediar_uniandes_edu_co/IQCRUAoaCvLqSawKlXphQGGqAeBkkUrPGh6yEJ1M16UyGW4?e=9fT0Jg)

### Modelo de datos

![dominio](https://private-user-images.githubusercontent.com/178240148/546675295-353dcb43-eef3-4b3f-b6b6-b4c0b305b25c.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzA1MjkyODksIm5iZiI6MTc3MDUyODk4OSwicGF0aCI6Ii8xNzgyNDAxNDgvNTQ2Njc1Mjk1LTM1M2RjYjQzLWVlZjMtNGIzZi1iNmI2LWI0YzBiMzA1YjI1Yy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMjA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDIwOFQwNTM2MjlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jYTdkN2QyNjY3NDc3MTE4YWViZDJkZTM1ZjVlNjExMzc2ODRlOWJkNzAxNmUzYzBjN2ViN2FkYmJiYTBiNThkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.7MjmR9PhH9-6q2w5CjZTfqBrb_dwDPiAVfW4x0BDfTM)

[Si no puede visualizar correctamente la imagen, haga clic aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/e_herediar_uniandes_edu_co/IQA1saM1zGCRR6oEHObZ354mAWe-g6Uk2dTmUJnYuRDsBn4?e=su8rNC)

### Modelo de GUI
Por definir en semanas posteriores.

# Contexto de la estrategia de pruebas
## Objetivos
* Detectar errores tempranos sobre las funcionalidades implementadas y código de pequeñas piezas individuales, en la aplicación web, portal web y aplicación móvil de TravelHub. A través de la construcción de pruebas unitarias automatizadas con Pytest (Python/Backend) y Jest (React/Frontend Web, React Native/Frontend Movil), con un cobertura igual o superior al 70% del código, con el presupuesto otorgado y durante cada sprint.

* Simular el comportamiento real de un usuario en escenarios escogidos de las funcionalidades implementadas en la aplicación web y portal web de TravelHub, a través de pruebas de extremo a extremo automatizadas con una API de automatización (Playwright) y con una estrategia de generación de datos pseudoaleatoria, con el presupuesto otorgado y durante cada sprint, aplicando una estrategia de pruebas, para validar que el sistema se comporta como es esperado.

* Simular el comportamiento real de un usuario en escenarios escogidos de las funcionalidades implementadas en las aplicaciones móviles Android/iOS de TravelHub, a través de pruebas de extremo a extremo automatizadas con una API de automatización (Detox) y con una estrategia de generación de datos pseudoaleatoria, con el presupuesto otorgado y durante cada sprint, aplicando una estrategia de pruebas, para validar que el sistema se comporta como es esperado.

* Garantizar que la aplicación web, portal web y aplicación móvil de TravelHub cumplan con los estándares de accesibilidad WCAG 2.1 nivel AA, permitiendo que usuarios con discapacidades visuales, auditivas, motoras y cognitivas puedan completar flujos críticos (búsqueda, reserva y pago). A través de pruebas automatizadas con Axe DevTools en Playwright (Web), React Native Testing Library con queries de accesibilidad (Móvil), y validaciones manuales con lectores de pantalla (VoiceOver/TalkBack), logrando cero violaciones críticas y máximo 5 violaciones menores por página/pantalla, con el presupuesto otorgado y en el último sprint del proyecto.

* Validar que la aplicación web, portal web y aplicación móvil de TravelHub funcionen correctamente en todos los idiomas soportados (español e inglés), garantizando traducciones completas, formato adecuado de fechas, monedas y números según la configuración regional, y correcta visualización de la interfaz sin truncamiento de textos. A través de pruebas automatizadas con Jest y react-i18next para verificar completitud de traducciones, pruebas de renderizado con snapshot testing, y validación de formatos con librerías de internacionalización (Intl API), logrando 100% de cobertura de claves de traducción y cero errores de formato, con el presupuesto otorgado y en el último sprint del proyecto.

* Garantizar que la aplicación web y portal web de TravelHub cumplan con métricas de rendimiento establecidas (LCP < 2.5s, FID < 100ms, CLS < 0.1, TTFB < 600ms, Time to Interactive < 3.8s) bajo condiciones normales y de alta carga. A través de pruebas automatizadas con Lighthouse CI integrado con Playwright para métricas Core Web Vitals, con el presupuesto otorgado y en el último sprint del proyecto.

* Garantizar que la aplicación móvil de TravelHub cumpla con métricas de rendimiento establecidas (tiempo de carga de pantallas < 3s, FPS ≥ 60, uso de memoria < 200MB, tiempo de respuesta de interacciones < 100ms) bajo condiciones normales de uso. A través de pruebas automatizadas con Detox para medición de tiempos de carga y respuesta y Flashlight para análisis de FPS/CPU/memoria, con el presupuesto otorgado y en el último sprint del proyecto.

* Validar que la arquitectura de microservicios de TravelHub escale automáticamente bajo picos súbitos de demanda (de 150 a 800 TPM en 15 minutos) y mantenga rendimiento óptimo con crecimiento gradual del catálogo (de 1,200 a 2,500 propiedades, 10,000 a 30,000 SKUs). A través de pruebas automatizadas con JMeter simulando escenarios de spike testing (incremento de 150 a 800 TPM con ramp-up de 15 minutos) y capacity testing (búsquedas sobre catálogos de 10K, 20K y 30K SKUs), validando que el auto-escalamiento horizontal ocurra en menos de 3 minutos sin rechazar peticiones (tasa de error < 0.1%), que los tiempos de respuesta no se degraden (p95 < 500ms para reservas/pagos durante spike), y que las búsquedas mantengan p95 < 800ms independientemente del tamaño del catálogo, con el presupuesto otorgado y ejecutándose en el último sprint del proyecto.

* Validar que los mecanismos de seguridad de TravelHub detecten y mitiguen amenazas en tiempo real, incluyendo detección de fraude en pagos y control de acceso basado en roles (RBAC) con cumplimiento PCI-DSS, GDPR y LGPD. A través de pruebas automatizadas con  scripts personalizados en Python/JMeter simulando patrones de ataque (15 intentos de pago fraudulento en 2 minutos desde misma IP, accesos no autorizados a datos inter-regionales), y validación de respuestas del sistema de detección de anomalías, verificando que el bloqueo de IP ocurra en menos de 2 segundos desde el segundo intento sospechoso, que el rechazo RBAC sea inmediato (< 100ms), que se generen alertas automáticas, y que todos los eventos queden registrados en logs de auditoría con timestamp/usuario/IP, con el presupuesto otorgado y ejecutándose antes de cada release mayor.

## Duración de la iteración de pruebas
Se hará una iteración de pruebas dentro de cada sprint. Para los sprints 1 y 2, se asignara 1 día para construcción de artefactos de pruebas (funcionales y no funcionales), 1 día para la ejecución de pruebas, junto con un reporte de estas y 1 día para la corrección de escenarios fallidos.

Para el sprint número 3, se asignaran 2 días para la construcción de artefactos, 1 día para ejecución de pruebas, junto con un reporte de estas y 2 días para la corrección de escenarios fallidos.

## Presupuesto de pruebas

* Recursos humanos: El equipo está compuesto por cuatro ingenieros automatizadores senior, cada uno con aproximadamente 48 horas disponibles para cada iteración, los cuales cuentan con conocimiento en realización de pruebas exploratorias manuales y automatizadas, además experiencia con pruebas automatizadas de extremo a extremo con herramientas como Playwright y Cypress, estas con diferentes estrategias de generación de datos (pool de datos a-priori, pool de datos pseudo-aleatorio y aleatorio). Además cuentan con experiencia en construcción y ejecución de pruebas de estrés, capacidad, carga, picos de estrés y concurrencia con JMeter. Los cuatro ingenieros tienen experiencia con lenguajes de programación como Javascript y Python, cuentan con conocimiento en manejo de terminales UNIX y tienen certificaciones de AWS Certified Developer - Associate, además de experiencia trabajando bajo metodologías ágiles.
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
|Detectar errores tempranos sobre las funcionalidades implementadas y código de pequeñas piezas individuales, en la aplicación web, portal web y aplicación móvil de TravelHub. A través de la construcción de pruebas unitarias automatizadas con Pytest (Python/Backend) y Jest (React/Frontend Web, React Native/Frontend Movil), con un cobertura igual o superior al 70% del código, con el presupuesto otorgado y durante cada sprint.|Funcionales|Unidad|APIs de automatización (Pytest y Jest)|
|Simular el comportamiento real de un usuario en escenarios escogidos de las funcionalidades implementadas en la aplicación web y portal web de TravelHub, a través de pruebas de extremo a extremo automatizadas con una API de automatización (Playwright) y con una estrategia de generación de datos pseudoaleatoria, con el presupuesto otorgado y durante cada sprint, aplicando una estrategia de pruebas, para validar que el sistema se comporta como es esperado.|Funcionales|Sistema|APIs de automatización (Playwright)|
| Simular el comportamiento real de un usuario en escenarios escogidos de las funcionalidades implementadas en las aplicaciones móviles Android/iOS de TravelHub, a través de pruebas de extremo a extremo automatizadas con una API de automatización (Detox) y con una estrategia de generación de datos pseudoaleatoria, con el presupuesto otorgado y durante cada sprint, aplicando una estrategia de pruebas, para validar que el sistema se comporta como es esperado.|Funcionales|Sistema|APIs de Automatización (Detox)|
|Garantizar que la aplicación web, portal web y aplicación móvil de TravelHub cumplan con los estándares de accesibilidad WCAG 2.1 nivel AA, permitiendo que usuarios con discapacidades visuales, auditivas, motoras y cognitivas puedan completar flujos críticos (búsqueda, reserva y pago). A través de pruebas automatizadas con Axe DevTools en Playwright (Web), React Native Testing Library con queries de accesibilidad (Móvil), y validaciones manuales con lectores de pantalla (VoiceOver/TalkBack), logrando cero violaciones críticas y máximo 5 violaciones menores por página/pantalla, con el presupuesto otorgado y en el último sprint del proyecto.|Funcionales|Sistema|Manual y APIs de Automatización (Axe DevTools,Playwright)|
|Validar que la aplicación web, portal web y aplicación móvil de TravelHub funcionen correctamente en todos los idiomas soportados (español e inglés), garantizando traducciones completas, formato adecuado de fechas, monedas y números según la configuración regional, y correcta visualización de la interfaz sin truncamiento de textos. A través de pruebas automatizadas con Jest y react-i18next para verificar completitud de traducciones, pruebas de renderizado con snapshot testing, y validación de formatos con librerías de internacionalización (Intl API), logrando 100% de cobertura de claves de traducción y cero errores de formato, con el presupuesto otorgado y en el último sprint del proyecto.|Funcionales|Sistema|APIs de automatización (Jest)|
|Garantizar que la aplicación web y portal web de TravelHub cumplan con métricas de rendimiento establecidas (LCP < 2.5s, FID < 100ms, CLS < 0.1, TTFB < 600ms, Time to Interactive < 3.8s) bajo condiciones normales y de alta carga. A través de pruebas automatizadas con Lighthouse CI integrado con Playwright para métricas Core Web Vitals, con el presupuesto otorgado y en el último sprint del proyecto.|No funcionales|Sistema|APIs de Automatización (Lighthouse, Playwright)|
|Garantizar que la aplicación móvil de TravelHub cumpla con métricas de rendimiento establecidas (tiempo de carga de pantallas < 3s, FPS ≥ 60, uso de memoria < 200MB, tiempo de respuesta de interacciones < 100ms) bajo condiciones normales de uso. A través de pruebas automatizadas con Detox para medición de tiempos de carga y respuesta y Flashlight para análisis de FPS/CPU/memoria, con el presupuesto otorgado y en el último sprint del proyecto.|No funcionales|Sistema|APIs de Automatización (Detox, Flashlight)|
|Validar que la arquitectura de microservicios de TravelHub escale automáticamente bajo picos súbitos de demanda (de 150 a 800 TPM en 15 minutos) y mantenga rendimiento óptimo con crecimiento gradual del catálogo (de 1,200 a 2,500 propiedades, 10,000 a 30,000 SKUs). A través de pruebas automatizadas con JMeter simulando escenarios de spike testing (incremento de 150 a 800 TPM con ramp-up de 15 minutos) y capacity testing (búsquedas sobre catálogos de 10K, 20K y 30K SKUs), validando que el auto-escalamiento horizontal ocurra en menos de 3 minutos sin rechazar peticiones (tasa de error < 0.1%), que los tiempos de respuesta no se degraden (p95 < 500ms para reservas/pagos durante spike), y que las búsquedas mantengan p95 < 800ms independientemente del tamaño del catálogo, con el presupuesto otorgado y ejecutándose en el último sprint del proyecto.|No funcionales|Sistema|APIs de Automatización (JMeter)|
|Validar que los mecanismos de seguridad de TravelHub detecten y mitiguen amenazas en tiempo real, incluyendo detección de fraude en pagos y control de acceso basado en roles (RBAC) con cumplimiento PCI-DSS, GDPR y LGPD. A través de pruebas automatizadas con  scripts personalizados en Python/JMeter simulando patrones de ataque (15 intentos de pago fraudulento en 2 minutos desde misma IP, accesos no autorizados a datos inter-regionales), y validación de respuestas del sistema de detección de anomalías, verificando que el bloqueo de IP ocurra en menos de 2 segundos desde el segundo intento sospechoso, que el rechazo RBAC sea inmediato (< 100ms), que se generen alertas automáticas, y que todos los eventos queden registrados en logs de auditoría con timestamp/usuario/IP, con el presupuesto otorgado y ejecutándose antes de cada release mayor.|No funcionales|Sistema|Manual y APIs de Automatización (JMeter)|

## Distribución del esfuerzo
Para ver con mayor detalle puede dirigerse a este [enlace](https://uniandes-my.sharepoint.com/:x:/g/personal/cd_suarez_uniandes_edu_co/IQCOyrixkaTYQ6fCkhv4ulJ1AaPBrZzAexxUmQAbFZv6DCc?e=S3hQ0T).

<img width="1084" height="752" alt="Screenshot 2026-02-06 at 11 22 00 AM" src="https://github.com/user-attachments/assets/57eb06dd-557f-4e19-a46e-6d8256688ea1" />


