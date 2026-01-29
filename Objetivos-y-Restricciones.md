## 🎯 Objetivos de Negocio

### Objetivo 1: Incrementar Ingresos Anuales en 25% Durante los Próximos 3 Años
Incrementar ingresos anuales en 25% durante los próximos 3 años, reduciendo costos operativos en un 15% a través de automatización y eficiencia. La proyección contempla crecer desde los $51.6M actuales hasta $64.5M en el año 1, $80.6M en el año 2, y alcanzar $100.7M en el año 3. Este crecimiento debe ser sostenido y acompañado de una reducción del 15% en los costos operativos mediante la automatización de procesos manuales que actualmente consumen recursos significativos del equipo.

### Objetivo 2: Reducir Abandonos de Carrito del 25-30% Actual al 8-10%
Reducir abandonos de carrito del 25-30% actual al 8-10%, mejorando experiencia de usuario y aumentando conversión. Actualmente, TravelHub está perdiendo aproximadamente USD $300,000 anuales debido a que los usuarios abandonan el proceso de reserva, principalmente por tiempos de respuesta lentos de 3-5 segundos en búsquedas y 6-8 segundos en carga de historial. El objetivo es alcanzar tasas de abandono comparables con la competencia (Booking, Airbnb) que operan en el rango del 8-10%, recuperando así una porción significativa de los ingresos actualmente perdidos y mejorando la satisfacción del cliente.

### Objetivo 3: Alcanzar Cumplimiento PCI-DSS 3.2.1, GDPR y Normativas Locales Dentro de 12 Meses
Alcanzar cumplimiento PCI-DSS 3.2.1, GDPR y normativas locales en cada país dentro de 12 meses. TravelHub actualmente no cumple completamente con los estándares de seguridad PCI-DSS 3.2.1 para manejo de datos de tarjetas de crédito, ni con las regulaciones GDPR en Europa y LGPD en Brasil. Esta situación representa un riesgo legal y reputacional muy alto para la empresa. El objetivo incluye reducir las pérdidas anuales por fraude de USD $180,000 a niveles aceptables, disminuir las falsas declinaciones de transacciones del 12% actual a menos del 5%, e implementar todos los controles de seguridad y auditoría requeridos por las regulaciones internacionales en los 6 países donde opera TravelHub.

## 🚧 Restricciones de Negocio

### Restricción 1: Equipo Máximo de 4 Personas y Plazo de 16 Semanas
El proyecto debe ser ejecutado por un equipo máximo de 4 personas distribuidas en dos fases: 4 personas para arquitectura durante 8 semanas y 4 personas para desarrollo durante 8 semanas adicionales, totalizando 16 semanas para la demostración de concepto que abarca tanto el Proyecto I (MISW-4501) como el Proyecto II (MISW-4502). Esta restricción limita significativamente el alcance de lo que puede ser desarrollado e implica una priorización muy cuidadosa de las funcionalidades a incluir en el MVP.

### Restricción 2: Presupuesto Limitado para Evaluación de Viabilidad Técnica
El proyecto cuenta con un presupuesto limitado ya que debe evaluarse la viabilidad técnica antes de realizar una gran inversión. La demostración en la semana 16 es crítica para la aprobación de inversión de riesgo por parte de la Directora General María González. Esto significa que el proyecto opera bajo un modelo de "prueba de concepto" donde se debe demostrar valor y viabilidad con recursos mínimos antes de obtener financiamiento completo para la implementación total de la solución.

### Restricción 3: Sistema Actual Debe Seguir Operando Durante la Transformación
El sistema actual debe seguir operando durante toda la transformación, requiriendo una estrategia de migración gradual. TravelHub no puede detener operaciones mientras se construye la nueva plataforma, ya que esto significaría pérdidas diarias de aproximadamente USD $143,000 (considerando ingresos mensuales de $4.3M). Cualquier estrategia de despliegue debe contemplar convivencia entre sistemas antiguo y nuevo, migración por fases, y cero downtime en servicios críticos que afecten las operaciones comerciales en curso.

## 🔧 Restricciones de Tecnología

### Restricción 1: Stack Tecnológico Definido para Backend y Frontend
El desarrollo debe utilizar el stack tecnológico acordado por el equipo: Python 3.11+ con FastAPI, SQLAlchemy y PostgreSQL para el backend; React 18+ con Redux Toolkit y Material-UI para el frontend web; y React Native con Redux Toolkit para las aplicaciones móviles. Esta decisión limita las opciones de tecnología disponibles pero garantiza que el equipo pueda trabajar con herramientas que conoce y domina, maximizando la productividad dentro del plazo de 16 semanas establecido.

### Restricción 2: Solución Debe Ser Cloud-Agnostic
La solución debe ser cloud-agnostic, es decir, portable entre diferentes proveedores de nube. Actualmente TravelHub opera en AWS (región us-east-1), pero la arquitectura no debe estar acoplada a servicios propietarios específicos de AWS que impidan migrar a otros proveedores como Google Cloud o Azure en el futuro. Esta restricción requiere el uso de servicios estándar, contenedores Docker, orquestación con Kubernetes, y abstracción de servicios cloud mediante interfaces que permitan cambiar de proveedor sin refactorización completa del sistema.

### Restricción 3: Uso de Tecnologías Open-Source para Minimizar Costos de Licenciamiento
El proyecto debe priorizar el uso de tecnologías open-source para minimizar costos de licenciamiento, dado el presupuesto limitado para la fase de demostración de concepto. Esto incluye PostgreSQL como base de datos, Redis para caché, Apache Kafka para mensajería, y herramientas de observabilidad como Prometheus, Grafana y ELK Stack. No hay presupuesto disponible para licencias comerciales de software empresarial o para consultoría externa especializada, por lo que todas las decisiones tecnológicas deben considerar alternativas de código abierto con comunidades activas y documentación robusta.