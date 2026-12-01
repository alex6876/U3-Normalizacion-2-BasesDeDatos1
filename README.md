# Normalización de Bases de Datos 2

## Descripción

Este documento detalla el proceso de normalización de bases de datos para un sistema de gestión de vuelos y reservas aéreas, recorriendo desde la forma no normalizada o forma 0 (0FN) y la primera forma normal (1FN) hasta la segunda forma normal (2FN) y tercera forma normal (3FN), abarcando aviones, vuelos, empleados, tripulación, pasajeros y reservas.

---

## Proceso de Normalización

### Normalización Forma 0 (0FN)

Tabla inicial con atributos multivaluados o combinados:

* `Codigo vuelo`, `Fecha`, `Origen`, `Destino`, `Avión`, `Empleados`, `Pasajeros y reservas`

### Primera Forma Normal (1FN)

Se separan y estructuran los campos en columnas atómicas:

* `Codigo vuelo`, `matricula`, `Origen`, `destino`, `empleados`, `pasajeros`

---

## Estructura de Tablas y Atributos (2FN)

### 1. Avión 2FN

* **PK (Clave Primaria):** `matricula`
* **Atributos:**
* `modelo`
* `fabricante`
* `capacidad_maxima`
* `autonomia_vuelo`



### 2. Vuelo 2FN

* **PK (Clave Primaria):** `id_vuelo`
* **FK (Claves Foráneas):** `matricula` (asociado a Avión)
* **Atributos:**
* `codigo_vuelo`
* `fecha_operacion`
* `ciudad_origen`
* `ciudad_destino`
* `Horario_salida`
* `Horario_llegada`



### 3. Empleado 2FN

* **PK (Clave Primaria):** `numero_empleado`
* **Atributos:**
* `DNI`
* `nombre`
* `Apellido`
* `fecha_ingreso`
* `categoria_profesional`



### 4. Pasajero 2FN

* **PK (Clave Primaria):** `Dni_pasajero`
* **Atributos:**
* `nombre`
* `correo`
* `Apellido`
* `correo` *(figura duplicado en el diagrama)*
* `teléfono`



### 5. Tripulacion_Vuelo 2FN

* **FK (Claves Foráneas):**
* `id_vuelo` (asociado a Vuelo)
* `numero_empleado` (asociado a Empleado)



### 6. Reserva 2FN

* **PK (Clave Primaria):** `id_reserva`
* **FK (Claves Foráneas):**
* `Dni_pasajero` (asociado a Pasajero)
* `id_vielo` *(o `id_vuelo`, asociado a Vuelo)*


* **Atributos:**
* `numero_asiento`
* `fecha_reserva`



---

## Estructura de Tablas y Atributos (3FN)

### 1. Avión 3FN

* **PK (Clave Primaria):** `matricula`
* **Atributos:**
* `modelo`
* `fabricante`
* `capacidad_maxima`
* `autonomia_vuelo`



### 2. Vuelo 3FN

* **PK (Clave Primaria):** `id_vuelo`
* **FK (Claves Foráneas):** `matricula` (asociado a Avión)
* **Atributos:**
* `codigo_vuelo`
* `fecha_operacion`
* `ciudad_origen`
* `ciudad_destino`
* `Horario_salida`
* `Horario_llegada`



### 3. Empleado 3FN

* **PK (Clave Primaria):** `numero_empleado`
* **Atributos:**
* `DNI`
* `nombre`
* `Apellido`
* `fecha_ingreso`
* `categoria_profesional`



### 4. Pasajero 3FN

* **PK (Clave Primaria):** `Dni_pasajero`
* **Atributos:**
* `nombre`
* `correo`
* `Apellido`
* `correo` *(figura duplicado en el diagrama)*
* `teléfono`



### 5. Tripulacion_Vuelo 3FN

* **FK (Claves Foráneas):**
* `id_vuelo` (asociado a Vuelo)
* `numero_empleado` (asociado a Empleado)


* **Atributos:**
* `rol_en_vuelo`



### 6. Reserva 3FN

* **PK (Clave Primaria):** `id_reserva`
* **FK (Claves Foráneas):**
* `Dni_pasajero` (asociado a Pasajero)
* `id_vielo` *(o `id_vuelo`, asociado a Vuelo)*


* **Atributos:**
* `numero_asiento`
* `fecha_reserva`



---

## Relaciones Principales

* **Avión y Vuelo:** Cada vuelo es operado por un avión identificado mediante su `matricula`.
* **Vuelo y Empleado (`Tripulacion_Vuelo`):** La asignación de empleados a los vuelos y el rol desempeñado en cada operación se gestionan a través de `Tripulacion_Vuelo` (`id_vuelo` y `numero_empleado`).
* **Pasajero y Vuelo (`Reserva`):** Las reservas de asientos en los vuelos se registran en `Reserva`, vinculando al pasajero (`Dni_pasajero`) con el vuelo correspondiente (`id_vielo` / `id_vuelo`).

<img width="1052" height="1062" alt="Normalizacion 2 drawio" src="https://github.com/user-attachments/assets/52c6c5a1-d402-43cc-9645-d03d1332de7c" />

