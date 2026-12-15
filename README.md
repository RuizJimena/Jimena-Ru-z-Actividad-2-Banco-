# Sistema Bancario con Excepciones Personalizadas

Aplicación en Python orientada a objetos para gestionar cuentas bancarias y operaciones financieras utilizando una jerarquía de excepciones personalizadas del dominio bancario, encadenamiento de excepciones, estructura `try/except/else/finally`, registro con `logging` y menú interactivo por consola.

## Estructura del proyecto

* `excepciones.py`: Define la excepción base `BancoError` (con atributo `codigo`) y las excepciones específicas `SaldoInsuficienteError`, `CuentaNoEncontradaError`, `CuentaBloqueadaError`, `MontoInvalidoError` y `LimiteDiarioExcedidoError`.
* `banco.py`: Implementa `Movimiento`, `CuentaBancaria` (propiedad `saldo` de solo lectura, depósitos, retiros con validación de límite diario y saldo, consulta de saldo, bloqueo/desbloqueo e historial) y `Banco` (creación de cuentas, consulta, transferencias con `try/except/else/finally`, encadenamiento `raise ... from ...` y método de clase `total_cuentas()`).
* `main.py`: Contiene el menú interactivo en consola con las 8 opciones, captura específica de excepciones con mensajes amigables y registro mediante `logging`.
* `.vscode/settings.json`: Configuración básica del entorno para Visual Studio Code.

## Requisitos y ejecución

* **Python 3.10+** instalado en el equipo.

Para ejecutar el sistema desde la terminal o desde la terminal integrada de Visual Studio Code:

```bash
python3 main.py
