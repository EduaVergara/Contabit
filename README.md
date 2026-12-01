# Contabit

API REST para registrar cuentas y transacciones personales y conocer en qué se va el dinero.

> **Estado:** 📝 Fase de documentación (aún sin código).

## ¿Por qué existe?

Es un proyecto de aprendizaje de **arquitectura de software**. El dominio es sencillo a propósito para que el esfuerzo se vaya a las decisiones de diseño: cada etapa del proyecto añade una funcionalidad que justifica un nuevo patrón o tecnología.

## Stack

- Java + Spring Boot
- PostgreSQL
- Flyway (migraciones)
- Docker Compose (entorno local)

## Documentación

| Documento | Descripción |
|---|---|
| [Visión y alcance](docs/00-vision.md) | Problema, alcance del MVP y lo que queda fuera |
| [Requisitos funcionales](docs/01-requisitos/funcionales.md) | Comportamientos del MVP y su relación con las historias |
| [Historias de usuario](docs/01-requisitos/historias-de-usuario.md) | Necesidades del usuario y criterios de aceptación |
| [Plantilla de RF](docs/01-requisitos/plantillas/rf.md) | Formato para documentar requisitos funcionales |
| [Plantilla de RNF](docs/01-requisitos/plantillas/rnf.md) | Formato para documentar requisitos no funcionales verificables |
| [Glosario](docs/02-dominio/glosario.md) | Lenguaje ubicuo del dominio |
| [ADRs](docs/adr/) | Registro de decisiones de arquitectura |

## Licencia

[MIT](LICENSE)
