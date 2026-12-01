# ADR-0007: Estructura de paquetes por capa técnica

- **Estado:** Aceptada
- **Fecha:** 2026-12-01

## Contexto
La Etapa 1 del proyecto es un monolito en capas (controller → service → repository). Hay que decidir cómo organizar los paquetes de Java para reflejar esa arquitectura de la forma más simple posible.

## Alternativas consideradas
1. **Por capa técnica** (`controller`, `service`, `repository`, `model`): refleja directamente la arquitectura en capas, es la estructura más conocida y la más simple de empezar.
2. **Por funcionalidad** (`account`, `transaction`, `category`) con capas dentro de cada una: límites de contexto más claros, pero añade complejidad que aún no se necesita.
3. **Por funcionalidad con subpaquetes hexagonales** (`api`, `application`, `domain`, `infrastructure`): corresponde a la Etapa 2, no a la 1.

## Decisión
En la Etapa 1 se organiza el código por capa técnica:

```
com.tunombre.contabit
├── controller   (endpoints REST)
├── service      (lógica de negocio)
├── repository   (acceso a datos con Spring Data JPA)
├── model        (entidades y value objects, ej. Money)
├── dto          (objetos de entrada y salida de la API)
├── exception    (excepciones y manejo de errores)
└── config       (configuración de Spring)
```

En la Etapa 2 se refactoriza a arquitectura hexagonal, y ese cambio queda documentado en un ADR nuevo que sustituirá a este.

## Consecuencias
- (+) La estructura refleja la arquitectura en capas y es fácil de entender.
- (+) Menos decisiones de diseño al empezar: el foco está en que el MVP funcione.
- (+) El refactor posterior a hexagonal se convierte en un ejercicio de aprendizaje con un "antes" y un "después" en el historial de Git.
- (−) Todas las funcionalidades comparten los mismos paquetes, así que los límites entre contextos no son visibles.
- (−) El paso a hexagonal y a Spring Modulith requerirá mover muchas clases.