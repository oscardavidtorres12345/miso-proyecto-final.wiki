# Modelo de concurrencia

|Proyecto|ID|Versión|Vista|Modelo|
|---|---|---|---|---|
|TravelHub|VF-001| 1.0 | Secuencia | Concurrencia |

# Escalabilidad
![Vista de secuencia - Escalabilidad](https://private-user-images.githubusercontent.com/178240148/548981898-9fe4ad81-258c-44f9-87d2-a256ed298b47.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzA5MTg1ODcsIm5iZiI6MTc3MDkxODI4NywicGF0aCI6Ii8xNzgyNDAxNDgvNTQ4OTgxODk4LTlmZTRhZDgxLTI1OGMtNDRmOS04N2QyLWEyNTZlZDI5OGI0Ny5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMjEyJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDIxMlQxNzQ0NDdaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wMjIwZThkZGViNTUxZmFlNTY1YmU5YmJmOWVkNGU1MDk0MGRhNTMyZjc0MzNkNGE4ZTI2NzNiMjE2YjUxMjRhJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.aQKB8mH-7Bn0nNAdfYqqPX-3NwSP3oDWx_vyimuAEbM)

# Seguridad
![Vista de secuencia - Seguridad](https://private-user-images.githubusercontent.com/178240148/548982092-2e32c589-0dd1-4f45-bd82-82738f8f7c25.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzA5MTg2ODgsIm5iZiI6MTc3MDkxODM4OCwicGF0aCI6Ii8xNzgyNDAxNDgvNTQ4OTgyMDkyLTJlMzJjNTg5LTBkZDEtNGY0NS1iZDgyLTgyNzM4ZjhmN2MyNS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMjEyJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDIxMlQxNzQ2MjhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02ZDM0YTQ3NWZjM2EyMjg0MTVkYjU5MmM5Yjc3M2ZhZTA4YTNkNWY3YWM1NTQzMzZlMGFlZjZkYTVmNDM4YmVlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.zSsOm_zZyG8oyScu69Ck4sA6EhRbJUarSIe-M3qPunY)


## Tácticas para favorecer la **escalabilidad**
* Gestión de recursos

## Tácticas para favorecer la **seguridad**
* Detección de ataques (intrusión)
* Reacción de ataques (revocar accesos)

## Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo
Razonamiento para el Escenario de Escalabilidad (EC001)
Orquestación de Escalado Horizontal Automático (HPA) ante picos de demanda.

Para cumplir con el atributo de calidad de Escalabilidad y garantizar tiempos de respuesta bajo 800ms durante campañas de marketing (800 TPM), hemos diseñado una estrategia de Escalado Horizontal Reactivo basada en métricas soportado por un patrón de diseño de microservicios.

Desacoplamiento de la Monitorización: A diferencia de un escalado manual o predictivo, el sistema utiliza un sistema de logs o cloudwatch que recolecta datos de telemetría (CPU, Memoria, Request Count) de forma asíncrona. Esto permite que la decisión de escalar se base en el estado real de la infraestructura en tiempo real.

Elasticidad Automatizada (K8s HPA): El diagrama modela el uso del Horizontal Pod Autoscaler (HPA) de Kubernetes. La decisión arquitectónica clave aquí es aumentar el número de réplicas (Pods) en lugar de los recursos de una sola máquina (Escalado Vertical). Esto minimiza el tiempo de aprovisionamiento (segundos vs minutos) y elimina puntos únicos de fallo.

Balanceo de Carga Dinámico: Al levantar nuevas instancias en paralelo (par), el Load Balancer detecta automáticamente los nuevos endpoints saludables (Health Checks) y redistribuye el tráfico. Esto asegura que ningún nodo se sature, manteniendo la disponibilidad del 99.95% exigida, incluso durante la fase de transición.

Razonamiento para el Escenario de Seguridad (EC003)
Detección y Mitigación de Fraude en Tiempo Real mediante Análisis de Velocidad.

Para satisfacer el requisito de Seguridad y prevención de fraude sin degradar la experiencia de usuario (latencia añadida < 2s), hemos implementado un patrón de RBAC (Role Based Access Control).

Centralización del Estado del rol (Fraud Engine / Redis): En una arquitectura de microservicios, las peticiones del atacante pueden llegar a diferentes instancias del Payment Service. Para detectar el patrón "15 intentos en 2 minutos", es arquitectónicamente necesario un almacén de datos en memoria de alta velocidad (Redis) que actúe como "verdad única" de los contadores de intentos por IP.

Procesamiento Paralelo: El diagrama muestra cómo las validaciones de seguridad ocurren en paralelo al flujo de la transacción. El sistema no espera a que el pago falle en el banco para marcarlo como sospechoso; analiza la velocidad de las peticiones entrantes antes de procesar la transacción.

Sistema de reacción: Una vez confirmado el fraude, la arquitectura aplica el principio de repudiación. La decisión de bloqueo se propaga al API Gateway, deteniendo futuros ataques en la entrada de la red (Capa 7), protegiendo así los recursos internos de procesamiento y almacenamiento de una carga maliciosa innecesaria.

