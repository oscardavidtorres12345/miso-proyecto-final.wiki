# Experimento 1: Seguridad

## Detección y propagación de bloqueo de IP en tiempo real

### 1.1 Objetivo del experimento

Validar que el mecanismo de fraude:

*  Detecta **15 intentos de pago en 2 minutos desde la misma IP**.
*  Emite orden de bloqueo.
*  Propaga la blacklist al API Gateway en **menos de 2 segundos**.
*  Rechaza la petición 16 **antes de tocar el Payment Service**.

------------------------------------------------------------------------

### 1.2 Arquitectura evaluada

**Estilo:** Microservicios con estado centralizado (Redis)\
**Tácticas aplicadas:**

* Detección de anomalías mediante contadores en Redis.
* Reacción a ataque mediante bloqueo en el punto de entrada (API Gateway).
* Comunicación asíncrona vía Redis Pub/Sub.

**Componentes involucrados:**
|Componente|Rol|
|-------|-------|
|API Gateway (Nginx Ingress)|Punto de entrada y bloqueo|
|Payment Service (FastAPI)|Procesamiento de pagos|
|Fraud Engine (FastAPI)|Detección de patrón anómalo|
|Redis|Contador por IP con TTL 120s|

------------------------------------------------------------------------

### 1.3 Resultados observados

Durante las pruebas de carga se validó:

* Capacidad de procesamiento concurrente sin errores.
* Comunicación entre servicios estable.
* Infraestructura K8s operando correctamente bajo ráfagas.


El diseño soporta el flujo completo Payment → Fraud Engine → Redis →
Gateway.

------------------------------------------------------------------------

### 1.4 Validación técnica alcanzada

Se confirma:

* Redis permite almacenamiento de contadores con TTL.
* La arquitectura desacopla el bloqueo del flujo principal mediante Pub/Sub.
* El gateway se mantiene como único punto de ingreso, lo cual permite aplicar tácticas de seguridad en el borde.

------------------------------------------------------------------------

### 1.5 Trabajo complementario a realizar


* Captura de evidencia Redis:
  *   Verificación de contador por IP.
  *   TTL ≈ 120 segundos.
  *   Confirmación de uso de operaciones atómicas (`INCR + EXPIRE`).

*  Evidencia de propagación:
  *   Medición exacta de timestamps.
  *   Validación de latencia \< 2 segundos.

*  Validación de intento 16:
  *   Evidencia en logs del rechazo en gateway.
  *   Confirmación de que no existe traza del Payment Service.

*  Reporte de JMeter:
   *   Configuración exacta de ráfaga.
   *   Confirmación del umbral exacto de activación.



------------------------------------------------------------------------

### 1.6 Conclusión experimento de seguridad

La arquitectura implementada es coherente con la táctica de detección de
intrusión y reacción en el borde.

Se programan pruebas instrumentadas para registrar formalmente la
latencia de propagación (\<2s).

------------------------------------------------------------------------

# Experimento 2: Escalabilidad

## Elasticidad y rendimiento del Payment Service bajo carga sostenida

### 2.1 Objetivo del experimento

Validar que la arquitectura:

* Soporta 800 TPM.
*   Mantiene estabilidad (0 errores 5xx).
*   Activa HPA al superar 70% CPU/RAM.
*   Mantiene latencia dentro del SLA.

------------------------------------------------------------------------

### 2.2 Resultados de la prueba de carga

* Duración: \~180 segundos\
*   Total requests: 4802\
*   TPM real alcanzado: 1598 TPM\
*   Requests aprobadas: 4802\
*   Rechazadas: 0\
*   Errores: 0


Esto representa:

*   2x el objetivo planteado (800 TPM).
*   0% tasa de error.
*   Estabilidad bajo carga sostenida.


------------------------------------------------------------------------

### 2.3 Estado del Autoescalado

*   Réplicas actuales: 2\
*   Réplicas deseadas: 2

El sistema soportó 1598 TPM sin requerir escalamiento adicional.

------------------------------------------------------------------------

### 2.4 Trabajo complementario a realizar

* Instrumentar métricas de CPU/RAM por pod.
*  Configurar escenario incremental hasta saturar 70%.
*  Capturar evento de escalado y tiempos de estabilización.
*  Registrar métricas de latencia (promedio, p95, p99).

------------------------------------------------------------------------

### 2.5 Conclusión experimento de escalabilidad

La arquitectura demuestra alta capacidad de procesamiento y estabilidad
ante cargas superiores al objetivo.

Se programan pruebas adicionales instrumentadas para documentar
formalmente el comportamiento del HPA bajo saturación controlada.

------------------------------------------------------------------------

# Conclusión Global

La arquitectura:

*  Está correctamente desacoplada.
*  Implementa tácticas alineadas a atributos de calidad (seguridad y escalabilidad).
*   Soporta cargas reales superiores a las requeridas.
*   Permite incorporar mecanismos avanzados sin afectar el flujo principal.