# Glosario (lenguaje ubicuo)

El código debe usar **exactamente** estos nombres.

| Término | Definición |
|---|---|
| **Cuenta** (`Account`) | Lugar donde se guarda dinero: efectivo, cuenta bancaria o tarjeta. Tiene nombre, tipo y moneda. |
| **Transacción** (`Transaction`) | Movimiento de dinero en una cuenta. Es inmutable una vez registrada. |
| **Ingreso** | Transacción que aumenta el saldo de una cuenta. |
| **Gasto** | Transacción que disminuye el saldo de una cuenta. |
| **Saldo** (`Balance`) | Dinero disponible en una cuenta: suma de ingresos menos suma de gastos. |
| **Categoría** (`Category`) | Clasificación de una transacción (ej. Comida, Transporte, Salario). Es de tipo ingreso o gasto. |
| **Dinero** (`Money`) | Value object que une un monto y una moneda, con escala y redondeo explícitos. |
| **Transacción compensatoria** | Transacción que corrige a otra anulando su efecto, sin modificar la original. |
| **Moneda** | Unidad monetaria de una cuenta (ej. COP, USD). |
| **Presupuesto** | Límite de gasto para una categoría en un periodo. *(Etapas futuras)* |

## Reglas generales

- El dinero nunca se representa con `double`.
- Una transacción pertenece a una sola cuenta.
- Toda corrección deja rastro mediante una transacción compensatoria.
