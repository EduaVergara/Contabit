# Guía de contribución

## Flujo de trabajo

- Desarrollo **trunk-based**: `main` protegida y ramas cortas por funcionalidad (`feat/registrar-gasto`).
- Todo cambio entra por Pull Request, aunque se trabaje en solitario.

## Commits

Se usa [Conventional Commits](https://www.conventionalcommits.org/es/):

- `feat:` nueva funcionalidad
- `fix:` corrección de errores
- `docs:` cambios en documentación
- `refactor:` cambios internos sin alterar comportamiento
- `test:` pruebas
- `chore:` tareas de mantenimiento

## Decisiones de arquitectura

Toda decisión importante se documenta con un ADR en `docs/adr/` usando la plantilla `0000-plantilla.md`.
