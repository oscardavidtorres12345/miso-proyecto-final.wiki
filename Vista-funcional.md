# Modelo de componentes

|Proyecto|ID|Versión|Vista|Modelo|
|---|---|---|---|---|
|TravelHub|VF-001| 1.0 | Funcional | Componentes |

-------

<img width="950" height="500" alt="Modelo de componentes" src="https://github.com/user-attachments/assets/2d8efdd6-e735-45bc-9d08-e09511a91ced" />


Para ver la imagen con mayor detalle puede ir a este [enlace](https://uniandes-my.sharepoint.com/:i:/g/personal/cd_suarez_uniandes_edu_co/IQCcWAPty3eAQIWVTrF0dmU6AVutO5CtFMSixXO7nf2_AEU?e=MMQUT2).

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


