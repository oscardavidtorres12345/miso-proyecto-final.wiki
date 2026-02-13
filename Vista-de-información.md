# Modelo de Información

|Proyecto|ID|Versión|Vista|Modelo|
|---|---|---|---|---|
|TravelHub|VI-001| 1.0 | Información | Información |

-------

<img width="1484" height="598" alt="Information flow2 (4)" src="https://github.com/user-attachments/assets/933de435-4f16-4d5b-9ed4-28c7c4f642b2" />

Para ver la imagen con mayor detalle puede ir a este [enlace](https://uniandes-my.sharepoint.com/:i:/g/personal/o_torress_uniandes_edu_co/IQCjncTz-1R_Q6T4gc5p9yRcAf3m2pgutqvqlLxTH9Ox9Q0?e=sOJTVL).

------

## Tácticas para favorecer la **escalabilidad**

* Gestión de recursos (aumento de recursos)

## Tácticas para favorecer la **seguridad**
* Detección de ataques (detección de instrusión)
* Detección de ataques (audit)
* Reacción de ataques (revocar accesos)

## Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo
* Descomposición en microservicios como patron de diseño prinicipal que resuelve directamente el problema de negocio planteado: el sistema monolítico obsoleto que no podía manejar altos volúmenes transaccionales. Al descomponer por dominio de negocio, cada servicio puede evolucionar, desplegarse y escalar de forma independiente. La táctica de aumento de recursos complementa esta decisión, ya que la arquitectura de microservicios facilita el escalamiento selectivo
* El API Gateway como punto único de entrada, actúa como orquestador y mediador, desacoplando los clientes de la topología interna de microservicios. Esta decisión también habilita las tácticas de seguridad de forma centralizada: es el punto natural para aplicar detección de intrusión, auditoría de operaciones y revocación de accesos antes de que las peticiones lleguen al Core System.
* Segregación de datos por servicio; cada microservicio tiene su propia base de datos especializada, lo cual es una decisión deliberada que favorece tanto la escalabilidad como la autonomía.
* Un "Identity Service" dedicado con el patrón RBAC (Role Based Access Control) responde a la necesidad de controlar accesos diferenciados entre los múltiples canales: los huéspedes (Web App, Mobile App) tienen permisos distintos a los hoteleros (Web Portal). Este servicio es consumido transversalmente por todos los demás microservicios a través del API Gateway, habilitando la táctica de revocar accesos de forma centralizada.