---
title: "Ejemplos Avanzados"
sidebar_position: 2
description: "Casos prácticos complejos con cursores y triggers."
---

En esta sección elevamos el nivel. Veremos cómo combinar cursores, triggers y procedimientos para resolver problemas reales de negocio y administración de sistemas.

## 1. Procesamiento Masivo con Cursores

Imagina que tu empresa decide subir un 5% el precio de todos los productos de una categoría específica, pero solo si el stock es menor a 10 unidades. Hacer esto con un `UPDATE` simple es posible, pero si además necesitas registrar cada cambio en una tabla histórica con el motivo del cambio, un **Cursor** es tu mejor aliado.

```sql title="Actualización masiva con histórico"
DELIMITER //

CREATE PROCEDURE reajuste_precios_stock_bajo(IN p_categoria_id INT)
BEGIN
    DECLARE v_id INT;
    DECLARE v_precio_old DECIMAL(10,2);
    DECLARE v_done INT DEFAULT FALSE;
    
    -- Declaramos el cursor
    DECLARE cur_productos CURSOR FOR 
        SELECT id, precio FROM productos 
        WHERE categoria_id = p_categoria_id AND stock < 10;
        
    DECLARE CONTINUE HANDLER FOR NOT FOUND SET v_done = TRUE;

    OPEN cur_productos;

    loop_productos: LOOP
        FETCH cur_productos INTO v_id, v_precio_old;
        
        IF v_done THEN
            LEAVE loop_productos;
        END IF;

        -- Actualizamos el precio
        UPDATE productos SET precio = precio * 1.05 WHERE id = v_id;
        
        -- Guardamos en el histórico el motivo
        INSERT INTO historico_cambios (producto_id, precio_anterior, motivo)
        VALUES (v_id, v_precio_old, 'Subida automática por stock bajo');
        
    END LOOP;

    CLOSE cur_productos;
END //

DELIMITER ;
```

## 2. Auditoría Completa con Triggers

¿Quieres saber quién borra registros y qué datos tenían antes de desaparecer? Este trigger copia la fila entera a una tabla de "papelera" antes de que se elimine permanentemente.

```sql title="Sistema de Papelera de Reciclaje"
DELIMITER //

CREATE TRIGGER antes_de_borrar_usuario
BEFORE DELETE ON usuarios
FOR EACH ROW
BEGIN
    -- Insertamos los datos en la tabla de auditoría antes de que se pierdan
    INSERT INTO usuarios_borrados (id_original, username, email, fecha_borrado, borrado_por)
    VALUES (OLD.id, OLD.username, OLD.email, NOW(), USER());
END //

DELIMITER ;
```

## 3. Integridad Referencial Manual

A veces las `FOREIGN KEY` no son suficientes. Por ejemplo, si quieres impedir que se borre un cliente si tiene facturas pendientes de pago de los últimos 5 años.

```sql title="Validación compleja en borrado"
DELIMITER //

CREATE TRIGGER validar_borrado_cliente
BEFORE DELETE ON clientes
FOR EACH ROW
BEGIN
    DECLARE v_facturas_pendientes INT;

    -- Contamos facturas sin pagar del cliente
    SELECT COUNT(*) INTO v_facturas_pendientes
    FROM facturas
    WHERE cliente_id = OLD.id AND estado = 'PENDIENTE';

    IF v_facturas_pendientes > 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'No se puede borrar el cliente: Tiene facturas pendientes de cobro.';
    END IF;
END //

DELIMITER ;
```

:::info USER()
La función `USER()` en MySQL devuelve el usuario actual conectado. Es muy útil en triggers para saber quién está realizando los cambios en la base de datos.
:::

---

¿Te sientes capaz de resolver el reto final? Pasa a la sección de **Actividades** para poner a prueba tus habilidades.

