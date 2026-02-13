# Modelo de concurrencia

|Proyecto|ID|Versión|Vista|Modelo|
|---|---|---|---|---|
|TravelHub|VC-001| 1.0 | Secuencia | Concurrencia |

# Escalabilidad
<img alt="Escalabildad - Gestion de recursos" src="https://github.com/user-attachments/assets/8e53876a-df0e-44fa-887f-d9dff9586f60" />

Si no se visualiza correctamente la imagen, puede verla [aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/e_herediar_uniandes_edu_co/IQDkH-kSU06RTJ42sR1mv958AQd1Tb2IQ70Ffn248p6qWgE?e=InGNS8)

# Seguridad
<img alt="Seguridad - Detección de ataques - Reacción de ataques" src="https://github.com/user-attachments/assets/07b89189-05ce-4dab-9eee-686b740390b8" />

Si no se visualiza correctamente la imagen, puede verla [aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/e_herediar_uniandes_edu_co/IQDBzOizvCe-RJXrCn1MQTegAVULtNEYzLZsz5PAhUNEgrQ?e=yPol81)

## Tácticas para favorecer la **escalabilidad**
* Gestión de recursos

## Tácticas para favorecer la **seguridad**
* Detección de ataques (intrusión)
* Detección de ataques (audit)
* Reacción de ataques (revocar accesos)

## Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo
Razonamiento para el Escenario de Escalabilidad (HU022)
Orquestación de Escalado Horizontal Automático (HPA) ante picos de demanda.

Para cumplir con el atributo de calidad de Escalabilidad y garantizar tiempos de respuesta bajo 800ms durante campañas de marketing (800 TPM), hemos diseñado una estrategia de Escalado Horizontal Reactivo basada en métricas soportado por un patrón de diseño de microservicios.

Desacoplamiento de la Monitorización: A diferencia de un escalado manual o predictivo, el sistema utiliza un sistema de logs o cloudwatch que recolecta datos de telemetría (CPU, Memoria, Request Count) de forma asíncrona. Esto permite que la decisión de escalar se base en el estado real de la infraestructura en tiempo real.

Elasticidad Automatizada (K8s HPA): El diagrama modela el uso del Horizontal Pod Autoscaler (HPA) de Kubernetes. La decisión arquitectónica clave aquí es aumentar el número de réplicas (Pods) en lugar de los recursos de una sola máquina (Escalado Vertical). Esto minimiza el tiempo de aprovisionamiento (segundos vs minutos) y elimina puntos únicos de fallo.

Balanceo de Carga Dinámico: Al levantar nuevas instancias en paralelo (par), el Load Balancer detecta automáticamente los nuevos endpoints saludables (Health Checks) y redistribuye el tráfico. Esto asegura que ningún nodo se sature, manteniendo la disponibilidad del 99.95% exigida, incluso durante la fase de transición.

Razonamiento para el Escenario de Seguridad (HU024)
Detección y Mitigación de Fraude en Tiempo Real mediante Análisis de Velocidad.

Para satisfacer el requisito de Seguridad y prevención de fraude sin degradar la experiencia de usuario (latencia añadida < 2s), hemos implementado un patrón de RBAC (Role Based Access Control).

Centralización del Estado del rol (Fraud Engine / Redis): En una arquitectura de microservicios, las peticiones del atacante pueden llegar a diferentes instancias del Payment Service. Para detectar el patrón "15 intentos en 2 minutos", es arquitectónicamente necesario un almacén de datos en memoria de alta velocidad (Redis) que actúe como "verdad única" de los contadores de intentos por IP.

Procesamiento Paralelo: El diagrama muestra cómo las validaciones de seguridad ocurren en paralelo al flujo de la transacción. El sistema no espera a que el pago falle en el banco para marcarlo como sospechoso; analiza la velocidad de las peticiones entrantes antes de procesar la transacción.

Sistema de reacción: Una vez confirmado el fraude, la arquitectura aplica el principio de repudiación. La decisión de bloqueo se propaga al API Gateway, deteniendo futuros ataques en la entrada de la red (Capa 7), protegiendo así los recursos internos de procesamiento y almacenamiento de una carga maliciosa innecesaria.

