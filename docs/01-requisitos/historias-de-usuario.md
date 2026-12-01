# Historias de usuario del MVP

Las historias describen quién necesita una funcionalidad, qué necesita y para qué. Sus criterios de aceptación permiten comprobar que la necesidad está cubierta.

Los identificadores RF enlazan con el [catálogo de requisitos funcionales](funcionales.md#catálogo).

## HU-01: Crear una cuenta

**Como** usuario **quiero** registrar una cuenta **para** separar mi dinero por lugar.

**Requisitos relacionados:** RF-01, RF-02, RF-03 y RF-09.

### Criterios de aceptación

- Dado un nombre, un tipo (`EFECTIVO`, `BANCO`, `TARJETA`) y una moneda válida, cuando creo la cuenta, entonces queda registrada con saldo cero.
- El nombre no puede estar vacío.
- No se permiten dos cuentas con el mismo nombre.

## HU-02: Registrar un ingreso

**Como** usuario **quiero** registrar un ingreso **para** reflejar el dinero que entra.

**Requisitos relacionados:** RF-04, RF-06 y RF-08.

### Criterios de aceptación

- Dado un monto positivo y una cuenta existente, cuando registro el ingreso, entonces se crea la transacción.
- El saldo de la cuenta aumenta en ese monto.
- No se permiten montos con más de 2 decimales.

## HU-03: Registrar un gasto

**Como** usuario **quiero** registrar un gasto **para** conocer en qué se va mi dinero.

**Requisitos relacionados:** RF-05, RF-06, RF-07 y RF-08.

### Criterios de aceptación

- Dado un monto positivo y una cuenta existente, cuando registro el gasto, entonces se crea la transacción.
- El saldo de la cuenta disminuye en ese monto.
- No se permiten montos con más de 2 decimales.
- La categoría debe ser de tipo gasto.

## HU-04: Consultar el saldo de una cuenta

**Como** usuario **quiero** ver el saldo de una cuenta **para** saber cuánto tengo disponible.

**Requisitos relacionados:** RF-08, RF-09 y RF-10.

### Criterios de aceptación

- El saldo es la suma de ingresos menos la suma de gastos de la cuenta.
- Una cuenta sin transacciones tiene saldo cero.
- Si la cuenta no existe, se responde con error 404.

## HU-05: Listar transacciones con filtros

**Como** usuario **quiero** filtrar mis transacciones **para** revisar un periodo o una categoría.

**Requisitos relacionados:** RF-11, RF-12 y RF-13.

### Criterios de aceptación

- Puedo filtrar por rango de fechas, categoría y cuenta.
- Los resultados se ordenan de la más reciente a la más antigua.
- Sin filtros, se devuelve el listado completo paginado.

## HU-06: Corregir una transacción

**Como** usuario **quiero** corregir un error **para** mantener mis saldos correctos.

**Requisitos relacionados:** RF-14, RF-15 y RF-16.

### Criterios de aceptación

- Las transacciones **no se editan ni se borran**.
- La corrección se hace con una **transacción compensatoria** que referencia a la original.
- Una transacción solo puede ser compensada una vez.

## HU-07: Gestionar categorías

**Como** usuario **quiero** tener categorías de ingreso y de gasto **para** clasificar mis movimientos.

**Requisitos relacionados:** RF-17 y RF-18.

### Criterios de aceptación

- Cada categoría tiene nombre y tipo (`INGRESO` o `GASTO`).
- No se permiten dos categorías con el mismo nombre y tipo.
