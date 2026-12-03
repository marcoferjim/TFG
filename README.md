# Modelización del riesgo extremo de mercado en una cartera europea de aerolíneas durante la crisis de la COVID-19

Trabajo de Fin de Grado de Ingeniería Matemática, mención en Análisis Cuantitativo y Finanzas, Universidad CEU San Pablo.

El repositorio reúne el código y los resultados del análisis exploratorio del anteproyecto. El estudio examina cómo cambió el riesgo de mercado de una cartera de aerolíneas europeas durante la pandemia. Los notebooks utilizan precios diarios ajustados de Yahoo Finance entre 2012 y 2021 para IAG (`IAG.MC`), Lufthansa (`LHA.DE`) y Air France-KLM (`AF.PA`). La cartera asigna un tercio a cada acción, supone un rebalanceo diario sin costes de transacción y utiliza un importe de referencia de 100.000 € para expresar las pérdidas en euros.

## Notebooks y resultados

| Notebook | Contenido | Resultados |
| --- | --- | --- |
| [01 · Cartera, VaR y ES históricos](notebooks_fase1_2_Anteproyecto/01_cartera_aerolineas_var_es.ipynb) | Descarga y alinea los precios en las sesiones con datos de las tres compañías, construye la cartera y estima el valor en riesgo (VaR) y el déficit esperado (ES) históricos por periodo. | [Precios, retornos, tablas y gráficos](resultados_fase1/) |
| [02 · Diagnóstico estadístico y backtesting](notebooks_fase1_2_Anteproyecto/02_diagnostico_estadistico_aerolineas.ipynb) | Examina la normalidad de los retornos y la persistencia de la volatilidad, compara las estimaciones históricas con las basadas en la distribución normal y evalúa la cobertura del VaR con los contrastes de Kupiec y Christoffersen. | [Diagnósticos, gráficos y tablas de backtesting](resultados_fase2/) |

En las 254 sesiones de 2020, el VaR histórico diario al 99 % registró 9 excepciones con una ventana móvil de 250 sesiones (3,54 %) y 14 con una de 750 (5,51 %). En cada sesión, el umbral se estimó con las pérdidas observadas hasta el día anterior. El TFG plantea comparar el movimiento browniano geométrico con el modelo de salto-difusión de Merton y un modelo de dos regímenes de Markov. Esa comparación queda para la fase de modelización. [Tabla de cobertura de 2020](resultados_fase2/backtesting_cobertura_2020.csv).

## Ejecución local

Con Python instalado, clona el repositorio e instala las dependencias en tu entorno de trabajo.

```bash
git clone https://github.com/marcoferjim/TFG.git
cd TFG
python -m pip install jupyterlab numpy pandas scipy matplotlib statsmodels yfinance
python -m jupyterlab
```

En JupyterLab, abre el notebook que quieras ejecutar. Antes de ejecutar sus celdas, comprueba el directorio de trabajo con `%pwd`. Si apunta a `notebooks_fase1_2_Anteproyecto`, ejecuta `%cd ..` en una primera celda temporal para situar el kernel en la raíz de `TFG`. Hazlo en cada notebook, porque las rutas de entrada y salida se resuelven desde ese directorio.

- **Repetir el diagnóstico con los datos del repositorio.** Ejecuta directamente el notebook 02. Leerá el [CSV de precios ajustados publicado](resultados_fase1/precios_ajustados_2012_2021.csv).
- **Regenerar el análisis desde la descarga.** Ejecuta primero el notebook 01 y después el 02. El notebook 01 intenta descargar las cotizaciones mediante `yfinance` y sobrescribe el CSV local si la descarga tiene éxito. Si la descarga falla, utiliza el CSV existente. Yahoo Finance puede revisar sus ajustes históricos, por lo que una descarga nueva puede cambiar los resultados.
