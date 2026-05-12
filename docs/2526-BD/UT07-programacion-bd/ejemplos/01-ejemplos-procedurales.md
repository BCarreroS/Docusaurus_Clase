---
title: "Ejemplos Procedurales"
sidebar_position: 1
description: "Código de ejemplo de lógica básica y gestión de errores."
---

En esta sección tienes ejemplos prácticos listos para copiar y probar en tu entorno de desarrollo. Estos ejemplos cubren la base de la programación en BD: variables, control de flujo y errores.

## 1. Gestión de Errores y Logs

Este ejemplo muestra cómo crear un procedimiento que intenta insertar un dato y, si falla (por clave duplicada), lo registra en una tabla de errores en lugar de detener la ejecución.

```sql title="Procedimiento con gestión de errores"
DELIMITER //

CREATE PROCEDURE insertar_categoria_segura(IN p_nombre VARCHAR(100))
BEGIN
    -- Declaramos el handler para error de clave duplicada (1062)
    DECLARE EXIT HANDLER FOR 1062
    BEGIN
        -- Si hay error, insertamos en una tabla de log
        INSERT INTO log_errores (mensaje, fecha) 
        VALUES (CONCAT('Error: La categoría ', p_nombre, ' ya existe.'), NOW());
    END;

    -- Intento de inserción
    INSERT INTO categorias (nombre) VALUES (p_nombre);
    
    SELECT 'Categoría insertada correctamente' AS resultado;
END //

DELIMITER ;
```

## 2. Lógica Condicional Compleja

Un procedimiento que aplica descuentos basados en el total de la compra y el tipo de cliente.

```sql title="Cálculo de descuentos"
DELIMITER //

CREATE PROCEDURE aplicar_descuento_compra(
    IN p_compra_id INT,
    OUT p_descuento_aplicado DECIMAL(10,2)
)
BEGIN
    DECLARE v_total DECIMAL(10,2);
    DECLARE v_tipo_cliente VARCHAR(20);

    -- Obtenemos datos de la compra
    SELECT total, tipo_cliente INTO v_total, v_tipo_cliente
    FROM compras c
    JOIN clientes cl ON c.cliente_id = cl.id
    WHERE c.id = p_compra_id;

    -- Aplicamos lógica de negocio
    IF v_total > 500 AND v_tipo_cliente = 'VIP' THEN
        SET p_descuento_aplicado = v_total * 0.20; -- 20% descuento
    ELSEIF v_total > 200 THEN
        SET p_descuento_aplicado = v_total * 0.10; -- 10% descuento
    ELSE
        SET p_descuento_aplicado = 0;
    END IF;

    -- Actualizamos la compra con el descuento
    UPDATE compras SET descuento = p_descuento_aplicado WHERE id = p_compra_id;
END //

DELIMITER ;
```

## 3. Función vs Procedimiento (El mismo problema)

Vamos a calcular el precio con IVA de dos formas distintas para ver la diferencia de uso.

```sql title="Comparativa Función vs Procedimiento"
-- FORMA 1: FUNCION (Para usar en SELECTs)
CREATE FUNCTION f_precio_iva(p_neto DECIMAL(10,2)) 
RETURNS DECIMAL(10,2) DETERMINISTIC
RETURN p_neto * 1.21;

-- Uso: SELECT f_precio_iva(100);

-- FORMA 2: PROCEDIMIENTO (Para lógica de proceso)
DELIMITER //
CREATE PROCEDURE p_calcular_iva(IN p_neto DECIMAL(10,2), OUT p_total DECIMAL(10,2))
BEGIN
    SET p_total = p_neto * 1.21;
END //
DELIMITER ;

-- Uso: CALL p_calcular_iva(100, @res); SELECT @res;
```

:::tip ¿Cuál elegir?
Usa la **función** si solo necesitas el cálculo para mostrarlo o filtrarlo. Usa el **procedimiento** si ese cálculo es parte de una operación más grande (como crear una factura).
:::

