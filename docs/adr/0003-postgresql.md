# ADR-0003: PostgreSQL como base de datos

- **Estado:** Aceptada
- **Fecha:** 2026-11-30

## Contexto
El dominio financiero exige integridad transaccional (ACID) y consultas relacionales con filtros y agregaciones.

## Alternativas consideradas
1. PostgreSQL: relacional, ACID, tipos numéricos exactos, muy buen soporte en Spring.
2. MySQL: válida, con menos funciones avanzadas.
3. MongoDB: flexible, pero menos adecuada para integridad entre cuentas y transacciones.

## Decisión
PostgreSQL, versionado con Flyway y levantado con Docker Compose en local.

## Consecuencias
- (+) Integridad y transacciones robustas.
- (+) Migraciones reproducibles.
- (−) Requiere Docker o una instalación local para desarrollar.
