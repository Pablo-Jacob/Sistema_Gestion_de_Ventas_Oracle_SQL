\# Sistema de Gestión de Ventas con PL/SQL



\## Descripción del proyecto



Este proyecto consiste en la implementación de un sistema básico de gestión de ventas utilizando Oracle SQL y PL/SQL. El objetivo es simular el registro de productos, ventas y el detalle de cada venta, aplicando cálculos automáticos de IVA y utilidad mediante procedimientos almacenados.



El sistema utiliza una estructura de base de datos compuesta por tablas de productos, encabezado de ventas y detalle de ventas. Además, se implementan procedimientos almacenados que permiten realizar cálculos automáticos cada vez que se registran ventas dentro del sistema.



Como parte del control de auditoría, también se incluyen tablas de bitácora para registrar cambios realizados en las tablas principales.



\## Objetivos



\- Diseñar un modelo relacional para la gestión de ventas.

\- Implementar procedimientos almacenados para cálculos automáticos.

\- Utilizar cursores en PL/SQL para recorrer registros de ventas.

\- Implementar una versión optimizada de cálculos sin utilizar cursores.

\- Registrar información en tablas de bitácora mediante triggers.



\## Tecnologías utilizadas



\- Oracle SQL

\- PL/SQL

\- Procedimientos almacenados

\- Cursores

\- Triggers

\- Modelo relacional de bases de datos



\## Estructura de la base de datos



El sistema está compuesto por las siguientes tablas principales:



\### Tabla productos

Almacena la información de los productos disponibles.



Campos principales:

\- id\_producto (PK)

\- descripcion

\- precio\_unitario



\### Tabla ventas\_enc

Representa el encabezado de cada venta.



Campos principales:

\- id\_venta (PK)

\- fecha

\- total



\### Tabla ventas\_det

Contiene el detalle de los productos vendidos en cada venta.



Campos principales:

\- id\_det (PK)

\- id\_venta (FK)

\- id\_producto (FK)

\- cantidad

\- iva

\- precio\_venta

\- utilidad



\## Bitácoras



Se implementan tablas de bitácora para registrar los cambios realizados en las tablas principales.



\### ventas\_enc\_bitacora

Guarda registros históricos del encabezado de ventas.



\### ventas\_det\_bitacora

Guarda registros históricos del detalle de ventas.



\## Procedimientos almacenados



Se implementan dos procedimientos principales:



\### calculos\_con\_cursor



Este procedimiento utiliza un cursor para recorrer cada registro del detalle de ventas y realizar los siguientes cálculos:



\- Precio de venta del producto

\- IVA correspondiente

\- Utilidad generada

\- Total de la venta



\### calculos\_sin\_cursor



Este procedimiento realiza los mismos cálculos utilizando operaciones SQL directas sin utilizar cursores, lo cual permite comparar diferentes enfoques de implementación.



\## Funcionalidades principales



\- Registro de productos

\- Registro de ventas

\- Registro del detalle de productos vendidos

\- Cálculo automático de IVA

\- Cálculo de utilidad por producto

\- Cálculo del total de la venta

\- Registro de cambios en bitácoras mediante triggers



\## Autor



Pablo Jacob  

Estudiante de Ingeniería en Sistemas de Información y Ciencias de la Computación

