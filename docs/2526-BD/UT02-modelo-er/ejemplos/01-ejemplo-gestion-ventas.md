---
title: Ejemplo de Gestión de Ventas
sidebar_label: Ejemplo Ventas
---

En este ejemplo vamos a modelar una pequeña base de datos para una tienda que necesita gestionar sus ventas.

## Enunciado

La tienda quiere guardar información de sus **productos** (código, nombre y precio) y de sus **clientes** (DNI, nombre, apellidos y dirección). Un cliente puede comprar varios productos, y un producto puede ser comprado por varios clientes. Es necesario registrar la **fecha** en la que se realiza cada compra.

## Diagrama Entidad-Relación

A continuación, representamos el modelo utilizando un diagrama de Mermaid:

```mermaid
erDiagram
    CLIENTE ||--o{ COMPRA : realiza
    PRODUCTO ||--o{ COMPRA : es_comprado
    
    CLIENTE {
        string dni PK
        string nombre
        string apellidos
        string direccion
    }
    
    PRODUCTO {
        string codigo PK
        string nombre
        float precio
    }
    
    COMPRA {
        date fecha
        int cantidad
    }
```

## Análisis del Modelo

1.  **Entidades**: Hemos identificado `CLIENTE` y `PRODUCTO` como entidades principales.
2.  **Relación N:M**: Como un cliente compra muchos productos y un producto es comprado por muchos clientes, tenemos una relación "Muchos a Muchos".
3.  **Atributos en la relación**: La `fecha` y la `cantidad` no pertenecen ni al cliente ni al producto por separado, sino al acto de la `COMPRA`. Por eso aparecen como atributos de la relación (o entidad asociativa).

:::tip[Mermaid en Docusaurus]
Docusaurus permite renderizar diagramas directamente desde bloques de código con la etiqueta `mermaid`. Esto facilita mantener la documentación actualizada sin necesidad de herramientas externas de dibujo.
:::
