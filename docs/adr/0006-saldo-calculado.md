# ADR-0006: Saldo calculado a partir de las transacciones

- **Estado:** Aceptada
- **Fecha:** 2026-11-30

## Contexto
El saldo se puede calcular sumando transacciones o almacenar y actualizar en cada movimiento.

## Alternativas consideradas
1. Calcular siempre: siempre correcto, más lento con muchas transacciones.
2. Almacenar y actualizar: rápido, pero riesgo de inconsistencia.
3. Calcular y cachear más adelante.

## Decisión
En el MVP se calcula siempre. Se reevaluará (caché o saldo materializado) cuando el rendimiento lo justifique.

## Consecuencias
- (+) Sin riesgo de saldos desincronizados.
- (−) Costo de cálculo creciente con el volumen de datos.
