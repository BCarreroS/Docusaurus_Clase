---
title: "Conceptos Básicos y Gestión de Errores"
sidebar_position: 1
description: "Guía detallada sobre programación procedural en bases de datos: variables, lógica de control y manejo avanzado de excepciones."
---

Hasta ahora, has interactuado con la base de datos de forma **declarativa** mediante SQL estándar: le dices al motor *qué* quieres (ej. `SELECT * FROM clientes`), pero no *cómo* obtenerlo paso a paso. 

Sin embargo, las aplicaciones reales requieren lógica compleja: validaciones, cálculos intermedios, transformaciones de datos y transacciones seguras. Para esto utilizamos la **programación procedural**, que nos permite enviar bloques de lógica al servidor para que se ejecuten de forma eficiente "cerca de los datos".

---

## 1. El Bloque de Construcción: `BEGIN ... END`

En programación de base de datos, el código no se lanza de forma aislada, sino que se agrupa en **bloques compuestos**. Un bloque define un ámbito (scope) para las variables y los manejadores de errores.

```sql
[label:] BEGIN
    -- Declaraciones de variables
    -- Declaraciones de condiciones
    -- Declaraciones de manejadores (Handlers)
    -- Sentencias SQL y lógica
END [label:];
```

:::note Etiquetas
Puedes poner etiquetas (ej: `mi_bloque: BEGIN ... END mi_bloque`) para organizar bloques anidados o usar sentencias como `LEAVE` para salir prematuramente de un bloque.
:::

---

## 2. El Cambio de Delimitador (`DELIMITER`)

Como los bloques contienen múltiples sentencias terminadas en `;`, el cliente de base de datos (como MySQL Workbench o el terminal) se confundiría e intentaría ejecutar cada línea por separado.

Para evitarlo, "redefinimos" el final de la instrucción temporalmente:

1.  **Cambiamos el símbolo:** `DELIMITER //`
2.  **Escribimos todo el bloque:** El cliente no enviará nada al servidor hasta que encuentre el nuevo símbolo `//`.
3.  **Restauramos el estándar:** `DELIMITER ;`

---

## 3. Variables en el Entorno de BD

Existen dos tipos principales de variables que debemos distinguir claramente:

### A. Variables Locales (`DECLARE`)
Se definen dentro de un bloque `BEGIN ... END`. 
- **Ámbito:** Solo existen mientras el bloque se está ejecutando.
- **Tipado:** Deben tener un tipo de dato SQL (INT, VARCHAR, etc.).

```sql title="Uso de variables locales"
DECLARE v_precio DECIMAL(10,2) DEFAULT 0.00;
DECLARE v_stock INT;

-- Asignación manual
SET v_precio = 59.99;

-- Asignación desde consulta (Fundamental)
SELECT stock INTO v_stock FROM productos WHERE id = 101;
```

### B. Variables de Usuario (`@nombre`)
Se crean sin declarar y persisten durante toda la **sesión** del usuario.
- **Ámbito:** Toda la conexión actual.
- **Tipado:** Dinámico.
- **Sintaxis:** Siempre llevan una arroba delante.

```sql
SET @mi_variable = "Hola Mundo";
SELECT @mi_variable;
```

---

## 4. Estructuras de Control Avanzadas

### Selección: `IF` y `CASE`
El `CASE` es a menudo más limpio cuando tenemos múltiples condiciones.

```sql title="Uso de CASE"
CASE v_categoria
    WHEN 1 THEN SET v_descuento = 0.10;
    WHEN 2 THEN SET v_descuento = 0.20;
    ELSE SET v_descuento = 0.05;
END CASE;
```

### Bucles: `WHILE`, `REPEAT` y `LOOP`
| Estructura | Descripción |
| :--- | :--- |
| **WHILE** | Se ejecuta *mientras* la condición sea verdadera (comprueba al inicio). |
| **REPEAT** | Se ejecuta *hasta que* la condición sea verdadera (comprueba al final, se ejecuta al menos una vez). |
| **LOOP** | Bucle infinito manual. Requiere `LEAVE` para salir. |

```sql title="Ejemplo de REPEAT"
REPEAT
    SET v_contador = v_contador + 1;
UNTIL v_contador >= 10
END REPEAT;
```

---

## 5. Gestión de Errores: Código de Grado Industrial

Ignorar los errores en una base de datos puede corromper la integridad de los datos. Necesitamos mecanismos para detectar fallos y reaccionar.

### Conceptos Clave
1.  **MySQL Error Code:** Un número entero específico de MySQL (ej: `1062` para clave duplicada).
2.  **SQLSTATE:** Un código alfanumérico de 5 caracteres estándar de SQL (ej: `'23000'` para violación de integridad).
3.  **Condition Names:** Permite dar nombres legibles a los errores.

```sql
DECLARE registro_duplicado CONDITION FOR 1062;
DECLARE CONTINUE HANDLER FOR registro_duplicado
BEGIN
    -- Lógica de recuperación
END;
```

### Tipos de Handlers
-   `CONTINUE`: Ejecuta el código del handler y sigue con la siguiente instrucción después de la que falló.
-   `EXIT`: Ejecuta el código del handler y termina el bloque `BEGIN...END` actual.

### Captura Genérica
Puedes capturar grupos enteros de errores:
- `DECLARE EXIT HANDLER FOR SQLEXCEPTION`: Captura cualquier error de SQL.
- `DECLARE CONTINUE HANDLER FOR NOT FOUND`: Captura cuando un `SELECT INTO` o un cursor no encuentra datos.

### Diagnóstico Detallado (`GET DIAGNOSTICS`)
Dentro de un handler, puedes obtener el mensaje exacto del error para guardarlo en un log:

```sql
DECLARE EXIT HANDLER FOR SQLEXCEPTION
BEGIN
    GET DIAGNOSTICS CONDITION 1
        @p1 = RETURNED_SQLSTATE, @p2 = MESSAGE_TEXT;
    INSERT INTO logs_errores(error_state, error_msg) VALUES (@p1, @p2);
END;
```

---

## 6. Lanzar Errores Propios (`SIGNAL`)

A veces el sistema no falla, pero los datos no cumplen la **lógica de negocio**. Por ejemplo: "No puedes vender un producto si no hay stock".

```sql
IF v_stock < v_cantidad_pedida THEN
    SIGNAL SQLSTATE '45000'
    SET MESSAGE_TEXT = 'Stock insuficiente para procesar el pedido',
        MYSQL_ERRNO = 3001; -- Opcional: código de error personalizado
END IF;
```

:::tip ¿Por qué 45000?
El estándar SQL reserva el `SQLSTATE '45000'` para excepciones definidas por el usuario. Es una buena práctica usarlo siempre para validaciones manuales.
:::

---

¿Dominas ya el control de flujo? En el siguiente apartado aprenderás a encapsular toda esta potencia en **Procedimientos Almacenados (Stored Procedures)**.

