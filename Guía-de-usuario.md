# Guía de Usuario - Plataforma TravelHub

---

## 1. Introducción

TravelHub es una plataforma digital diseñada para facilitar la búsqueda, reserva y gestión de hospedajes mediante una experiencia integrada entre clientes y hoteles. El sistema permite a los usuarios encontrar alojamientos disponibles, consultar información detallada de propiedades, realizar reservas en línea y gestionar sus viajes desde una plataforma web o desde una aplicación móvil.

Adicionalmente, TravelHub ofrece un portal especializado para hoteles que permite administrar reservas, gestionar tarifas y consultar reportes de ingresos mediante herramientas analíticas.

El objetivo de esta guía es describir las funcionalidades principales de la plataforma y explicar el uso del sistema según el rol del usuario.

---

## 2. Alcance del Sistema

La plataforma TravelHub está compuesta por tres interfaces principales:

- **Plataforma Web para Clientes**
- **Aplicación Móvil para Clientes**
- **Portal Web para Hoteles**

Cada interfaz ofrece funcionalidades específicas orientadas al rol del usuario dentro del sistema.

---

## 3. Roles del Sistema

La plataforma contempla los siguientes roles de usuario:

| Rol | Descripción |
|----|----|
| Cliente Web | Usuario que accede a la plataforma mediante navegador web para buscar hospedajes y realizar reservas. |
| Cliente App | Usuario que utiliza la aplicación móvil para gestionar reservas y acceder a funcionalidades móviles adicionales. |
| Hotel | Usuario administrador del portal hotelero encargado de gestionar reservas, tarifas y reportes. |

---

## 4. Funcionalidades por Rol

| Funcionalidad | Cliente Web | Cliente App | Hotel |
|---|---|---|---|
| Registro de usuario | ✓ | ✓ | |
| Autenticación de usuario | ✓ | ✓ | ✓ |
| Cambio de idioma | ✓ | ✓ | ✓ |
| Búsqueda de hospedajes | ✓ | ✓ | |
| Visualización de detalles de propiedad | ✓ | | |
| Gestión de reservas | ✓ | ✓ | ✓ |
| Pago de reservas | ✓ | | |
| Cancelación de reservas | ✓ | ✓ | ✓ |
| Visualización de viajes anteriores | ✓ | ✓ | |
| Check-in digital QR | | ✓ | |
| Notificaciones push | | ✓ | |
| Dashboard de reservas | | | ✓ |
| Reportes de ingresos | | | ✓ |
| Gestión de tarifas | | | ✓ |
| Visualización de feedback | | | ✓ |

---

## 5. Cambio de Idioma

La plataforma TravelHub permite cambiar el idioma de la interfaz para mejorar la experiencia del usuario.

Esta funcionalidad está disponible en la plataforma web, la aplicación móvil y el portal hotelero.

### Procedimiento

1. Acceder al menú de configuración o al selector de idioma.
2. Seleccionar el idioma disponible.
3. La interfaz se actualizará automáticamente al idioma seleccionado.

---

## 6. Flujo General de Reserva

El proceso general de reserva dentro de TravelHub sigue el flujo mostrado a continuación:

1. El usuario se registra o inicia sesión en la plataforma.
2. El usuario realiza una búsqueda de hospedaje.
3. El sistema muestra los resultados disponibles.
4. El usuario consulta los detalles del hospedaje.
5. El usuario selecciona una habitación.
6. La reserva se agrega a un carrito provisional.
7. El usuario confirma la reserva y realiza el pago.
8. El sistema envía una confirmación de reserva por correo electrónico.


<img alt="mermaid-diagram" src="https://github.com/user-attachments/assets/25eee9f6-2214-4908-bfc4-eddc65c90c39" />

**Figura 1. Flujo general del proceso de reserva**

---

# CLIENTE WEB

---

## 7. Guía de Usuario – Cliente Web

### 7.1 Registro de Usuario

Los nuevos usuarios pueden crear una cuenta para acceder a las funcionalidades de la plataforma.

#### Procedimiento

1. Acceder al sitio web de TravelHub.
2. Seleccionar la opción **Registrarse**.
3. Completar el formulario con los datos personales solicitados.
4. Confirmar el registro.

<img alt="image" src="https://github.com/user-attachments/assets/0d8264d2-215c-4869-9c73-4181647414fc" />

**Figura 2. Pantalla de registro de usuario**

---

### 7.2 Autenticación de Usuario

Los usuarios registrados deben iniciar sesión para acceder a las funcionalidades de reserva.

#### Procedimiento

1. Acceder al sitio web de TravelHub.
2. Seleccionar la opción **Iniciar sesión**.
3. Ingresar correo electrónico y contraseña.
4. Presionar el botón **Acceder**.

<img alt="image" src="https://github.com/user-attachments/assets/c2b7fc63-1c4d-4308-a21b-814ee1e060a9" />

**Figura 3. Pantalla de autenticación de usuario**

---

### 7.3 Búsqueda de Hospedajes

El sistema permite buscar hospedajes disponibles desde la página principal de TravelHub.  
Una vez mostrados los resultados, el usuario puede modificar los criterios de búsqueda desde el buscador disponible en la página de resultados.

#### Procedimiento

1. Ingresar el destino del viaje.
2. Seleccionar fecha de check-in y check-out.
3. Ingresar la cantidad de huéspedes.
4. Presionar el botón **Buscar hospedajes**.
5. Revisar la lista de resultados disponibles.

<img alt="image" src="https://github.com/user-attachments/assets/8cbc1ddf-ef24-475d-b44f-173b07fe1dd1" />

**Figura 4. Buscador de hospedajes en página principal**

<img alt="image" src="https://github.com/user-attachments/assets/720ca254-8e7b-4c75-954f-301748e5bbc2" />

**Figura 5. Buscador en página de resultados**

---

### 7.4 Filtros de Búsqueda

En la página de resultados, el sistema permite refinar la búsqueda utilizando distintos filtros.

#### Filtros disponibles

- rango de precio
- tipo de alojamiento
- servicios disponibles
- clasificación por estrellas
- tipo de alimentación

#### Procedimiento

1. Acceder a la página de resultados.
2. Seleccionar los filtros deseados.
3. El sistema actualizará automáticamente los resultados.

<img alt="image" src="https://github.com/user-attachments/assets/3ef75e14-315d-4745-8468-5aba797de48f" />

**Figura 6. Panel de filtros de búsqueda**

---

### 7.5 Visualización de Detalles de Propiedad

El usuario puede consultar información detallada de cada hospedaje antes de realizar la reserva.

#### Información disponible

- descripción del hospedaje
- fotografías
- ubicación
- disponibilidad de habitaciones
- tarifas

<img alt="image" src="https://github.com/user-attachments/assets/d8bcf6da-9290-4705-bf3a-3672e95b9b6d" />

**Figura 7. Pantalla de detalle del hospedaje**

---

### 7.6 Carrito de Reserva

TravelHub permite agregar habitaciones a un carrito provisional.

#### Procedimiento

1. Seleccionar la habitación deseada.
2. Presionar **Agregar al carrito**.
3. Revisar el resumen de la reserva.

<img alt="image" src="https://github.com/user-attachments/assets/d1ee5b64-1f9c-401e-b7a2-97aac0ea16bb" />

**Figura 8. Pantalla de carrito de reserva**

---

### 7.7 Pago de Reserva

El sistema permite completar el proceso de reserva mediante una pasarela de pago.

#### Procedimiento

1. Revisar el resumen de la reserva.
2. Seleccionar el método de pago.
3. Confirmar la transacción.

<img alt="image" src="https://github.com/user-attachments/assets/8fa09e0d-91bc-4926-9be1-c85748a69898" />

**Figura 9. Pantalla de pago**

---

### 7.8 Consulta de Reservas

Los usuarios pueden revisar sus reservas activas o pasadas.

<img alt="image" src="https://github.com/user-attachments/assets/64332f0e-48c3-487d-b289-93ed52ff0a26" />

**Figura 10. Pantalla de consulta de reservas**

---

### 7.9 Visualización de Viajes Anteriores

Los usuarios pueden consultar el historial de viajes finalizados.

#### Procedimiento

1. Acceder a **Mis reservas**.
2. Seleccionar la sección **Viajes anteriores**.

---

### 7.10 Cancelación de Reservas

El sistema permite cancelar reservas según las políticas establecidas.

<img alt="image" src="https://github.com/user-attachments/assets/b14bcd03-eb2f-4fec-88d0-0cee2fb4ee99" />

**Figura 11. Pantalla de cancelación de reserva**

---
# CLIENTE APP

---

## 8. Guía de Usuario – Cliente App

La aplicación móvil permite a los usuarios gestionar sus viajes desde dispositivos móviles y acceder a funcionalidades adicionales como check-in digital y notificaciones.

---

### 8.1 Registro de Usuario

Los usuarios pueden crear una cuenta desde la aplicación móvil para acceder a las funcionalidades del sistema.

#### Procedimiento

1. Abrir la aplicación TravelHub.
2. Seleccionar la opción **Crear cuenta**.
3. Completar los datos solicitados en el formulario.
4. Confirmar el registro.

<img alt="image" src="https://github.com/user-attachments/assets/ebf734ce-255c-4e4a-a429-9b41f1733c3f" />

**Figura 12. Pantalla de registro en aplicación móvil**

---

### 8.2 Autenticación en Aplicación Móvil

Los usuarios registrados pueden iniciar sesión para acceder a sus reservas y realizar búsquedas.

#### Procedimiento

1. Abrir la aplicación TravelHub.
2. Ingresar correo electrónico y contraseña.
3. Presionar **Iniciar sesión**.

<img alt="image" src="https://github.com/user-attachments/assets/4539377c-4929-4443-bd9a-b1391635a803" />

**Figura 13. Pantalla de autenticación móvil**

---

### 8.3 Búsqueda de Hospedajes

La aplicación permite buscar hospedajes desde la pantalla principal.  
Una vez mostrados los resultados, el usuario puede modificar los criterios de búsqueda desde el buscador ubicado en la parte superior del listado de resultados.

#### Procedimiento

1. Ingresar el destino del viaje.
2. Seleccionar fecha de check-in y check-out.
3. Ingresar la cantidad de huéspedes.
4. Presionar el botón **Buscar**.
5. Revisar la lista de hospedajes disponibles.

<img alt="image" src="https://github.com/user-attachments/assets/bc119de7-b8b2-4e51-9343-abdc4b756c48" />

**Figura 14. Buscador en pantalla principal de la aplicación**

<img alt="image" src="https://github.com/user-attachments/assets/7e8e1694-4444-46eb-b09c-37335f38a589" />

**Figura 15. Buscador en listado de resultados**

---

### 8.4 Filtros de Búsqueda

En la página de resultados el usuario puede refinar la búsqueda utilizando distintos filtros.

#### Filtros disponibles

- rango de precio
- tipo de alojamiento
- servicios disponibles
- clasificación por estrellas
- tipo de alimentación

#### Procedimiento

1. Acceder a la página de resultados de búsqueda.
2. Presionar el botón **Filtros**.
3. Seleccionar uno o más filtros.
4. Aplicar los filtros seleccionados para actualizar los resultados.

<img alt="image" src="https://github.com/user-attachments/assets/1489184c-e9cc-4673-85a8-c29fbd501c55" />

**Figura 16. Panel de filtros en aplicación móvil**

---

### 8.5 Detalle del Hospedaje y Selección de Habitación

Los usuarios pueden consultar la información detallada del hospedaje y seleccionar la habitación que desean reservar.

#### Información disponible

- descripción del hospedaje
- fotografías
- ubicación
- servicios disponibles
- tipos de habitación
- tarifas

#### Procedimiento

1. Seleccionar un hospedaje desde el listado de resultados.
2. Revisar la información del hospedaje.
3. Seleccionar una habitación disponible.

<img alt="image" src="https://github.com/user-attachments/assets/84805357-86cc-440c-b33e-a37877622c15" />

**Figura 17. Pantalla de detalle del hospedaje en aplicación móvil**

---

### 8.6 Carrito de Reserva

Una vez seleccionada la habitación, la reserva se agrega a un carrito provisional donde el usuario puede revisar los detalles antes de confirmar la reserva.

#### Funcionalidades

- visualización del resumen de la reserva
- cálculo automático de la tarifa total
- confirmación de la reserva

#### Procedimiento

1. Seleccionar la habitación deseada.
2. Agregar la reserva al carrito.
3. Revisar los detalles de la reserva.
4. Confirmar la reserva.

<img alt="image" src="https://github.com/user-attachments/assets/530b3020-f64d-46f7-b4a6-9de05b5c8d09" />

**Figura 18. Pantalla de carrito de reserva en aplicación móvil**

---

### 8.7 Gestión de Reservas

Los usuarios pueden consultar y gestionar las reservas realizadas desde la aplicación.

#### Procedimiento

1. Acceder a la sección **Mis reservas**.
2. Seleccionar una reserva.
3. Revisar la información o realizar acciones disponibles.

<img alt="image" src="https://github.com/user-attachments/assets/67e9312a-0004-4656-82b7-1a76d19a53ac" />

**Figura 19. Pantalla de gestión de reservas en aplicación móvil**

---

### 8.8 Cancelación de Reservas

Los usuarios pueden cancelar una reserva directamente desde la aplicación, de acuerdo con las políticas de cancelación establecidas.

#### Procedimiento

1. Acceder a la sección **Mis reservas**.
2. Seleccionar la reserva que se desea cancelar.
3. Presionar la opción **Cancelar reserva**.
4. Confirmar la cancelación.

Si corresponde, el sistema procesará el reembolso automáticamente.

<img alt="image" src="https://github.com/user-attachments/assets/9a0e66a8-f05e-4efe-a9ea-813fcac9c4c1" />

**Figura 20. Pantalla de cancelación de reserva en aplicación móvil**

---

### 8.9 Check-in con Código QR

TravelHub permite realizar check-in digital mediante un código QR generado desde la aplicación.

#### Procedimiento

1. Acceder a la reserva activa.
2. Seleccionar la opción **Check-in digital**.
3. Mostrar el código QR al llegar al hotel.

<img alt="image" src="https://github.com/user-attachments/assets/6b6fb5c5-c512-4d53-9455-b508a2552c51" />

**Figura 21. Pantalla de check-in digital**

---

### 8.10 Notificaciones Push

La aplicación envía notificaciones para informar al usuario sobre eventos relacionados con su reserva.

Ejemplos de notificaciones:

- confirmación de reserva
- recordatorio de check-in
- promociones disponibles

<img alt="image" src="https://github.com/user-attachments/assets/914d9e9b-ca43-4ec8-8ed0-630de1537f94" />

**Figura 22. Ejemplo de notificación push**

---

# PORTAL HOTELERO

---

## 9. Guía de Usuario – Portal Web para Hoteles

### 9.1 Autenticación en Portal de Hoteles

#### Procedimiento

1. Acceder al portal hotelero de TravelHub.
2. Ingresar credenciales de acceso.
3. Presionar **Iniciar sesión**.

<img alt="image" src="https://github.com/user-attachments/assets/0cb15d66-2535-4a21-8584-905485036777" />

**Figura 23. Pantalla de autenticación del portal hotelero**

---

### 9.2 Dashboard Ejecutivo de Reservas

El dashboard proporciona una visión general del estado de las reservas.

#### Información disponible

- reservas activas
- ocupación estimada
- ingresos generados
- estado de reservas
- entre otras

<img alt="image" src="https://github.com/user-attachments/assets/d3692457-3766-4701-b58b-a651ef5b6557" />

**Figura 24. Dashboard de reservas**

---

### 9.3 Reporte mensual

Los hoteles pueden consultar reportes mensuales del rendimiento del negocio.

#### Funcionalidades

- por definir

<img alt="image" src="https://github.com/user-attachments/assets/be317e29-bd8d-4afc-bb58-f15b97ec4cb4" />

**Figura 25. Reporte de ingresos**

---

### 9.4 Gestión de Tarifas

El portal permite administrar tarifas de habitaciones.

#### Procedimiento

1. Acceder a la sección **Gestión de tarifas**.
2. Seleccionar tipo de habitación.
3. Definir precio, ofertas y disponibilidad.
4. Guardar cambios.

<img alt="image" src="https://github.com/user-attachments/assets/a6fc6c01-671d-41d2-ab3b-3bc79286f533" />

**Figura 26. Gestión de tarifas - Tabla**

<img alt="image" src="https://github.com/user-attachments/assets/cc5b7e3e-95b2-4601-be40-8e530b0c092e" />

**Figura 27. Gestión de tarifas - Agregar/Editar**

---

### 9.5 Visualización de Feedback de Clientes

El sistema permite consultar comentarios y valoraciones de los huéspedes.

<img alt="image" src="https://github.com/user-attachments/assets/47b822ce-746f-4912-b2d4-c156d782c77d" />

**Figura 28. Pantalla de feedback de clientes**

---

### 9.6 Detalle de Reserva

Los administradores pueden consultar información de cada reserva o cancelar la reserva.

#### Información disponible

- cantidad de huéspedes
- fechas de estancia
- habitación reservada
- estado de la reserva

<img alt="image" src="https://github.com/user-attachments/assets/8daeaef1-4ee7-41c3-9ff6-e82a947f62d0" />

**Figura 29. Pantalla de detalle de reserva**

---

## 10. Consideraciones de Uso

Para garantizar un correcto funcionamiento de la plataforma se recomienda:

- utilizar una conexión estable a internet
- mantener actualizada la aplicación móvil
- utilizar credenciales seguras de acceso
- verificar la información de las reservas antes de confirmar el pago

TravelHub está diseñado para proporcionar una experiencia eficiente tanto para clientes como para hoteles.