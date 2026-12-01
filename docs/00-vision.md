# Visión y alcance

## Problema

Llevar el control del dinero en varias cuentas (efectivo, banco, tarjeta) suele hacerse con hojas de cálculo o notas dispersas, y es difícil saber cuánto hay en cada cuenta y en qué categorías se va el gasto.

## Para quién

De momento, para mí (el autor). Es el primer usuario y el que valida si el sistema es útil.

## Objetivo del proyecto

1. **Producto:** una API para registrar cuentas y transacciones y consultar saldos.
2. **Aprendizaje:** practicar arquitectura de software haciendo evolucionar el sistema por etapas (capas → hexagonal → eventos → módulos/servicios).

## Alcance del MVP (Etapa 1)

- Registrar cuentas (efectivo, banco, tarjeta).
- Registrar transacciones (ingreso o gasto) con monto, fecha, descripción y categoría.
- Consultar el saldo de cada cuenta.
- Listar transacciones con filtros básicos (fecha y categoría).
- Interfaz gráfica (frontend o app móvil).
- Usuarios, autenticación y roles.

## Fuera del alcance (por ahora)

- Presupuestos y alertas.
- Transacciones recurrentes.
- Reportes avanzados.
- Importación de extractos bancarios.
- Multi-moneda y tasas de cambio.

## Criterio de éxito del MVP

Puedo crear una cuenta, registrar un ingreso y un gasto, ver el saldo correcto y listar mis transacciones filtradas, con pruebas automatizadas que lo respalden.

> Este documento es una hipótesis, no un contrato: se revisa al terminar cada etapa.
