---
title: "Uso de Cursores"
sidebar_position: 3
description: "Procesamiento de conjuntos de resultados fila a fila."
---

Normalmente, cuando haces un `SELECT`, el motor te devuelve todas las filas de golpe. Pero, ¿qué pasa si necesitas aplicar una lógica compleja a cada fila por separado que no se puede resolver con un simple `UPDATE`? Aquí entran los **Cursores**.

Un cursor es un puntero que nos permite recorrer el resultado de una consulta fila a fila, como si estuviéramos iterando sobre un array en Java o Python.

## El Ciclo de Vida del Cursor

Para usar un cursor, debemos seguir estrictamente estos cuatro pasos dentro de un procedimiento o función:

1.  **DECLARE**: Definimos la consulta que alimentará al cursor.
2.  **OPEN**: Ejecutamos la consulta y posicionamos el puntero al principio.
3.  **FETCH**: Extraemos los datos de la fila actual a variables y movemos el puntero a la siguiente.
4.  **CLOSE**: Liberamos la memoria utilizada.

```sql title="Estructura completa de un cursor"
DELIMITER //

CREATE PROCEDURE procesar_clientes()
BEGIN
    DECLARE done INT DEFAULT FALSE;
    DECLARE v_id INT;
    DECLARE v_nombre VARCHAR(100);
    
    -- 1. DECLARE: Definimos el cursor
    DECLARE cur_clientes CURSOR FOR SELECT id, nombre FROM clientes;
    
    -- Manejador para saber cuándo hemos terminado (NOT FOUND)
    DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;

    -- 2. OPEN
    OPEN cur_clientes;

    read_loop: LOOP
        -- 3. FETCH: Metemos los datos en nuestras variables
        FETCH cur_clientes INTO v_id, v_nombre;
        
        IF done THEN
            LEAVE read_loop;
        END IF;

        -- Lógica compleja aquí (ej: llamar a otro procedimiento por cada cliente)
        -- CALL generar_factura(v_id);
        
    END LOOP;

    -- 4. CLOSE
    CLOSE cur_clientes;
END //

DELIMITER ;
```

## Control de flujo: El Handler NOT FOUND

Como has visto en el ejemplo anterior, necesitamos una forma de saber que ya no hay más filas que leer. MySQL lanza una señal de "No encontrado" (`NOT FOUND`) cuando el `FETCH` llega al final. 

Es obligatorio declarar un `HANDLER` (como vimos en el Tema 1) que cambie el valor de una variable (usualmente llamada `done`) para poder salir del bucle.

## ¿Cuándo usar (y cuándo NO usar) Cursores?

:::warning ¡Cuidado con el rendimiento!
Los cursores son mucho más lentos que las operaciones basadas en conjuntos (Set-based). Siempre que puedas hacer algo con un `UPDATE ... WHERE`, hazlo.
:::

**Usa cursores solo cuando:**
*   Necesites llamar a un procedimiento almacenado externo por cada fila.
*   La lógica dependa de cálculos acumulativos muy complejos que no se pueden expresar en SQL estándar.
*   Estés realizando tareas de administración/mantenimiento masivo que requieran validaciones externas por registro.

---

¿Dominas ya el flujo? El último paso para convertirte en un experto en programación de BD son los **Triggers**.

