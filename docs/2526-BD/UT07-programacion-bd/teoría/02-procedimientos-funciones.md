---
title: "Procedimientos y Funciones"
sidebar_position: 2
description: "Creación de subprogramas almacenados: sintaxis, parámetros y ejecución."
---

Una vez que conocemos la lógica procedural (variables, bucles y errores), el siguiente paso es **encapsularla**. En lugar de lanzar bloques de código sueltos, creamos objetos permanentes en la base de datos que cualquier aplicación puede invocar.

## Procedimientos Almacenados (Stored Procedures)

Un procedimiento es un conjunto de instrucciones que ejecutan una tarea. Puede recibir datos, procesarlos y, opcionalmente, devolver varios resultados.

### Sintaxis básica y Parámetros
A diferencia de otros lenguajes, en SQL debemos especificar la "dirección" del dato en los parámetros:

*   **IN** (Entrada): El valor entra al procedimiento pero no sale modificado. Es el valor por defecto.
*   **OUT** (Salida): Se usa para devolver un valor al finalizar.
*   **INOUT**: El valor entra, se puede modificar y sale con el nuevo valor.

```sql title="Creación de un procedimiento"
DELIMITER //

CREATE PROCEDURE actualizar_stock(
    IN p_producto_id INT,
    IN p_cantidad INT,
    OUT p_nuevo_stock INT
)
BEGIN
    -- Actualizamos la tabla
    UPDATE productos 
    SET stock = stock + p_cantidad 
    WHERE id = p_producto_id;

    -- Obtenemos el nuevo valor para devolverlo
    SELECT stock INTO p_nuevo_stock 
    FROM productos 
    WHERE id = p_producto_id;
END //

DELIMITER ;
```

### Cómo ejecutar un procedimiento
Usamos la palabra clave `CALL`. Si tiene parámetros `OUT`, debemos pasarle una variable de sesión (que empieza por `@`).

```sql title="Invocación del procedimiento"
CALL actualizar_stock(10, 5, @resultado);
SELECT @resultado; -- Ver el valor devuelto
```

## Funciones Almacenadas

Las funciones son similares a los procedimientos, pero con una diferencia fundamental: **siempre devuelven un único valor** y se pueden usar directamente dentro de una sentencia `SELECT`.

```sql title="Creación de una función"
DELIMITER //

CREATE FUNCTION calcular_iva(p_precio DECIMAL(10,2)) 
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN p_precio * 0.21;
END //

DELIMITER ;
```

:::warning DETERMINISTIC
En las funciones de MySQL, es obligatorio indicar si la función es `DETERMINISTIC` (siempre devuelve lo mismo para los mismos parámetros) o si accede a datos (`READS SQL DATA`). Esto ayuda al motor a optimizar la ejecución.
:::

### Uso de la función
Se invoca igual que las funciones nativas (`SUM`, `NOW`, etc.):

```sql title="Invocación en una consulta"
SELECT nombre, precio, calcular_iva(precio) AS impuesto
FROM productos;
```

## Procedimiento vs Función: ¿Cuándo usar cada uno?

| Característica | Procedimiento | Función |
| :--- | :--- | :--- |
| **Retorno** | Puede devolver 0, 1 o muchos valores (vía `OUT`). | Debe devolver **siempre** 1 valor. |
| **Llamada** | Se usa `CALL`. | Se usa en expresiones (`SELECT`, `WHERE`). |
| **Efectos laterales** | Puede modificar datos (DML). | Principalmente para cálculos (aunque puede modificar datos, no es recomendable). |
| **Parámetros** | `IN`, `OUT`, `INOUT`. | Solo `IN`. |

## Gestión de Objetos Almacenados

Para mantener limpia nuestra base de datos, necesitamos saber cómo ver y eliminar estos objetos.

*   **Eliminar**: `DROP PROCEDURE nombre;` o `DROP FUNCTION nombre;`.
*   **Ver código**: `SHOW CREATE PROCEDURE nombre;`.
*   **Listar**: `SHOW PROCEDURE STATUS WHERE Db = 'mi_base_datos';`.

---

¿Preparado para iterar? En el próximo tema descubriremos cómo procesar miles de filas una a una usando **Cursores**.

