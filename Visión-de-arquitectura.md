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

**Sprint 1: Core Services (Identity & Catalog)**
* Implementar Identity Service (JWT, Roles) para seguridad.
* Implementar Catalog Service + Base de datos de Lectura (Elastic/Mongo).

**Sprint 2: Transactional Core (Inventory & Booking)**
* Implementar Inventory Service (Lógica de cupos).
* Implementar Booking Service (Máquina de estados de reserva y Carrito).

**Sprint 3: Pagos y Eventos**
* Implementar Payment Service (Integración Mock de Stripe/PayPal).
* Configurar el Message Broker para comunicación asíncrona.

**Frontends (Web & Mobile)**

* Ensamblar las UI con los endpoints del API Gateway.
* Implementar el flujo de "Checkout" y "Mis Reservas".

**Pruebas de Carga y Resiliencia**
* Simular caída de una región (Chaos Engineering básico).
* Verificar que el RTO < 15 min se cumpla.

**Sprint 4: Estabilización y Demo Final**
* Congelación de código.
* Preparación demostración final a stakeholders 

**Capacidad Operativa del Equipo**
Para la ejecución de la Fase 2, se cuenta con un equipo de 4 ingenieros con una dedicación parcial distribuida para maximizar la coincidencia en sesiones de integración.

Disponibilidad Individual: 24 horas/semana (20 horas L-V + 4 horas Sábados).

Capacidad del Equipo: 96 horas-hombre semanales.

Presupuesto Total de Esfuerzo (Fase 2): 768 horas-hombre (8 semanas).

El uso de las horas de los sábados se reservará estratégicamente para actividades de integración de sistema y resolución de deuda técnica, minimizando bloqueos durante la semana laboral.

# Modelo de contexto
![Modelo de Contexto](https://private-user-images.githubusercontent.com/178240148/543141172-f60af4da-b121-43fb-89e7-7a5991b77109.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Njk4MTkyMTIsIm5iZiI6MTc2OTgxODkxMiwicGF0aCI6Ii8xNzgyNDAxNDgvNTQzMTQxMTcyLWY2MGFmNGRhLWIxMjEtNDNmYi04OWU3LTdhNTk5MWI3NzEwOS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMTMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDEzMVQwMDIxNTJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iNmM0NmY2M2RlY2Q5YjY4ZmFjMTUwZGI5MjRlOWVmMTYwYWE3MTQ0NDBiMTFlNTkxZjhiMDkyYjIyOTE1M2E2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.lXoNiTwjqRUIMWeD_W6ogwcWp9SVfZE6qKOzlNy-qaw)

[Si no puede visualizar correctamente la imagen, haga clic aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/e_herediar_uniandes_edu_co/IQCRUAoaCvLqSawKlXphQGGqAeBkkUrPGh6yEJ1M16UyGW4?e=Zprgxo)

# Modelo de dominio
![Modelo de Dominio](https://private-user-images.githubusercontent.com/178240148/543141405-08f27e92-0176-4386-9817-775f28165915.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Njk4MTk0OTQsIm5iZiI6MTc2OTgxOTE5NCwicGF0aCI6Ii8xNzgyNDAxNDgvNTQzMTQxNDA1LTA4ZjI3ZTkyLTAxNzYtNDM4Ni05ODE3LTc3NWYyODE2NTkxNS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMTMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDEzMVQwMDI2MzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iYzY2NTE2MDg0NDI1NzljNTgxNDg0OTkwYmE2YTFkZmMzNzcwMTRhZWViNzhkMjlkYzgwM2QwMDdkZjFmNmUzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.yuNriZ0Bo54_vPINks-g2rP0XSk9N-ioDvfRHdwDC7E)

[Si no puede visualizar correctamente la imagen, haga clic aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/e_herediar_uniandes_edu_co/IQA1saM1zGCRR6oEHObZ354mAWe-g6Uk2dTmUJnYuRDsBn4?e=su8rNC)

# Modelo de componentes
![Modelo de Componentes](https://private-user-images.githubusercontent.com/178240148/543142039-7b87b412-808e-4bcd-9eb4-225eb30484ee.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Njk4MTk0OTQsIm5iZiI6MTc2OTgxOTE5NCwicGF0aCI6Ii8xNzgyNDAxNDgvNTQzMTQyMDM5LTdiODdiNDEyLTgwOGUtNGJjZC05ZWI0LTIyNWViMzA0ODRlZS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMTMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDEzMVQwMDI2MzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0yYTNkZTZjNjZjMTIzZmZhZDE1N2E2OTUyY2Y0YjY2M2QzNmE3Y2Q4Njk2ZDc4Y2I3MDMxNzkyNDQxODRjOTMwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.r0cqiRW8KP8MIxbIuuAKAQeMOZh_FSAZ4KJftAktQ54)

[Si no puede visualizar correctamente la imagen, haga clic aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/e_herediar_uniandes_edu_co/IQCmGPABJeaUSrX70vakrZv3ARaJNN83odMf5egurp6WcAc?e=DlixBe)

# Modelo de despliegue
![Modelo de Despliegue](https://private-user-images.githubusercontent.com/178240148/543142900-0ec4210a-20bd-4c20-8ab6-741756620e19.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Njk4MTk0OTQsIm5iZiI6MTc2OTgxOTE5NCwicGF0aCI6Ii8xNzgyNDAxNDgvNTQzMTQyOTAwLTBlYzQyMTBhLTIwYmQtNGMyMC04YWI2LTc0MTc1NjYyMGUxOS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMTMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDEzMVQwMDI2MzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00ZTdjOGVjNzg3ZGM5NjZmOWI0NmJmMjQ4OWU0MTc2NDQ4NjhjZWYwYjA1MDhlMjNlZjU5MmY2ZTAxNzZlYWQ3JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.HUxlY3Tg9Nk4Bzt5XmhaCVDwxWjrwmoS5g3UFoFTK8Y)

[Si no puede visualizar correctamente la imagen, haga clic aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/e_herediar_uniandes_edu_co/IQBUO-w3L2ALTrFDruOTVXJUAawy5BAPoLs7lM2KNLvoM0U?e=xIceX8)