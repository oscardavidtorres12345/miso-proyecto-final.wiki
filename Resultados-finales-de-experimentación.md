# Resultados finales de experimentación

------------------------------------------------------------------------

# Experimento 1: Seguridad

## Detección y propagación de bloqueo de IP en tiempo real

### 1.1 Objetivo del experimento

Validar que el mecanismo de fraude:

-   Detecta **15 intentos de pago en 2 minutos desde la misma IP**.
-   Emite una orden de bloqueo.
-   Propaga la blacklist al API Gateway en **menos de 2 segundos**.
-   Rechaza la petición 16 **antes de tocar el Payment Service**.

------------------------------------------------------------------------

### 1.2 Arquitectura evaluada

**Estilo:** Microservicios con estado centralizado (Redis)

**Tácticas aplicadas**

-   Detección de anomalías mediante contadores en Redis.
-   Reacción a ataque mediante bloqueo en el punto de entrada (API
    Gateway).
-   Comunicación asíncrona mediante Redis Pub/Sub.

**Componentes involucrados**

  Componente                    Rol
  ----------------------------- -----------------------------------------
  API Gateway (Nginx Ingress)   Punto de entrada y bloqueo
  Payment Service (FastAPI)     Procesamiento de pagos
  Fraud Engine (FastAPI)        Detección de patrón anómalo
  Redis                         Contador por IP con TTL de 120 segundos

------------------------------------------------------------------------

### 1.3 Evidencias de la experimentación

La experimentación del escenario de seguridad se ejecutó sobre
infraestructura desplegada en **AWS EKS**, dentro del namespace
`travelhub`.

En la consola de Kubernetes se observan los principales componentes del
sistema ejecutándose correctamente: el **gateway**, el **servicio de
Redis** y **dos instancias del Payment Service**, todas en estado
**Running** y sin reinicios. Además, las réplicas del servicio de pagos
se encuentran distribuidas en nodos distintos del clúster, lo que
confirma que la prueba se ejecutó sobre una infraestructura distribuida
real.

```{=html}
<!-- Imagen 1 -->
```
```{=html}
<!-- Evidencia del clúster en AWS mostrando pods activos -->
```
![alt](<img width="3024" height="1828" alt="Screenshot 2026-03-05 at 11 17 36 PM" src="https://github.com/user-attachments/assets/257882eb-512b-48c4-ad6c-835274eafeed" />)

![Infraestructura desplegada en AWS
EKS](<img width="3024" height="1828" alt="Screenshot 2026-03-05 at 11 17 36 PM" src="https://github.com/user-attachments/assets/257882eb-512b-48c4-ad6c-835274eafeed" />)

Durante el escenario **EC003 -- Bloqueo de IP Fraudulenta**, se ejecutó
una secuencia de solicitudes al endpoint `/pay` desde una misma fuente
para simular un comportamiento sospechoso.

Inicialmente las peticiones son procesadas normalmente, retornando
respuestas exitosas del sistema:

``` json
{"status":"approved","transaction_id":"txn_12345","attempts":1}
```

Esto confirma que el sistema acepta las transacciones cuando el umbral
de fraude aún no ha sido alcanzado.

```{=html}
<!-- Imagen 2 -->
```
```{=html}
<!-- Evidencia de respuestas exitosas antes del bloqueo -->
```

![Respuestas aprobadas antes del
bloqueo](<img alt="Screenshot 2026-03-05 at 11 27 31 PM" src="https://github.com/user-attachments/assets/adde190e-c169-4fbe-8853-7f127bd59795" />)

Posteriormente, cuando el número de intentos supera el umbral
configurado, el sistema comienza a rechazar nuevas solicitudes con el
mensaje:

``` json
{"detail":"Fraud detection triggered"}
```

Este comportamiento demuestra que el mecanismo de fraude identifica el
patrón anómalo y activa la restricción correspondiente.

```{=html}
<!-- Imagen 3 -->
```
```{=html}
<!-- Evidencia de solicitudes bloqueadas -->
```
![Bloqueo de solicitudes por fraude](<img width="2404" height="1562" alt="Screenshot 2026-03-05 at 11 27 41 PM" src="https://github.com/user-attachments/assets/45218792-e553-456b-9e69-f8c5e13a7b3f" />)

En el panel de resultados de JMeter se observa además que las
solicitudes posteriores al umbral aparecen marcadas como errores
controlados (rechazos), evidenciando que el sistema cambia el
comportamiento de aprobación a bloqueo.

```{=html}
<!-- Imagen 4 -->
```
```{=html}
<!-- Evidencia de múltiples solicitudes bloqueadas -->
```
![Resultados de solicitudes bloqueadas en
JMeter](./imagenes/lista_bloqueos.png)

------------------------------------------------------------------------

### 1.4 Análisis de resultados frente a la hipótesis de diseño

La hipótesis de diseño planteaba que, si una misma IP superaba el umbral
de **15 intentos en 2 minutos**, el sistema debía identificar el patrón
anómalo y bloquear solicitudes posteriores.

Los resultados observados muestran que el sistema cambia correctamente
su comportamiento frente a solicitudes repetidas, pasando de respuestas
aprobadas a respuestas bloqueadas cuando se detecta actividad
sospechosa.

Esto valida el uso de **Redis como almacenamiento centralizado de estado
temporal** y el rol del **Fraud Engine como mecanismo de detección
desacoplado**, permitiendo aplicar tácticas de seguridad sin afectar el
flujo principal del Payment Service.

Desde una perspectiva arquitectónica, esta implementación fortalece el
atributo de **seguridad**, permitiendo detectar comportamientos anómalos
y responder automáticamente ante intentos reiterados.

Por lo tanto, la **hipótesis de diseño del experimento de seguridad se
considera cumplida**, ya que el sistema demuestra la capacidad de
detectar el comportamiento fraudulento y bloquear solicitudes
posteriores de forma automática.

------------------------------------------------------------------------

# Experimento 2: Escalabilidad

## Elasticidad y rendimiento del Payment Service bajo carga sostenida

### 2.1 Objetivo del experimento

Validar que la arquitectura:

-   Soporta **800 TPM**.
-   Mantiene estabilidad sin errores 5xx.
-   Mantiene tiempos de respuesta dentro del SLA.
-   Permite manejar incrementos de carga sin degradación significativa
    del servicio.

------------------------------------------------------------------------

### 2.2 Evidencias de la experimentación

La prueba de carga se ejecutó mediante **Apache JMeter** en el escenario
**EC001 -- Escalabilidad HPA**, configurado con un throughput aproximado
de **1500 TPM** durante un periodo de **3 minutos**.

Los resultados obtenidos en el `Summary Report` muestran:

-   **Número de muestras:** 4546
-   **Latencia promedio:** 100 ms
-   **Latencia mínima:** 89 ms
-   **Latencia máxima:** 233 ms
-   **Desviación estándar:** 19.57 ms
-   **Error rate:** 0.00 %
-   **Throughput:** 25.2 requests por segundo

Esto equivale aproximadamente a **1512 transacciones por minuto**,
superando ampliamente el objetivo del experimento.

```{=html}
<!-- Imagen 5 -->
```
```{=html}
<!-- Evidencia del Summary Report de JMeter -->
```
![Resultados de carga en JMeter](./imagenes/jmeter_summary.png)

El `Aggregate Report` confirma además la estabilidad de las métricas de
latencia incluso en percentiles altos:

-   **p90:** 104 ms\
-   **p95:** 125 ms\
-   **p99:** 193 ms

Estos valores indican que incluso bajo carga sostenida las solicitudes
se mantienen dentro de tiempos de respuesta aceptables.

```{=html}
<!-- Imagen 6 -->
```
```{=html}
<!-- Evidencia del Aggregate Report -->
```
![Reporte agregado de métricas](./imagenes/jmeter_aggregate.png)

------------------------------------------------------------------------

### 2.3 Análisis de resultados frente a la hipótesis de diseño

La hipótesis del experimento planteaba que la arquitectura debía
soportar al menos **800 TPM** sin errores ni degradación significativa
en los tiempos de respuesta.

Los resultados obtenidos muestran que el sistema alcanzó aproximadamente
**1512 TPM**, lo que representa casi **el doble del objetivo
planteado**, manteniendo una **tasa de error de 0.00 %** durante toda la
ejecución de la prueba.

Adicionalmente, los valores de latencia promedio y percentiles indican
que el sistema mantiene tiempos de respuesta estables incluso bajo carga
elevada. Esto sugiere que la arquitectura basada en microservicios
stateless, combinada con el balanceo de carga a través del API Gateway y
el despliegue en Kubernetes, permite distribuir el procesamiento de
solicitudes de manera eficiente.

La evidencia del clúster en AWS complementa este análisis, mostrando
múltiples instancias del Payment Service activas y distribuidas entre
nodos, lo que mejora la resiliencia del sistema y reduce el riesgo de
cuellos de botella.

Con base en estos resultados, la **hipótesis de diseño del experimento
de escalabilidad se considera cumplida**, ya que el sistema no solo
soporta el objetivo mínimo de 800 TPM, sino que lo supera
significativamente manteniendo estabilidad y tiempos de respuesta
adecuados.

------------------------------------------------------------------------

# Conclusión global de la experimentación

Los resultados finales evidencian que la arquitectura implementada
cumple con los atributos de calidad priorizados en los experimentos de
**seguridad** y **escalabilidad**.

En el experimento de seguridad se comprobó que el sistema es capaz de
detectar patrones de comportamiento fraudulento y bloquear
automáticamente solicitudes posteriores provenientes de una misma
fuente. En el experimento de escalabilidad, la plataforma desplegada en
AWS demostró capacidad para procesar cargas superiores a las previstas
sin errores ni degradación significativa en la latencia.

En conjunto, la evidencia obtenida a partir de las pruebas realizadas
con JMeter y la observación del estado del clúster en Kubernetes permite
concluir que la arquitectura propuesta es consistente con las hipótesis
de diseño planteadas y que el sistema presenta un comportamiento estable
bajo los escenarios de experimentación definidos.
