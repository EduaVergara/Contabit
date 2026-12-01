# Requisitos funcionales 

Los requisitos funcionales (RF) describen el comportamiento que debe ofrecer el sistema. Cada requisito tiene un identificador estable y un enunciado verificable.

Las necesidades del usuario y sus criterios de aceptación están en [Historias de usuario](historias-de-usuario.md). Un requisito puede apoyar varias historias y una historia puede necesitar varios requisitos.

## Catálogo

| ID | Requisito | Historias relacionadas |
|---|---|---|
| RF-01 | El sistema debe permitir registrar una cuenta con nombre, tipo (`EFECTIVO`, `BANCO` o `TARJETA`) y moneda válida. | [HU-01](historias-de-usuario.md#hu-01-crear-una-cuenta) |
| RF-02 | El sistema debe rechazar el registro de una cuenta cuyo nombre esté vacío. | [HU-01](historias-de-usuario.md#hu-01-crear-una-cuenta) |
| RF-03 | El sistema debe rechazar el registro de una cuenta cuyo nombre ya exista. | [HU-01](historias-de-usuario.md#hu-01-crear-una-cuenta) |
| RF-04 | El sistema debe permitir registrar un ingreso con monto positivo en una cuenta existente. | [HU-02](historias-de-usuario.md#hu-02-registrar-un-ingreso) |
| RF-05 | El sistema debe permitir registrar un gasto con monto positivo en una cuenta existente. | [HU-03](historias-de-usuario.md#hu-03-registrar-un-gasto) |
| RF-06 | El sistema debe rechazar el registro de ingresos y gastos cuyos montos tengan más de dos decimales. | [HU-02](historias-de-usuario.md#hu-02-registrar-un-ingreso), [HU-03](historias-de-usuario.md#hu-03-registrar-un-gasto) |
| RF-07 | El sistema debe rechazar el registro de un gasto cuya categoría no sea de tipo `GASTO`. | [HU-03](historias-de-usuario.md#hu-03-registrar-un-gasto) |
| RF-08 | El sistema debe permitir consultar el saldo de una cuenta calculándolo como la suma de sus ingresos menos la suma de sus gastos. | [HU-02](historias-de-usuario.md#hu-02-registrar-un-ingreso), [HU-03](historias-de-usuario.md#hu-03-registrar-un-gasto), [HU-04](historias-de-usuario.md#hu-04-consultar-el-saldo-de-una-cuenta) |
| RF-09 | El sistema debe devolver saldo cero para una cuenta sin transacciones. | [HU-01](historias-de-usuario.md#hu-01-crear-una-cuenta), [HU-04](historias-de-usuario.md#hu-04-consultar-el-saldo-de-una-cuenta) |
| RF-10 | El sistema debe responder con error HTTP 404 al consultar el saldo de una cuenta inexistente. | [HU-04](historias-de-usuario.md#hu-04-consultar-el-saldo-de-una-cuenta) |
| RF-11 | El sistema debe permitir listar transacciones filtrándolas por rango de fechas, categoría y cuenta. | [HU-05](historias-de-usuario.md#hu-05-listar-transacciones-con-filtros) |
| RF-12 | El sistema debe ordenar las transacciones listadas de la más reciente a la más antigua. | [HU-05](historias-de-usuario.md#hu-05-listar-transacciones-con-filtros) |
| RF-13 | El sistema debe devolver el listado completo de transacciones de forma paginada cuando no se indiquen filtros. | [HU-05](historias-de-usuario.md#hu-05-listar-transacciones-con-filtros) |
| RF-14 | El sistema debe impedir la edición y el borrado de transacciones registradas. | [HU-06](historias-de-usuario.md#hu-06-corregir-una-transacción) |
| RF-15 | El sistema debe permitir corregir una transacción mediante una transacción compensatoria que anule su efecto y referencie a la original. | [HU-06](historias-de-usuario.md#hu-06-corregir-una-transacción) |
| RF-16 | El sistema debe impedir que una transacción sea compensada más de una vez. | [HU-06](historias-de-usuario.md#hu-06-corregir-una-transacción) |
| RF-17 | El sistema debe permitir registrar categorías con nombre y tipo (`INGRESO` o `GASTO`). | [HU-07](historias-de-usuario.md#hu-07-gestionar-categorías) |
| RF-18 | El sistema debe rechazar el registro de una categoría cuya combinación de nombre y tipo ya exista. | [HU-07](historias-de-usuario.md#hu-07-gestionar-categorías) |

## Cómo documentar nuevos requisitos

Usar la [plantilla de RF](plantillas/rf.md) para definir el enunciado, el origen y la verificación de un nuevo requisito. Al incorporarlo al catálogo, asignar el siguiente identificador disponible y vincular las historias correspondientes; no reutilizar identificadores retirados.

Las reglas de negocio pueden expresarse aquí mediante el comportamiento que las hace cumplir, como el rechazo de un monto inválido. Los atributos de calidad y sus condiciones de medición se documentan con la [plantilla de RNF](plantillas/rnf.md).
