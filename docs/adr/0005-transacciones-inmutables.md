# ADR-0005: Transacciones inmutables con correcciones compensatorias

- **Estado:** Aceptada
- **Fecha:** 2026-11-30

## Contexto
Editar o borrar transacciones hace perder el historial y complica la auditoría.

## Alternativas consideradas
1. Permitir editar y borrar: simple, pero sin rastro.
2. Borrado lógico: conserva datos, pero las ediciones siguen sin trazabilidad.
3. Inmutables + transacción compensatoria, como un libro contable.

## Decisión
Las transacciones no se modifican. Los errores se corrigen con una transacción compensatoria que referencia a la original.

## Consecuencias
- (+) Auditabilidad completa.
- (+) Prepara el camino a event sourcing.
- (−) Más pasos para corregir un error y listados que deben mostrar las compensaciones.
