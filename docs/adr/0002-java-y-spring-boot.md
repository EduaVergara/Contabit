# ADR-0002: Usar Java y Spring Boot

- **Estado:** Aceptada
- **Fecha:** 2026-11-30

## Contexto
Necesito un stack con ecosistema maduro que cubra seguridad, persistencia, mensajería, caché y observabilidad, para practicar arquitectura en todas las etapas.

## Alternativas consideradas
1. Java + Spring Boot: estándar en backend empresarial, ecosistema completo.
2. Node.js + NestJS: rápido para prototipar, menos énfasis en patrones empresariales.
3. Kotlin + Spring Boot: más conciso, pero añade una curva de aprendizaje extra.

## Decisión
Java con Spring Boot.

## Consecuencias
- (+) Spring Data, Security, Modulith, Actuator y Cloud cubren las etapas previstas.
- (+) Alta demanda laboral.
- (−) Más verbosidad y configuración que otras opciones.
