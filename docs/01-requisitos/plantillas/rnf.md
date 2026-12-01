# RNF-XX: Título corto del requisito no funcional

> Plantilla: copiar y completar para documentar un atributo de calidad o una restricción verificable. Los ejemplos entre corchetes son orientativos; no son compromisos del MVP.

- **Estado:** Propuesto | Validado | Retirado
- **Categoría:** [Rendimiento, disponibilidad, seguridad, mantenibilidad, accesibilidad u otra].
- **Prioridad:** Alta | Media | Baja
- **Origen:** Necesidad, documento o persona que solicita la condición.
- **Alcance:** Operaciones, componentes o entorno a los que aplica.
- **Relaciones:** RF-XX, HU-XX o ADR-XXXX (añadir enlaces; indicar «No aplica» si corresponde).

## Enunciado

El sistema debe [cumplir un atributo de calidad o una restricción] con [umbral o condición objetiva] bajo [condiciones de operación].

## Justificación

¿Qué necesidad cubre y qué consecuencia tendría incumplirlo?

## Condiciones y medida de cumplimiento

- **Escenario:** Qué sucede o qué operación se evalúa.
- **Entorno:** Recursos disponibles, configuración y servicios externos relevantes.
- **Carga y datos:** Concurrencia, volumen de datos y duración, cuando corresponda.
- **Métrica o condición comprobable:** Qué se mide o inspecciona [p. ej., percentil 95 del tiempo de respuesta].
- **Objetivo:** Valor y unidad, o condición binaria de cumplimiento [p. ej., p95 ≤ X ms].
- **Exclusiones:** Casos a los que no aplica, si existen.

## Verificación

- **Método y herramienta:** Cómo se realizará la medición, prueba o inspección.
- **Procedimiento:** Pasos y condiciones necesarios para repetir la comprobación.
- **Criterio de aceptación:** Resultado que determina si el requisito se cumple.
- **Evidencia:** Informe, medición, prueba o enlace que demuestra el resultado.

## Referencias

- Documentos de origen y decisiones de arquitectura relacionadas.

> Asignar un ID estable y no reutilizar identificadores retirados. Evitar expresiones como «rápido», «seguro» o «fácil de mantener» sin una condición objetiva de cumplimiento. Un requisito de calidad puede originar un ADR; el requisito expresa la condición exigida y el ADR registra la solución elegida.
