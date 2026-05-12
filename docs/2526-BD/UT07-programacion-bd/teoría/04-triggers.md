---
title: "Disparadores (Triggers)"
sidebar_position: 4
description: "Automatización de acciones ante eventos DML en las tablas."
---

Imagina que pudieras poner a un "vigilante" en una tabla que, cada vez que alguien intenta cambiar algo, ejecute automáticamente una acción. Ese vigilante es un **Trigger** (o disparador).

Los triggers son esenciales para mantener la integridad de la base de datos y para crear sistemas de auditoría sin que la aplicación tenga que hacer nada extra.

## Anatomía de un Trigger

Para crear un trigger, debemos definir tres cosas fundamentales:
1.  **¿Sobre qué tabla?**
2.  **¿Qué evento?**: `INSERT`, `UPDATE` o `DELETE`.
3.  **¿Cuándo?**: `BEFORE` (antes de que ocurra el cambio) o `AFTER` (después de que el cambio se haya consolidado).

### Uso de OLD y NEW
Dentro de un trigger, tenemos acceso a dos registros especiales:
*   **NEW**: Contiene los valores que se van a insertar o los nuevos valores tras una actualización.
*   **OLD**: Contiene los valores que había antes de borrar o antes de actualizar.

| Evento | OLD disponible | NEW disponible |
| :--- | :---: | :---: |
| **INSERT** | No | Sí |
| **UPDATE** | Sí | Sí |
| **DELETE** | Sí | No |

## Ejemplo: Auditoría de Cambios
Vamos a crear un trigger que guarde en una tabla de log cada vez que se cambia el precio de un producto.

```sql title="Trigger de Auditoría"
DELIMITER //

CREATE TRIGGER log_cambio_precio
AFTER UPDATE ON productos
FOR EACH ROW
BEGIN
    IF OLD.precio <> NEW.precio THEN
        INSERT INTO auditoria_precios (producto_id, precio_anterior, precio_nuevo, fecha)
        VALUES (OLD.id, OLD.precio, NEW.precio, NOW());
    END IF;
END //

DELIMITER ;
```

## Ejemplo: Validación con BEFORE
Los triggers `BEFORE` son ideales para validar datos antes de que entren en la tabla y lanzar un error si algo no cuadra.

```sql title="Validación con Trigger"
DELIMITER //

CREATE TRIGGER validar_stock_minimo
BEFORE UPDATE ON productos
FOR EACH ROW
BEGIN
    IF NEW.stock < 0 THEN
        SIGNAL SQLSTATE '45000' 
        SET MESSAGE_TEXT = 'Error: El stock no puede ser negativo';
    END IF;
END //

DELIMITER ;
```

## Reglas de Oro y Limitaciones

:::danger Cuidado con la recursividad
Un trigger no puede modificar la misma tabla que lo ha disparado (en la mayoría de los motores modernos) para evitar bucles infinitos.
:::

1.  **No abuses de ellos**: Demasiados triggers pueden ralentizar las inserciones masivas de datos.
2.  **Mantenlo simple**: Un trigger debería ser rápido. Si necesitas lógica muy compleja, llama a un procedimiento almacenado desde el trigger.
3.  **Visibilidad**: Los triggers son "invisibles" para el desarrollador de la aplicación. Documenta siempre su existencia para evitar comportamientos "misteriosos" en la base de datos.

---

¡Felicidades! Has completado la teoría de la **UT7**. Ahora es el momento de ver todo esto en acción con los **Ejemplos Prácticos**.

