# ADR-0001: Registrar las decisiones de arquitectura

- **Estado:** Aceptada
- **Fecha:** 2026-11-30

## Contexto
El proyecto evolucionará por etapas y las decisiones de diseño se olvidan con el tiempo. Necesito saber por qué elegí algo cuando lo revise meses después.

## Alternativas consideradas
1. No documentar: cero esfuerzo, pero se pierde el razonamiento.
2. Wiki externa: cómoda, pero se desincroniza del código.
3. ADRs en Markdown dentro del repositorio.

## Decisión
Usar ADRs en `docs/adr/`, un archivo por decisión, numerados y con la plantilla `0000-plantilla.md`.

## Consecuencias
- (+) El razonamiento queda versionado junto al código.
- (+) Sirve como evidencia del proceso en el portafolio.
- (−) Requiere disciplina para escribirlos a tiempo.
