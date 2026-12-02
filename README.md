# Proyecto de Simulación: Atención en Complejo Cinematográfico (Grupo 4)

## 1. Descripción del Proyecto
Modelamiento, validación estadística y optimización de dotación de cajas en las áreas de **Boletería** y **Confitería** de un complejo cinematográfico, evaluando el cumplimiento del estándar de nivel de servicio (**SLA ≤ 2,0 minutos** de espera promedio en cola) mediante cuatro enfoques complementarios:

1. **Modelo Teórico Analítico:** Cálculo exacto en régimen estacionario mediante Teoría de Colas (Erlang).
2. **Simulación en Tiempo Continuo en Excel:** Modelamiento continuo mediante Transformada Inversa ($X = F^{-1}(U)$ sobre distribuciones Exponencial y Triangular), reloj continuo y trazabilidad paso a paso de algoritmos generadores (ventana de 30 minutos).
3. **Simulación en Python (Google Colab):** Simulación computacional en tiempo continuo de 8 horas (480 min, 30 réplicas) bajo fila única compartida (*Snake Line*) y pruebas estadísticas de validación.
4. **Simulación en Rockwell Arena 16:** Modelamiento gráfico de 8 horas (480 min, 30 y 100 réplicas) con colas paralelas separadas por caja (`min NQ`) y reglas de rechazo (*balking* > 10).

## 2. Estructura de Archivos del Entregable
* `01_INFORME.pdf` — Informe técnico final del proyecto con desarrollo metodológico, análisis y conclusiones.
* `02_DATOS_EXEL.xlsx` — Respaldo de datos de entrada, parámetros teóricos calibrados y distribuciones del sistema.
* `03_SIMULACIÓN_EXEL.xlsx` — Libro de simulación continua agrupado por hojas con enlaces y programación dinámica basada casi en su totalidad en fórmulas, algoritmos generadores (LCG y Cuadrados Medios), transformada inversa analítica y supuestos operativos explicitados en cada hoja.
* `04_CODIGO_PYTHON.ipynb` — Cuaderno de Google Colab / Jupyter con la simulación de 8 horas, intervalos de confianza, pruebas *t* y gráficos comparativos.
* `05_Input_Analyzer_100REP.out` — Reporte de resultados (`Output Summary`) generado por Rockwell Arena para la corrida de 100 réplicas × 480 minutos.
* `06_ARENA.doe` — Archivo ejecutable del modelo de simulación construido en Rockwell Arena 16.
* `07_ANEXOS.xlsx` — Cuadro comparativo técnico consolidado entre los cuatro enfoques (Teórico, Excel, Python y Arena) y anexos complementarios.
* `README.md` — Guía de navegación, decisiones de modelamiento e instrucciones de ejecución de los archivos del proyecto.

## 3. Preguntas Clave y Decisiones de Modelamiento del Equipo
Durante el desarrollo y validación cruzada de los modelos, el equipo abordó y resolvió las siguientes interrogantes técnicas:

* **¿Por qué en Rockwell Arena el tiempo de espera promedio (1,17 min) es mayor que en Python (0,05 min) si ambos utilizan exactamente los mismos tiempos de llegada y servicio?**
  Porque en **Python** se modeló una **fila única compartida** (esquema *Snake Line*, donde el primer cliente libre pasa inmediatamente a cualquier cajero que se desocupe), mientras que en **Arena** se modelaron **colas paralelas separadas por cada caja** (`min NQ`). Cuando un cliente queda formado detrás de una atención larga en una caja individual, debe esperar aunque otra caja se libere segundos después; aun así, ambos enfoques cumplen holgadamente con el estándar de servicio (**SLA ≤ 2,0 minutos**).

* **¿Por qué se utilizó la condición `MN(NQ(...)) > 10` en los módulos de rechazo (*Balking*) de Arena?**
  Porque la función `NQ` mide la cantidad exacta de personas esperando en cada fila individual y la función `MN` extrae el mínimo entre todas las cajas activas de esa estación. Si incluso la fila más corta supera las 10 personas esperando, el modelo asume que el espectador percibe saturación y desiste de formarse, evitando colas infinitas irreales.

* **¿Por qué se escaló la simulación en Arena a 100 réplicas en lugar de ejecutar solo 1 o 30 réplicas?**
  Porque una única corrida depende de la variabilidad aleatoria de una sola jornada. Al escalar de 30 a **100 réplicas independientes** de 480 minutos, se redujo el ancho del intervalo de confianza al 95 % (*Half-Width*) en más de un **42 %**, garantizando precisión estadística sólida en los indicadores de desempeño.

## 4. Instrucciones de Ejecución
* **Excel (`02_DATOS_EXEL.xlsx`, `03_SIMULACIÓN_EXEL.xlsx`, `07_ANEXOS.xlsx`):** Abrir en Microsoft Excel con el cálculo automático habilitado. Cada hoja expone los supuestos aplicados y sus enlaces dinámicos.
* **Python (`04_CODIGO_PYTHON.ipynb`):** Abrir en Google Colab o Jupyter Notebook y seleccionar *Entorno de ejecución → Ejecutar todas* (requiere `numpy`, `pandas`, `scipy`, `matplotlib`).
* **Rockwell Arena (`06_ARENA.doe`):** Abrir en Arena 16 o superior (`Run → Setup`: 100 réplicas × 480 minutos, `Base Time Units: Minutes`) y presionar **F5** para ejecutar y generar la salida reportada en `05_Input_Analyzer_100REP.out`.

## 5. Conclusión Principal
La validación cruzada entre los cuatro enfoques demuestra que el escenario base (`3 Boletería / 4 Confitería`) presenta sobre-dimensionamiento en horario regular. Reducir la dotación a **4 cajas activas (`2 Boletería / 2 Confitería`)** equilibra la ocupación de los servidores en torno al **48 % – 50 %**, mantiene la espera promedio bajo **0,50 minutos** (cumpliendo con holgura el **SLA ≤ 2,0 min**) y representa un ahorro del **42,9 %** en puestos de atención.