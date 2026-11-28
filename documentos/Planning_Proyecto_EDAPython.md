# Planning Proyecto EDA con Python (22 nov – 22 dic 2026)

Objetivo: entregar el EDA con unos días de margen (21–22 dic) y dejar enero y febrero libres para el proyecto final (fecha límite del curso: 19 feb).
Ritmo propuesto: 4 sesiones por semana de ~2 h (≈ 32 h en total).

## Estructura del repo (ya creada)

```
Proyecto_EDA_Python/
├── datos/
│   ├── originales/   # CSV y Excel tal cual, sin tocar
│   └── procesados/   # datos limpios (semana 2)
├── notebooks/        # 01_limpieza_bank.ipynb, etc.
├── documentos/       # enunciado en Word, planning, informe final
└── README.md
```

Rama principal: `master`. Trabajar siempre con el notebook de `notebooks/`.
Ruta de lectura en el notebook: `pd.read_csv('../datos/originales/bank-additional.csv')`.

## Estado actual

Hecho:
- Renombrado de columnas, minúsculas y `_` en lugar de `.`/`-`.
- `age` a Int64, `date` a datetime, comas decimales a punto en 4 columnas.
- "Traducción" de `default`, `housing`, `loan`; `poutcome` en minúsculas.
- **Sesión 1 (28 nov): repo reestructurado, README con esqueleto, notebook movido y duplicado eliminado.**
- **Sesión 2 (28 nov): `id_` conservada y renombrada a `id`, `subscribed` corregido, `contact_month` y `contact_year` creadas, Excel cargado en `customers_df`. Verificado: (43000, 23) y los 43.000 `id` están en el Excel.**

Detalles pendientes (resolver en S3):
1. Las notas de `Housing` dicen `no_mortgage` / `mortgage`, pero el código usa `no_housing_loan` / `housing_loan`.
2. Anotar en el markdown que `id` se conserva porque es la clave para unir con el Excel (columna `ID`).
3. Reiniciar y "Run All" antes del próximo push (numeración de celdas con saltos).

Pendiente de los requisitos del Word: unir los dos datasets, tratar nulos y duplicados, análisis descriptivo, visualizaciones, informe, README completo.

Datos útiles ya comprobados:
- CSV: 43.000 filas, sin duplicados exactos ni `id` repetidos. Hay 16 filas iguales en todo salvo el `id` (se conservan). `Unnamed: 0` tiene 1.968 repetidos (se descarta correctamente).
- Excel: 3 hojas (2012: 20.115; 2013: 8.965; 2014: 14.090) = 43.170 filas, 170 clientes que no están en el CSV.
- Todos los `id` del CSV existen en la columna `ID` del Excel.
- Nulos en el CSV: `euribor3m` 21,5 %, `default` 20,9 %, `age` 11,9 %, `education` 4,2 %, `housing`/`loan` 2,4 %, `cons.price.idx` 1,1 %, `job` 0,8 %, `date` 0,6 %, `marital` 0,2 %.
- `default`: 34.016 "0", solo 3 "1" y 8.981 nulos → aporta casi nada.
- `pdays` = 999 en el 96,3 % (41.412). **No siempre significa "no contactado antes"**: 4.309 de ellos tienen `previous` > 0 (todos con `poutcome` = failure).
- `duration` = 0 en 4 casos (todos "no"). `contacted_campaign`: máximo 56, 903 clientes con más de 10. `age`: de 17 a 98.
- Variable objetivo: 4.844 "yes" frente a 38.156 "no" (11,3 %).
- `nr_employed` con decimales tiene sentido: está en miles de empleados.

## Semana 1 (23 nov – 6 dic, ajustada): terminar limpieza básica
- [x] S1 (1,5 h) Reestructurar el repo y crear README base. **Hecho el 28 nov.**
- [x] S2 (2 h) Conservar `id_` (renombrada a `id`), corregir `subscribed`, crear `contact_month` y `contact_year`, Run All. **Hecho el 28 nov.**
- [ ] S3 (2 h) `pdays`: crear `previously_contacted` a partir de `previous` > 0 y sustituir 999 por nulo. Revisar valores únicos y rangos (`duration`, `contacted_campaign`, `age`, `default`, `num_employees`) y documentar las decisiones. Resultado esperado: (43000, 24).
- [ ] S4 (1,5 h) Notebook 1 (`01_limpieza_bank.ipynb`) limpio y con markdown explicativo. Commit.

## Semana 2 (30 nov–6 dic → hasta ~10 dic): Excel, unión y nulos
- [ ] S5 (2 h) Leer las 3 hojas con un bucle/comprensión de listas, añadir columna con el año de la hoja y concatenar (43.170 filas). Eliminar `Unnamed: 0` y limpiar tipos y nombres (`income`, `kidhome`, `teenhome`, `dt_customer`, `num_web_visits_month`, `ID` → `id`) en `customers_df`. Notebook 2.
- [ ] S6 (2 h) Merge por `id`: elegir `how` (recomendado `left` desde el banco) y justificar qué pasa con los 170 clientes sin match. Validar nº de filas tras el merge.
- [ ] S7 (2 h) Estrategia de nulos, columna por columna y justificada:
  - `euribor_3m` y `cons_price_idx`: los indicadores macro se repiten por periodo, así que se pueden rellenar con la combinación de `emp_var_rate`, `cons_conf_idx` y `num_employees` (`groupby` + `transform`).
  - `age`: mediana por `job`/`education` o dejar nulo y documentar.
  - `default`: valorar categoría "unknown" o descartar la columna.
  - `job`, `marital`, `education`, `housing`, `loan`, `date`: "unknown" o moda según el caso.
- [ ] S8 (1,5 h) Guardar `datos/procesados/bank_clean.csv` (y versión unida). Commit.

## Semana 3 (7–13 dic): análisis descriptivo
- [ ] S9 (2 h) Estadísticos (media, mediana, desviación, cuartiles) y frecuencias con `describe()`, `value_counts()`. Outliers (IQR) en `duration`, `contacted_campaign`, `income`.
- [ ] S10 (2 h) Tasa de suscripción por `job`, `education`, `marital`, `contact`, `poutcome`, mes y año (`groupby` + `agg`, `pivot_table`).
- [ ] S11 (2 h) Correlaciones (numéricas y con `subscribed` codificada 0/1), relación de `duration` con la suscripción, efecto de los indicadores macro.
- [ ] S12 (1,5 h) Variables del Excel: `income`, hijos, visitas web vs. suscripción; columnas nuevas (tramos de edad, de ingresos). Anotar 5–8 hallazgos clave.

## Semana 4 (14–20 dic): visualización, informe y README
- [ ] S13 (2 h) Gráficos con matplotlib/seaborn: distribución de edad, suscripción por categoría, evolución temporal, mapa de calor de correlaciones, boxplots de `duration` e `income`. Títulos, ejes y colores consistentes.
- [ ] S14 (2 h) Revisar gráficos (cada uno responde a una pregunta) y refactorizar: funciones reutilizables, sin celdas repetidas, `requirements.txt`.
- [ ] S15 (2,5 h) Informe: objetivo, datos, limpieza (decisiones y por qué), hallazgos con cifras, conclusiones y recomendaciones.
- [ ] S16 (2 h) README.md completo: propósito, estructura, cómo ejecutarlo, pasos seguidos, hallazgos + gráficos clave y enlace al informe.

## Margen y entrega (21–22 dic)
- Reiniciar kernel y ejecutar todos los notebooks de principio a fin sin errores.
- Comprobar: repo **público**, README, `datos/originales` y `datos/procesados`, carpeta `notebooks`.
- Revisar contra los criterios del Word: limpieza, listas/diccionarios/funciones, descriptivo, visualización, pandas (filtrado, agrupación, merge, columnas nuevas), código sin duplicidades, informe y README.
- Entregar la URL del repo.

## Si vas justa de tiempo
Recorta primero extras (más gráficos, columnas derivadas), no requisitos mínimos. Prioridad: limpieza + unión → descriptivo → 5–6 gráficos buenos → informe → README.