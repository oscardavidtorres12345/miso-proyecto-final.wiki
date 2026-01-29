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

## Arquitectura

## Diagrama de contexto

## Modelo de datos

## Modelo de GUI

# Contexto de la estrategia de pruebas
## Objetivos

## Duración de la iteración de pruebas

## Presupuesto de pruebas

* Recursos humanos:

* Recursos computacionales:

## TNT (Tecnicas, niveles y tipos) de pruebas

|Objetivo|Tipo|Nivel|Técnica|
|---|---|---|---|
|-|-|-|-|

## Distribución del esfuerzo

