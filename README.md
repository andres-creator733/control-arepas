# Control de Arepas · Binomial, Normal y Muestral

Aplicación web interactiva de Estadística y Probabilidad (Universidad Simón Bolívar, sede Cúcuta). Una arepería revisa su producción con tres experimentos:

| Experimento | Variable | Distribución |
| --- | --- | --- |
| Revisar n arepas y contar las defectuosas | X = número de defectuosas (discreta) | Binomial |
| Pesar una arepa al azar | X = peso en gramos (continua) | Normal |
| Tomar un lote de n arepas y promediar su peso | x̄ = peso promedio | Distribución muestral |

## Qué se puede hacer
- **Datos editables:** cambiar cualquier celda, agregar o borrar arepas, generar datos al azar y **cargar un Excel o CSV** (columna `Peso`; opcionales `Estado` y `Lote`). Todo se recalcula solo.
- **Binomial:** línea de producción animada con arepas reales de la tabla, calculadora paso a paso, los 5 criterios, tabla de la distribución.
- **Normal:** balanza que pesa arepas reales, curva con área arrastrable, comparación modelo vs. datos, regla 68-95-99,7 y aproximación normal a la binomial (±0,5).
- **Muestral:** todas las muestras de 5 arepas (como el ejemplo de clase), inspector de lotes con el teorema del límite central y calculadora con factor de corrección.
- **Tabla Z interactiva**, preguntas de práctica y resumen automático.

## Cómo usarla
Sube `index.html` a un repositorio de GitHub y activa **Settings → Pages → main / (root)**. También se puede abrir el archivo directamente en el navegador (para leer archivos .xlsx necesita internet; los .csv funcionan sin conexión).

`ejemplo_turno_tarde.xlsx` es un archivo de prueba para mostrar la carga de datos.
