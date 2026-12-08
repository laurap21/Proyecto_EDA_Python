# Planning Proyecto EDA con Python

Objetivo: completar el EDA siguiendo los requisitos y criterios del enunciado (Word en `documentos/`), dividido en 16 sesiones de trabajo (≈ 32 h en total).

## Estructura del repo

```
Proyecto_EDA_Python/
├── datos/
│   ├── originales/   # CSV y Excel tal cual, sin tocar
│   └── procesados/   # datos limpios (S8)
├── notebooks/        # 01_limpieza_bank.ipynb, 02_analisis_descriptivo.ipynb
├── documentos/       # enunciado en Word, planning, informe final
├── .gitignore
└── README.md
```

Rama principal: `master`. Trabajar siempre con los notebooks de `notebooks/`.
Ruta de lectura en el notebook: `pd.read_csv('../datos/originales/bank-additional.csv')`.

## Estado actual

Hecho (S1–S7): limpieza del CSV y del Excel, unión de ambos y tratamiento de nulos, todo en `01_limpieza_bank.ipynb`:
- **Parte 1 (CSV):** columnas renombradas, tipos corregidos, `id` conservada, `subscribed` corregido, `contact_month`, `contact_year` y `previously_contacted` creadas, 999 de `pdays` a nulo, revisión de valores. Resultado: `bank_df` (43000, 24).
- **Parte 2 (Excel):** 3 hojas concatenadas con `sheet_year`, `Unnamed: 0` eliminada, nombres unificados, tipos, nulos, duplicados y rangos revisados. Resultado: `customers_df` (43170, 7).
- **Parte 3 (unión):** `merge` por `id` con `how='left'` y `validate='one_to_one'`; los 170 clientes del Excel sin contacto quedan fuera. Creada `customer_tenure_days`. Resultado: `merged_df` (43000, 31).
- **Parte 4 (nulos):** decisión justificada por columna (tabla abajo) y funciones `resumen_nulos` y `tasa_por_nulo`. Resultado: `clean_df` (43000, 31).

Pendiente de los requisitos del Word: guardar datos procesados, análisis descriptivo, visualizaciones, informe y README completo.

### Decisiones sobre nulos (S7)

| Columna | % nulos | Decisión |
|---|---|---|
| `default`, `job`, `marital`, `education`, `housing`, `loan` | 0,2–20,89 | Categoría `unknown` (en `default` y `education` el nulo se asocia con otra tasa de suscripción) |
| `cons_price_idx` | 1,10 | Valor de su periodo (`num_employees` + `cons_conf_idx`): dato real recuperado |
| `euribor_3m` | 21,53 | Mediana de su periodo |
| `age` | 11,91 | Se deja nulo (aleatorio; la mediana crearía un pico en 38 años) |
| `date` y derivadas | 0,58 | Se deja nulo (no reconstruible) |
| `pdays` | 96,31 | Se deja nulo ("no contactado antes", ya en `previously_contacted`) |

### Datos útiles ya comprobados
- CSV: 43.000 filas, sin duplicados exactos ni `id` repetidos. Hay 16 filas iguales en todo salvo el `id` (se conservan).
- Excel: 3 hojas (2012: 20.115; 2013: 8.965; 2014: 14.090) = 43.170 filas. `dt_customer` coincide con el año de la hoja en el 100 % de las filas.
- Variable objetivo: 4.844 "yes" frente a 38.156 "no" (**11,3 %**).
- `default`: solo 3 impagos; sin dato suscribe un 5,21 % frente al 12,86 % con dato.
- `duration` = 0 en 4 casos (todos "no"). `contacted_campaign`: máximo 56, 903 clientes con más de 10. `age`: de 17 a 98.
- **Indicadores económicos** (`emp_var_rate`, `cons_price_idx`, `cons_conf_idx`, `euribor_3m`, `num_employees`): son del país y dependen del periodo, no del cliente. Hay 26 periodos (combinaciones de `num_employees` + `cons_conf_idx`). Confirmado con el dataset público *Bank Marketing* (UCI), del que deriva este.
- **`date` no es coherente con los indicadores:** en un mismo día aparecen de 3 a 10 valores de `num_employees`, y los contactos se reparten por igual entre años y meses. La tasa de suscripción es plana por año (10,9–11,7 %) y por mes, pero varía del 3,1 % al 56,8 % según `num_employees`. **No se sacarán conclusiones temporales a partir de `date`; el momento se analizará con los indicadores.**

## Bloque 1: limpieza básica del CSV
- [x] S1 (1,5 h) Reestructurar el repo y crear README base.
- [x] S2 (2 h) Conservar `id_` (renombrada a `id`), corregir `subscribed`, crear `contact_month` y `contact_year`, Run All.
- [x] S3 (2 h) `pdays`: crear `previously_contacted` a partir de `previous` > 0 y sustituir 999 por nulo. Revisar valores únicos y rangos (`duration`, `contacted_campaign`, `age`, `default`, `num_employees`) y documentar las decisiones.
- [x] S4 (1,5 h) Notebook limpio y con markdown explicativo. Commit.

## Bloque 2: Excel, unión y nulos
- [x] S5 (2 h) Leer las 3 hojas con comprensión de listas, añadir `sheet_year` y concatenar (43.170 filas). Eliminar `Unnamed: 0` y limpiar tipos y nombres en `customers_df`.
- [x] S6 (2 h) Merge por `id` (`how='left'`, `validate='one_to_one'`), justificar los 170 clientes sin match, validar filas y nulos, crear `customer_tenure_days`.
- [x] S7 (2,5 h) Nulos columna por columna: comprobar si son aleatorios (`tasa_por_nulo`), categoría `unknown` para las categóricas, relleno por periodo de los indicadores económicos (`groupby` + `transform`), dejar nulos justificados en `age`, `date` y `pdays`. Tabla de decisiones y resumen de la Parte 4.
- [ ] S8 (1 h) Guardar `clean_df` en `datos/procesados/bank_customers_clean.csv`. Comprobar que se lee bien (al leer el CSV, convertir `date` y `dt_customer` con `parse_dates`). Restart + Run All y commit.

## Bloque 3: análisis descriptivo (notebook `02_analisis_descriptivo.ipynb`, que lee el procesado)
- [ ] S9 (2 h) Estadísticos (media, mediana, desviación, cuartiles) y frecuencias con `describe()` y `value_counts()`. Outliers (IQR) en `duration`, `contacted_campaign` e `income`: detectarlos y comentarlos.
- [ ] S10 (2 h) Tasa de suscripción por `job`, `education`, `marital`, `default`, `contact` y `poutcome` (`groupby` + `agg`, `pivot_table`), siempre con tamaño del grupo y comparada con el 11,3 %. Momento económico por `num_employees`/`euribor_3m` en lugar de mes y año.
- [ ] S11 (2 h) Correlaciones (numéricas y con `subscribed` codificada 0/1), relación de `duration` con la suscripción (solo se conoce tras la llamada: describirla, no presentarla como palanca) y efecto de los indicadores económicos.
- [ ] S12 (1,5 h) Variables del Excel: `income`, `kidhome`, `teenhome` y `num_web_visits_month` frente a suscripción; columnas nuevas (tramos de edad con tramo `unknown`, tramos de ingresos, antigüedad). Anotar 5–8 hallazgos clave con cifras.

## Bloque 4: visualización, informe y README
- [ ] S13 (2 h) 5–6 gráficos con matplotlib/seaborn: distribución de edad, suscripción por categoría, suscripción por periodo económico, mapa de calor de correlaciones, boxplots de `duration` e `income`. Títulos, ejes y colores consistentes.
- [ ] S14 (2 h) Revisar gráficos (cada uno responde a una pregunta) y refactorizar: funciones reutilizables (por ejemplo `tasa_suscripcion(df, columna)`), sin celdas repetidas, `requirements.txt`.
- [ ] S15 (2,5 h) Informe: objetivo, datos, limpieza (decisiones y por qué), hallazgos con cifras, conclusiones, recomendaciones y limitaciones (`date` no fiable, `default` casi sin impagos, `age` con 11,9 % de nulos, asociación no es causa).
- [ ] S16 (2 h) README.md completo: propósito, estructura, cómo ejecutarlo, pasos seguidos, hallazgos con gráficos clave y enlace al informe.

## Margen y entrega
- Reiniciar kernel y ejecutar todos los notebooks de principio a fin sin errores.
- Comprobar: repo **público**, README, `datos/originales` y `datos/procesados`, carpeta `notebooks`.
- Revisar contra los criterios del Word: limpieza, listas/diccionarios/funciones, descriptivo, visualización, pandas (filtrado, agrupación, merge, columnas nuevas), código sin duplicidades, informe y README.
- Entregar la URL del repo.

## Si vas justa de tiempo
Recorta primero extras (más gráficos, columnas derivadas), no requisitos mínimos. Prioridad: limpieza + unión → descriptivo → 5–6 gráficos buenos → informe → README.