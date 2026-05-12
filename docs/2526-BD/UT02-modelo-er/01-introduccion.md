---
title: Introducción al Modelo E-R
sidebar_label: 1. Introducción
---

El **Modelo Entidad-Relación (E-R)** es una herramienta conceptual que nos permite representar de forma gráfica la estructura de una base de datos. Fue propuesto por Peter Chen en 1976 y sigue siendo el estándar para el diseño lógico de bases de datos.

## Concepto de Entidad

Una **entidad** es cualquier objeto, real o abstracto, sobre el cual queremos almacenar información en nuestra base de datos. 

:::info[Ejemplos de Entidades]
- **Objetos físicos**: Alumno, Profesor, Coche, Producto.
- **Objetos abstractos**: Asignatura, Pedido, Vuelo, Contrato.
:::

### Entidades Fuertes y Débiles

- **Entidades Fuertes (Regulares)**: Tienen existencia propia y no dependen de ninguna otra entidad para ser identificadas.
- **Entidades Débil**: Su existencia depende de una entidad fuerte. Por ejemplo, la entidad `EJEMPLAR` depende de la entidad `LIBRO`.

## Atributos

Los **atributos** son las propiedades o características que describen a una entidad.

- **Atributo Simple**: No se puede dividir (ej: Edad).
- **Atributo Compuesto**: Se puede desglosar en otros (ej: Dirección -> Calle, Número, CP).
- **Atributo Multivaluado**: Puede tener varios valores para una misma instancia (ej: Teléfonos).

## Claves Primarias (PK)

Toda entidad debe tener un atributo (o conjunto de ellos) que identifique de forma única a cada una de sus instancias. Este identificador se denomina **Clave Primaria** o *Primary Key*.

:::tip[Elección de la PK]
Una buena clave primaria debe ser:
1.  **Única**: No puede repetirse.
2.  **No nula**: Siempre debe tener un valor.
3.  **Inmutable**: No debería cambiar a lo largo del tiempo (ej: el DNI es mejor que el nombre).
:::
