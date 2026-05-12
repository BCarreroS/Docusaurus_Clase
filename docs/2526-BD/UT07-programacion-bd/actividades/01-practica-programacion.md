---
title: "Práctica: Programación de BD"
sidebar_position: 1
description: "Ejercicios prácticos integradores sobre la UT7."
---

Llegó el momento de demostrar lo que has aprendido. En esta práctica integral, dejarás de ser un simple consultor para convertirte en un **Arquitecto de Datos** capaz de automatizar toda la lógica de una tienda online.

## 🏢 Escenario: "EcoTech Store"

Trabajas para una tienda que vende productos tecnológicos reacondicionados. El dueño quiere automatizar ciertos procesos para evitar errores humanos y mejorar la velocidad de atención al cliente.

### Requisitos previos
Debes contar con una base de datos con las siguientes tablas (o crearlas):
*   `productos` (id, nombre, stock, precio, categoria_id)
*   `pedidos` (id, cliente_id, fecha, total, estado)
*   `lineas_pedido` (id, pedido_id, producto_id, cantidad, precio_unitario)
*   `historico_precios` (id, producto_id, precio_anterior, precio_nuevo, fecha)

---

## 🛠️ Tareas a realizar

### Tarea 1: La Seguridad es lo primero (Procedimientos y Errores)
Crea un procedimiento llamado `p_registrar_pedido` que reciba el `cliente_id`. 
1.  Debe insertar un registro en la tabla `pedidos` con la fecha actual y un total de 0.
2.  Debe capturar cualquier error de base de datos y, si ocurre, mostrar un mensaje personalizado: "Error crítico al registrar el pedido inicial".
3.  **Bonus**: Devuelve mediante un parámetro `OUT` el ID del pedido recién creado.

### Tarea 2: El Calculador Inteligente (Funciones)
Crea una función llamada `f_calcular_descuento` que reciba un `total_compra`.
- Si la compra es > 100€, devuelve un 5% de descuento.
- Si la compra es > 500€, devuelve un 10% de descuento.
- En cualquier otro caso, devuelve 0.

### Tarea 3: El Vigilante del Stock (Triggers)
Crea un trigger que se ejecute **antes** de insertar una fila en `lineas_pedido`.
- Debe comprobar si hay stock suficiente del producto solicitado.
- Si no hay stock, debe lanzar un error (`SIGNAL`) impidiendo la inserción con el mensaje: "Stock insuficiente para el producto seleccionado".

### Tarea 4: El Auditor (Triggers)
Crea un trigger que guarde en `historico_precios` cada vez que el precio de un producto se actualice. Debe guardar el valor antiguo, el nuevo y la fecha.

### Tarea 5: El Informador Masivo (Cursores)
Crea un procedimiento llamado `p_resumen_stock_bajo`.
- Debe recorrer mediante un **Cursor** todos los productos con stock < 5.
- Por cada producto encontrado, debe imprimir (usando un `SELECT`) una frase como: "AVISO: El producto [NOMBRE] solo tiene [STOCK] unidades restantes".

---

## 📋 Criterios de Evaluación

| Criterio | Puntuación |
| :--- | :---: |
| Uso correcto de delimitadores y parámetros. | 20% |
| Gestión de errores con Handlers y Signals. | 20% |
| Lógica de triggers (OLD/NEW) y momentos (BEFORE/AFTER). | 30% |
| Implementación completa del ciclo de vida del cursor. | 20% |
| Limpieza y legibilidad del código (comentarios). | 10% |

---

:::tip ¡Ánimo!
No intentes hacerlo todo a la vez. Ve tarea por tarea, probando cada script en tu gestor de base de datos (DBeaver o Workbench) antes de pasar al siguiente.
:::

