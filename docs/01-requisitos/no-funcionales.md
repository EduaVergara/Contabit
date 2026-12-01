# Requisitos no funcionales 

Los requisitos no funcionales (RNF) describen el comportamiento que el sistema debe tener predeterminadamente. Cada requisito tiene un identificador estable y un enunciado verificable.

## Catálogo

|RNF-01| El sistema debe almacenar el cifrado de contraseñas y claves personales del usuario con hash mediante una funcion especifica para contraseñas.

### Condiciones de aplicación

Aplica al crear o cambiar una contraseña, en todos los entornos.

### Verificación

Revisar la función y su configuración, e implementar pruebas
de integración que comprueben que los valores persistidos son
hashes verificables mediante esa función.