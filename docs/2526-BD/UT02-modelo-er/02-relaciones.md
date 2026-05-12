---
title: Relaciones y Cardinalidad
sidebar_label: 2. Relaciones
---

Las **relaciones** representan las asociaciones que existen entre las distintas entidades de nuestro modelo.

## Tipos de Relaciones por su Grado

El grado de una relación es el número de entidades que participan en ella:

- **Binarias**: Conectan dos entidades (es el tipo más común).
- **Reflexivas**: Una entidad se relaciona consigo misma (ej: un Empleado supervisa a otros Empleados).
- **Ternarias (o grado N)**: Involucran a tres o más entidades simultáneamente.

## Cardinalidad

La cardinalidad indica el número de instancias de una entidad que pueden estar asociadas con instancias de otra entidad.

### Relación 1:1 (Uno a Uno)
Cada instancia de A se relaciona con una sola instancia de B, y viceversa.
*Ejemplo: Un `PAÍS` tiene una sola `CAPITAL`.*

### Relación 1:N (Uno a Muchos)
Una instancia de A puede relacionarse con muchas de B, pero cada instancia de B se relaciona con una sola de A.
*Ejemplo: Un `CLIENTE` puede realizar muchos `PEDIDOS`, pero un pedido pertenece a un solo cliente.*

### Relación N:M (Muchos a Muchos)
Muchas instancias de A pueden relacionarse con muchas de B.
*Ejemplo: Un `ESTUDIANTE` se matricula en muchas `ASIGNATURAS`, y una asignatura tiene muchos estudiantes.*

## Participación

Define si la existencia de una instancia depende de estar relacionada con otra:

- **Total (Obligatoria)**: Todas las instancias de la entidad deben participar en la relación.
- **Parcial (Opcional)**: No todas las instancias tienen por qué participar.

:::info[Representación]
En los diagramas E-R clásicos, la participación total se suele representar con una línea doble conectando la entidad con la relación.
:::
