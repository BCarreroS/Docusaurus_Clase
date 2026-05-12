---
title: Actividades de Modelado E-R
sidebar_label: Actividades
---

Pon a prueba tus conocimientos con los siguientes ejercicios de modelado.

## Ejercicio 1: Gestión de Biblioteca

Diseña el modelo E-R para una biblioteca con los siguientes requisitos:
- Se deben guardar los **libros** (ISBN, título, año y editorial).
- Se deben guardar los **autores** (ID, nombre y nacionalidad). Un libro puede tener varios autores y un autor puede escribir varios libros.
- Se deben gestionar los **usuarios** (DNI, nombre, dirección y teléfono).
- Los usuarios realizan **préstamos** de libros. Es necesario saber la fecha de préstamo y la fecha de devolución.

## Ejercicio 2: Empresa de Logística

Modelar el sistema de una empresa de transportes:
- Los **camioneros** se identifican por DNI y tienen nombre, teléfono y dirección.
- Los **camiones** tienen matrícula, modelo y potencia.
- Un camionero puede conducir varios camiones a lo largo del tiempo, y un camión puede ser conducido por varios camioneros. Interesa guardar la fecha en la que un camionero conduce un camión.
- Los camioneros transportan **paquetes**. Cada paquete tiene un código, descripción y destinatario.

:::info[Consejo]
Para resolver estos ejercicios, identifica primero los sustantivos (posibles entidades) y los verbos (posibles relaciones) en el texto.
:::
