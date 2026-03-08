# Análisis de Dominio: API REST - Sistema de Reservas

## 1. Tablas implicadas en el CRUD de Reservas
Para gestionar las reservas a través de la API, interactuamos principalmente con tres tablas de nuestra base de datos relacional:
* **RESERVA (Tabla Principal):** Almacena la transacción. Es el núcleo de nuestro CRUD.
* **USUARIO / USUARIONORMAL:** Necesitamos saber quién hace la reserva.
* **RECURSO:** Necesitamos saber qué sala, vehículo o equipo se está reservando.

## 2. Flujo de Datos y Exposición en la API

### Campos que SÍ exponemos en la API (Lectura/GET)
Cuando el frontend pide ver una reserva, combinamos datos para darle información útil:
* `id_reserva_local` (Integer): Identificador de la reserva.
* `id_recurso` (Integer) y `nombre_recurso` (String): El ID y el nombre real del recurso (cruzado con la tabla RECURSO).
* `fecha` (Date), `hora_inicio` (Time), `hora_fin` (Time): Cuándo ocurre.
* `numero_plazas` (Integer), `motivo` (String), `observaciones` (String): Detalles operativos.
* `coste` (Decimal): Calculado o recuperado de la BD.

### Campos delegados al Backend (No se envían en la creación/POST)
Cuando el frontend *crea* una reserva, **no** debe enviar lo siguiente:
* `id_reserva_local`: Lo genera automáticamente la base de datos (Autoincremental o secuencia).
* `id_usuario`: No se envía en el JSON por seguridad. El backend lo extraerá del token de sesión/autenticación del usuario logueado.
* `coste`: Lo calcula el backend basándose en las horas solicitadas y el tipo de recurso para evitar que el frontend manipule el precio.

### Campos que NUNCA se exponen (Seguridad)
* `contrasena` (Tabla USUARIO): Jamás viaja en este CRUD.

## 3. Reglas de Negocio y Validaciones
Para mantener la integridad de la base de datos, la API aplicará estas validaciones antes de hacer el `INSERT`:
1. **Fechas lógicas:** La `fecha` de la reserva debe ser igual o superior a la fecha actual.
2. **Horarios lógicos:** La `hora_fin` debe ser estrictamente mayor a la `hora_inicio`.
3. **Disponibilidad:** El backend deberá comprobar en la tabla `DISPONIBLEEN` y `HORARIO` que el recurso realmente se puede reservar en ese bloque de tiempo.
4. **Capacidad:** El `numero_plazas` solicitado no puede superar la `capacidad` registrada en la tabla `RECURSO`.

## 4. Capturas de panatlla Swagger
![Endpoints](image-1.png)
![Reserva](image-2.png)
![ReservaInput](image-3.png)
![Error](image-4.png)