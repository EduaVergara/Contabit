# ADR-0004: Representar dinero con BigDecimal en un value object Money

- **Estado:** Aceptada
- **Fecha:** 2026-11-30

## Contexto
Necesitamos representar montos sin errores de redondeo.

## Alternativas consideradas
1. `double`: impreciso, descartado.
2. `long` en centavos: simple, pero limita monedas con distintos decimales.
3. `BigDecimal` encapsulado en `Money`: flexible, mayor verbosidad.

## Decisión
`BigDecimal` dentro de `Money`, con escala y redondeo explícitos, junto a la moneda.

## Consecuencias
- (+) Precisión garantizada.
- (+) Las reglas de dinero viven en un solo lugar.
- (−) Más código de conversión en persistencia y API.
