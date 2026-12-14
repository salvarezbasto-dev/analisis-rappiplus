# Análisis de RappiPlus

Analizamos el desempeño de RappiPlus, un servicio de e-commerce con operaciones en Colombia, México y Argentina, para evaluar su rentabilidad, comprender el comportamiento de sus usuarios y determinar si los cambios en la interfaz del checkout generan un impacto en la conversión.

El proyecto integra análisis de datos con Python, consultas SQL, pruebas estadísticas y visualización en Tableau para transformar datos en insights y recomendaciones de negocio.

# Objetivo del proyecto

- Evaluar la rentabilidad del negocio a partir de sus ingresos, costos y gastos de marketing.
- Identificar oportunidades de mejora en el funnel de conversión.
- Analizar la retención de usuarios mediante cohortes.
- Evaluar el impacto de cambios en el producto mediante un experimento A/B.
- Comunicar los resultados mediante dashboards interactivos para facilitar la toma de decisiones.

# Datasets utilizados

**Análisis comercial y financiero (CSV):**

- `rappiplus_orders_raw.csv`: información de 24.600 pedidos, incluyendo usuarios, fechas, países, productos, cantidades, precios, descuentos e ingresos.
- `rappiplus_catalog.csv`: catálogo de productos con información sobre categorías, proveedores y costos.
- `rappiplus_marketing_spend.csv`: inversión en marketing por canal, país, campaña y fecha.

**Análisis de comportamiento de usuarios (SQL):**

- `events`: eventos registrados durante la navegación de los usuarios en la plataforma.
- `users`: información de los usuarios, incluyendo fecha de registro, país, dispositivo y tipo de plan.
- `user_activity`: actividad de los usuarios después de su registro, utilizada para calcular la retención.

**Experimento A/B:**

- `experiment_checkout_ui.csv`: resultados de un experimento que compara dos versiones de la interfaz del checkout, incluyendo conversiones, dispositivos, países y duración de las sesiones.

# Etapas del análisis

1. **Carga y limpieza de datos (Python):** exploración de los datasets, identificación de valores nulos, duplicados, inconsistencias y valores imposibles. Validación y exportación de los datos limpios.
2. **Análisis de rentabilidad (Python):** integración de pedidos y catálogo para calcular ingresos, costos, inversión en marketing, profit y principales KPIs comerciales.
3. **Funnel de conversión (SQL):** análisis de seis etapas del recorrido del usuario, desde la primera visita hasta la compra, para identificar puntos de abandono.
4. **Retención por cohortes (SQL):** segmentación de usuarios según su mes de registro y cálculo de retención semanal durante las primeras tres semanas.
5. **Experimento A/B (Python):** aplicación de una prueba z de dos proporciones para evaluar si los cambios en la interfaz del checkout afectan la tasa de conversión.
6. **Visualización (Tableau):** construcción de dos dashboards para comunicar los resultados financieros y comerciales del negocio.

# Principales hallazgos

💰 **Rentabilidad del negocio**

RappiPlus presenta resultados positivos durante el período analizado:

- **Ingresos totales (Revenue):** 51,84 millones.
- **Costos totales (productos + marketing):** 45,95 millones.
- **Profit:** 5,89 millones.
- **Margen de rentabilidad:** 11,35%.
- **Inversión en marketing:** 2,87 millones.
- **Ticket promedio:** 2.107,17.
- **Cantidad promedio de productos por pedido:** 7,2.

El negocio es rentable, aunque existe una oportunidad para seguir optimizando los costos y la inversión en marketing.

🛒 **Funnel de conversión**

Analizamos seis etapas del recorrido de los usuarios:

1. `first_visit`
2. `select_item`
3. `add_to_cart`
4. `begin_checkout`
5. `add_payment_info`
6. `purchase`

- La conversión final es del **80,04%** respecto a los usuarios que llegan a la primera etapa.
- La mayor caída ocurre entre `begin_checkout` y `add_payment_info`, donde aproximadamente el 13,3% de los usuarios abandona el proceso.
- Identificamos una inconsistencia: hay más usuarios en `add_to_cart` que en `select_item`, lo que podría indicar que algunos usuarios se saltan una etapa o que existe un problema en la captura de eventos.

Esto sugiere una oportunidad para investigar y optimizar el proceso de checkout, especialmente en el paso de ingreso de información de pago.

🔁 **Retención por cohortes**

Analizamos la retención semanal de usuarios agrupados según su mes de registro.

- La retención durante las primeras tres semanas se mantiene aproximadamente entre el **40% y el 44%**.
- No se observan diferencias drásticas entre las cohortes analizadas.
- La retención se mantiene relativamente estable durante el período estudiado.

Esto permite establecer una línea base para monitorear el comportamiento de los usuarios y evaluar futuras iniciativas de fidelización.

🧪 **Experimento A/B: interfaz del checkout**

Evaluamos si una modificación en la interfaz del checkout generaba diferencias en la tasa de conversión.

- Grupo de control: 4.965 usuarios y 779 conversiones.
- Grupo de tratamiento: 5.035 usuarios y 820 conversiones.
- Aplicamos una prueba z de dos proporciones con un nivel de significancia de 0,05.
- Resultado: z = -0,81; p = 0,416.

No encontramos evidencia de una diferencia estadísticamente significativa entre las dos versiones. Por lo tanto, no podemos concluir que el cambio en la interfaz haya mejorado la conversión.

💡 **Recomendaciones**

- Investigar el abandono entre `begin_checkout` y `add_payment_info` para identificar posibles fricciones durante el proceso de pago.
- Auditar la captura de eventos del funnel para resolver inconsistencias entre las etapas de navegación.
- Monitorear la retención semanal como indicador del comportamiento de los usuarios y establecer estrategias para mejorarla.
- Antes de implementar cambios en la interfaz del checkout, realizar nuevas pruebas que permitan identificar mejoras estadísticamente significativas.
- Continuar monitoreando los KPIs de rentabilidad, especialmente el margen y el gasto en marketing por canal.

# Dashboards en Tableau

El proyecto incluye dos dashboards interactivos publicados en Tableau Public:

- **[Overview Ejecutivo](https://public.tableau.com/views/sprint-12proyecto-final/Overview?:language=en-US&:display_count=n&:origin=viz_share_link):** visualización de los principales KPIs de ingresos, rentabilidad, marketing y desempeño comercial.
- **[Detalle / Drill-through](https://public.tableau.com/views/sprint-12proyecto-final/Detalle?:language=en-US&:display_count=n&:origin=viz_share_link):** exploración detallada de pedidos y productos, con filtros y posibilidad de profundizar en los resultados.

# Herramientas utilizadas

- **Python:** pandas, Matplotlib y statsmodels.
- **SQL:** consultas con CTEs, funciones de ventana, agregaciones y análisis de cohortes.
- **Estadística:** prueba z de dos proporciones.
- **Visualización:** Tableau Public.
- **Entorno:** Jupyter Notebook.

# Cómo ejecutar el notebook

Se necesita Python 3 y Jupyter Notebook o JupyterLab.

Instalar las dependencias con:

```bash
pip install pandas matplotlib sqlalchemy psycopg2-binary statsmodels jupyter
```

El notebook carga los datasets comerciales desde URLs públicas y utiliza una conexión PostgreSQL para consultar las tablas `events`, `users` y `user_activity`.

Para ejecutar el análisis:

1. Descargar o clonar este repositorio.
2. Instalar las dependencias.
3. Configurar las credenciales de acceso a PostgreSQL mediante variables de entorno.
4. Abrir el archivo `.ipynb` en Jupyter Notebook.
5. Ejecutar las celdas en orden.

**Nota:** el acceso a la base de datos PostgreSQL requiere credenciales y permisos válidos. Los dashboards pueden consultarse directamente en Tableau Public mediante los enlaces anteriores.
