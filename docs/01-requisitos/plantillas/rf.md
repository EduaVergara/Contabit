# RF-XX: Título corto del requisito funcional

> Plantilla: copiar y completar para documentar un comportamiento del sistema. Mantener un comportamiento principal por requisito y un enunciado claro y verificable.

- **Estado:** Propuesto | Validado | Retirado
- **Prioridad:** Alta | Media | Baja
- **Origen:** Necesidad, historia, documento o persona que solicita el comportamiento.
- **Historias relacionadas:** HU-XX (añadir enlaces; indicar «No aplica» si corresponde).

## Enunciado

El sistema debe [acción observable] [sobre qué información] [bajo qué condición, si aplica].

## Reglas y condiciones

- Precondiciones necesarias para ejecutar la operación.
- Datos obligatorios y reglas de negocio aplicables; enlazar su definición si ya existe.
- Resultado esperado ante datos inválidos o situaciones de error.

## Criterios de aceptación

- Dado [contexto válido], cuando [acción], entonces [resultado observable].
- Dado [condición inválida], cuando [acción], entonces [rechazo o respuesta esperada].

## Verificación

- **Método:** Prueba unitaria, de integración, de API o revisión manual, según corresponda.
- **Evidencia:** Caso de prueba, resultado o enlace que demuestra el cumplimiento.

## Referencias

- Requisitos relacionados, reglas del dominio o ADR pertinentes.

> Al incorporarlo a [funcionales.md](../funcionales.md), usar el siguiente ID disponible y conservar la relación con las historias. Si los criterios ya están documentados en una historia, enlazarlos para evitar mantener dos copias. No reutilizar identificadores retirados.
