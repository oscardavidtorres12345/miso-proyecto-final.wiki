## Experimento x

| Titulo del experimento  |   |
|---|---|
| Proposito del experimento  |   |
| Resultados esperados |   |
| Recursos requeridos  |   |
| Elementos de arquitectura involucrados |   |
| Esfuerzo estimado |   |

## Hipótesis de diseño

|<!-- --> |<!-- --> |
|---|---|
| Punto de sensibilidad |  |
| Historia de arquitectura asociada |  |
| Nivel de incertidumbre |  |

## Estilos de arquitectura asociados al experimento
| <!-- --> | <!-- --> |
|---|---|
| Estilo |  |
| Atributos que favorece |  |
| Atributos que desfavorece |  |

## Tácticas de arquitectura asociados al experimento
| Táctica | Descripción |
|---|---|
| Tactica x | ... |
| ... | ... |
| ... | ... |

## Componentes involucrados en el experimento
| Componente | Propósito y comportamiento esperado | Tecnología asociada |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

## Conectores asociados en el experimento
| Conector | Comportamiento deseado en el experimento | Tecnología asociada |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

## Tecnologías asociadas al experimento
| Tecnologia | Justificación |
|---|---|
| Lenguajes de programación |  |
| Plataformas de despliegue |  |
| Bases de datos |  |
| Herramienta de análisis |  |
| Librerías |  |
| Frameworks de desarrollo |  |

## Distribución de actividades
| Integrante | Tareas a realizar | Esfuerzo estimado |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |


## Experimento: Seguridad (validación de bloqueo de fraude por velocidad)

| Titulo del experimento  |Detección y propagación de bloqueo de IP en tiempo real|
|---|---|
| Proposito del experimento  |Validar que el mecanismo de fraude identifica un patrón de 15 intentos en 2 minutos y propaga el bloqueo al API Gateway en menos de 2s, operando de forma independiente al Payment Service.|
| Resultados esperados |- Registro de intentos en Redis con TTL. -El Fraud Engine emite una orden de bloqueo al alcanzar el umbral. - El API Gateway rechaza la petición 16 antes de tocar cualquier microservicio.|
| Recursos requeridos  |Clúster K8s, Redis, JMeter, Logs|
| Elementos de arquitectura involucrados |API Gateway, Payment Service, Mecanismo de fraude, Redis.|
| Esfuerzo estimado |3 días de desarrollo y pruebas.|

## Hipótesis de diseño

|<!-- --> |<!-- --> |
|---|---|
| Punto de sensibilidad |Si el mecanismo de fraude no identifica el 100% de los intentos de pago que superan el umbral (15 intentos/2 min), o si la propagación de la "blacklist" al API Gateway tarda más de 2 segundos, significaría que el diseño de la arquitectura es erróneo y no cumple con la medida de respuesta de seguridad y cumplimiento.|
| Historia de arquitectura asociada |HU024: Detección y bloqueo de fraude en tiempo real - Como responsable de seguridad y cumplimiento, cuando un atacante intenta realizar 15 pagos en 2 minutos desde la misma IP con diferentes tarjetas, dado que el sistema de detección de anomalías opera normalmente, quiero que el sistema detecte el patrón anómalo, bloquee temporalmente la IP, registre el evento y genere alerta al equipo de seguridad, para proteger a la empresa de pérdidas por fraude y mantener cumplimiento PCI-DSS, esto debe suceder en menos de 2 segundos desde el segundo intento sospechoso.|
| Nivel de incertidumbre |Medio-Alto. La incertidumbre radica en la latencia de red inter-servicios y en la posibilidad de condiciones de carrera (race conditions) en Redis que permitan "falsos negativos" durante ráfagas de peticiones simultáneas.|

## Estilos de arquitectura asociados al experimento
| <!-- --> | <!-- --> |
|---|---|
| Estilo |Microservicios con Estado Centralizado (Redis)|
| Atributos que favorece |Seguridad, Escalabilidad, Disponibilidad.|
| Atributos que desfavorece |Complejidad de infraestructura, Consistencia fuerte.|

## Tácticas de arquitectura asociados al experimento
| Táctica | Descripción |
|---|---|
| Detección de anomalías (audit e intrusión) | Uso de mecanismo de fraude para comparar el tráfico entrante contra redis y umbrales (15/2min). |
| Reacción de ataques (repudiación) | Implementación de bloqueos de acceso por IP en el punto de entrada.|

## Componentes involucrados en el experimento
| Componente | Propósito y comportamiento esperado | Tecnología asociada |
|---|---|---|
|API Gateway|Actuar como mecanismo de ingreso y bloquear IPs en la lista negra.|Nginx Ingress|
|Payment Service|Procesar pagos y reportar metadatos de la transacción al mecanismo de fraude.|Python(FastAPI)  |
|Mecanismo de fraude|Analizar la frecuencia de peticiones y decidir el bloqueo|Python(FastAPI)|
|Redis|Almacenar contadores de intentos por IP con TTL (Time to Live) de 2 minutos.|Redis (In-memory DB)|

## Conectores asociados en el experimento
| Conector | Comportamiento deseado en el experimento | Tecnología asociada |
|---|---|---|
|REST|Comunicación síncrona entre API Gateway y Payment Service.|HTTP|
|Pub/Sub (Async)|El mecanismo de fraude notifica el bloqueo al Gateway de forma asíncrona para no penalizar el flujo principal.|Redis Pub/Sub|

## Tecnologías asociadas al experimento
| Tecnologia | Justificación |
|---|---|
| Lenguajes de programación |Python 3.11+|
| Plataformas de despliegue |Ambiente local para experimentación - de ser necesario infraestructura cloud con AWS|
| Bases de datos |Redis|
| Herramienta de análisis |Jmeter para simulación de ataque|
| Librerías |Marshmallow para validación de entrada|
| Frameworks de desarrollo |FastAPI por su soporte nativo de asyncio para manejar múltiples peticiones|

## Distribución de actividades
| Integrante | Tareas a realizar | Esfuerzo estimado |
|---|---|---|
| Esteban Heredia  |Implementar el microservicio de Payment en FastAPI. Desarrollar la lógica de comunicación asíncrona y el uso de operaciones atómicas en Redis| 6 horas |
| Oscar Torres  |Implementar el mecanismo de fraude en FastAPI. Desarrollar la lógica de comunicación asíncrona y el uso de operaciones atómicas en Redis| 6 horas |
| Daniela Suárez |Diseñar el plan de pruebas en JMeter. Configurar ráfagas de 20+ peticiones simultáneas para validar que el bloqueo ocurra exactamente en el intento 16 y medir que el tiempo de respuesta sea < 2s.| 6 horas |
| Angie Roa | Configuración de entorno de pruebas, con Nginx - Scaffold para generación de servicios | 4 horas |
| Todos | Pruebas para validación de experimento | 6 horas |
