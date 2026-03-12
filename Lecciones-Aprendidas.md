# Documento de Lecciones Aprendidas — Proyecto I

## 1. Introducción

Durante las primeras ocho semanas del proyecto, el equipo diseñó, desplegó y validó la arquitectura de TravelHub sobre AWS EKS. Lo que sigue no es un resumen de lo que salió bien — eso ya está en la wiki. Esto es lo que nos costó tiempo, lo que no anticipamos, y lo que haríamos diferente si empezáramos de nuevo.

---

## 2. Lecciones por Área Temática

### 2.1 Proceso de Equipo y Coordinación

#### Lección 1: La wiki actualizada en tiempo real vale más que la wiki perfecta al final

Las 22 páginas de la wiki fueron el punto de referencia común durante todo el proyecto. La trazabilidad entre requisitos de calidad, historias de arquitectura y experimentos fue posible porque la wiki se mantuvo al día. En el Proyecto II, actualizar la wiki debe ser parte de la definición de "done" de cada entregable de sprint — no una tarea pendiente para el cierre.

---

### 2.2 Diseño de Arquitectura

#### Lección 2: Revisar los puntos de sensibilidad antes de codificar evita bugs difíciles de reproducir

En EC003, la hipótesis identificó las condiciones de carrera en Redis como punto de sensibilidad. Eso llevó a usar pipelines atómicos (`pipe.incr` + `pipe.expire`) en lugar de dos operaciones separadas. Si no hubiéramos reflexionado sobre eso antes de codificar, probablemente habríamos implementado el conteo sin atomicidad y tendríamos falsos negativos durante ráfagas simultáneas — el tipo de bug que solo aparece bajo carga real y es muy difícil de rastrear. Documentar los puntos de sensibilidad en la wiki antes de empezar la implementación es el hábito que queremos mantener.

---

### 2.3 Experimentación Técnica

#### Lección 3: El middleware de seguridad puede matar tus pods si no excluye las rutas de salud

Este fue el problema más frustrante del proyecto. El Payment Service acumuló 4 reinicios y el síntoma visible era un CrashLoopBackOff que no daba información clara. El middleware de detección de fraude bloqueaba peticiones después de cierto umbral de intentos por IP. Lo que no anticipamos es que las sondas `livenessProbe` y `readinessProbe` del kubelet llegan siempre desde la misma IP interna — por lo que el kubelet mismo estaba acumulando intentos, recibiendo 403, y Kubernetes reiniciaba el pod. Nos tomó más de una hora rastrear la causa porque los logs mostraban 403 pero no era obvio de dónde venían esas peticiones.

La corrección fue de una línea:

**Solución aplicada:**
```python
@app.middleware("http")
async def check_fraud_block(request: Request, call_next):
    if request.url.path == "/health":
        return await call_next(request)  # excluir health check
    # resto del middleware...
```

**Recomendación:** Cualquier middleware de seguridad debe tener una lista explícita de rutas excluidas — `/health`, `/ready`, `/metrics` como mínimo. No asumir que esas rutas "no van a pasar por ahí".

---

#### Lección 4: Un experimento puede sabotear otro si no se aíslan las variables

El primer reporte de JMeter para EC001 mostraba un 90% de errores. La primera hipótesis fue que el sistema no estaba aguantando la carga — pero el sistema estaba funcionando perfectamente. El problema era que todos los requests del JMX salían con la misma IP fija, lo cual activaba el detector de fraude (EC003) y empezaba a bloquear. La prueba de escalabilidad estaba disparando la prueba de seguridad sin que lo hubiéramos planeado.

La solución fue agregar rotación de IPs aleatorias en el rango `10.x.x.x` inyectadas como header `X-Client-IP` en cada request. Antes de ejecutar cualquier experimento de carga, hay que verificar que sus condiciones no activen mecanismos de otros experimentos.

### 2.4 Infraestructura y DevOps

#### Lección 5: El estado local de Terraform es frágil — y lo aprendimos a las malas

Este fue el problema que más horas nos consumió en total. Tuvimos tres tipos de fallas distintas: state locks huérfanos por procesos interrumpidos (`.terraform.tfstate.lock.info`), checksum mismatch de providers al trabajar desde diferentes máquinas, y un `terraform destroy` que quedó bloqueado indefinidamente porque no podía eliminar el VPC — el NLB que Kubernetes había creado en las subnets seguía activo y Terraform no sabía que existía.

Cada uno de esos problemas tenía su propia solución:
- `terraform force-unlock` para los locks huérfanos
- `terraform init -upgrade` para el checksum mismatch
- Eliminación manual del NLB por AWS CLI antes de reintentar el destroy

La raíz de todo es que el estado local es frágil cuando el equipo trabaja desde varias máquinas. **Para el Proyecto II:** usar un backend remoto (S3 + DynamoDB) desde el inicio.

---

#### Lección 6: El HPA muestra `<unknown>` si los Security Groups bloquean el metrics-server

El HPA estuvo mostrando `<unknown>` en la columna de métricas de CPU durante un buen rato después de instalar el metrics-server. La suposición inicial fue que el metrics-server no estaba corriendo bien — pero los pods estaban en estado Running y los logs no mostraban errores obvios. El problema real era que los Security Groups del cluster bloqueaban el tráfico desde el control plane de EKS hacia el puerto 10251 de los nodos worker, que es el puerto que usa el metrics-server. Sin esa regla de ingress, el HPA no puede consultar las métricas y simplemente reporta desconocido.

La solución es agregar esa regla de ingress desde el principio en la configuración de Terraform. No es algo que la documentación de EKS mencione prominentemente, pero es un prerequisito real para que el HPA funcione.

---

#### Lección 7: Kubernetes crea recursos en AWS que Terraform no conoce — hay que limpiarlos primero

El `terraform destroy` quedó bloqueado porque el VPC tenía una dependencia activa: un Network Load Balancer que el controlador de Kubernetes había creado automáticamente al desplegar el Service de tipo LoadBalancer. Terraform no tenía ese NLB en su estado, así que no intentaba eliminarlo, y AWS no permitía borrar el VPC mientras el NLB siguiera usando sus subnets. El ciclo de vida de esos recursos (NLBs, ENIs, Security Groups temporales) es completamente independiente del ciclo de vida de Terraform.

El orden correcto de teardown es:
1. `kubectl delete services --all -n travelhub` — esperar a que AWS elimine el NLB (~2 min)
2. Recién ahí ejecutar `terraform destroy`

Este orden debería estar en el runbook desde el primer deploy.

---

### 2.5 Herramientas de Prueba

#### Lección 8: Un archivo JMX por experimento, no uno para todo

Al usar JMeter en modo GUI con el botón "Start", se ejecutan todos los Thread Groups habilitados — lo cual causó confusión en más de una ocasión cuando creíamos estar corriendo solo EC001 y EC003 también estaba activo. Para el Proyecto II, mantener un archivo `.jmx` separado por experimento y ejecutarlo en modo no-GUI (`jmeter -n -t`) desde el inicio. Menos ambigüedad, más reproducibilidad.

---

## 3. Conclusión

Los dos experimentos funcionaron. Eso es lo que importa ya que valida que válida que lo que planeamos y diseñamos tiene sentido. Pero la mayor parte del tiempo no la pasamos experimentando, sino que la pasamos desbloqueando infraestructura, rastreando errores que no eran donde parecían, y aprendiendo cómo interactúan herramientas que nunca habíamos usado juntas en producción.

Entramos al Proyecto II con más claridad sobre dónde están los riesgos reales: no en el código de los servicios, sino en la capa de infraestructura y en cómo se coordinan los experimentos entre sí. Lo que más nos genera incertidumbre para la siguiente fase es la incorporación de los demás servicios (búsqueda, reservas, notificaciones) y mantener la misma calidad de instrumentación y observabilidad cuando el sistema crezca. Lo que sí sabemos hacer, ya lo sabemos hacer bien.