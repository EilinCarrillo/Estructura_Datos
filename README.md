# Simulador de cajero automático (ATM) (Proyecto.py)

Simulador de un cajero automático bancario hecho en Python. Permite administrar clientes, hacer operaciones bancarias y detectar transacciones que podrían ser fraudulentas usando un modelo de inteligencia artificial.

Lo hice para practicar programación orientada a objetos y para probar cómo se puede aplicar machine learning a un problema real del sector financiero.

## Qué hace

- Registro y administración de clientes y cuentas.
- Autenticación con número de cuenta y PIN.
- Consulta de saldo, depósitos, retiros y transferencias.
- Historial de transacciones por cliente.
- Validaciones básicas: saldo insuficiente, datos inválidos, intentos fallidos.
- Análisis de cada transacción con IA para marcar las que parecen sospechosas.

## Cómo funciona la detección de fraude

Cada vez que se hace una operación, el sistema la evalúa con un modelo entrenado con datos de transacciones. Si el monto o el patrón se sale de lo normal, la operación se marca como sospechosa antes de procesarla.

## Tecnologías

- Python 3
- Programación orientada a objetos
- Librerías de machine learning y manejo de datos (ver `requirements.txt`)

## Cómo ejecutarlo

Necesitas tener Python 3.10 o superior instalado.

```bash
git clone https://github.com/tu-usuario/atm-simulator.git
cd atm-simulator

python -m venv venv
source venv/bin/activate    # en Windows: venv\Scripts\activate

pip install -r requirements.txt
python main.py
```

El programa se usa desde la terminal mediante un menú.

## Qué aprendí

- Organizar un proyecto en clases con responsabilidades separadas.
- Entrenar y usar un modelo de clasificación dentro de una aplicación.
- Manejar errores y validar datos en operaciones donde un fallo tiene consecuencias.

## Mejoras que me gustaría hacerle

- Cambiar el almacenamiento actual por una base de datos.
- Agregar pruebas unitarias.
- Hacer una interfaz gráfica.

## Autor
Eilin Carrillo estudiante de Ingeniería de Software LinkedIn:linkedin.com/in/eilin-alexandra-carrillo-quintero Correo: eilincarrillo06@gmail.com
