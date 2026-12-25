# Proyecto EDA con Python

## Objetivo
Análisis exploratorio de las campañas telefónicas de un banco para ofrecer un depósito a plazo. Se busca identificar qué perfiles de cliente, qué características de la campaña y qué momentos económicos se asocian con una mayor o menor tasa de suscripción.

## Datos
- `datos/originales/bank-additional.csv`: datos de la campaña (43.000 filas/clientes).
- `datos/originales/customer-details.xlsx`: datos de clientes, en 3 hojas según el año de alta (2012, 2013, 2014).
- `datos/procesados/bank_customer_clean.csv`: tabla final, limpia y unida (43.000 filas y 31 columnas).

## Estructura del repositorio
```
Proyecto_EDA_Python/
├── datos/
│   ├── originales/                  # Archivos en bruto
│   └── procesados/                  # Datos limpios
├── documentos/                      # Enunciado, planning e informe
├── imagenes/                        # Gráficos
├── notebooks/
│   ├── 01_limpieza_bank.ipynb
│   ├── 02_analisis_descriptivo.ipynb
│   └── 03_factores_suscripcion.ipynb
├── README.md
└── requirements.txt
``` 
## Herramientas empleadas
1. **Python**: versión 3.14.
2. **Librerías**: pandas, NumPy y Matplotlib.
3. **Visual Studio Code**, con notebooks de Jupyter.

## Cómo ejecutarlo
Con las versiones de Python y las librerías instaladas: 
- Ejecutar los notebooks en orden: 01, 02 y 03.

## Proceso seguido
1. **Limpieza**: unificación de nombres, textos y tipos de datos.
2. **Unión de datasets**: las 3 hojas del Excel se unifican en una única tabla y se unen a la tabla de la campaña (csv) mediante el `id` del cilente.
3. **Tratamiento de nulos**: se estudia y analiza cada columna, tomando una decisión justificada para cada una de las variables.
4. **Análisis descriptivo**: estadísticos, frecuencias y valores atípicos.
5. **Factores asociados a la suscripción**: tasas por grupo, correlaciones y perfil del cliente.
5. **Visualización**: cuatro gráficos con los principales hallazgos.

## Principales hallazgos
- Solo se suscribe el **11,27%** de los clientes. 
- **El periodo económico es el factor más determinante**: se suscribe el 45,84% de los clientes contactados cuando el euríbor estaba por debajo del 1%, frente al 4,8% de clientes suscritos con el euríbor por encima del 4%
- **El éxito de la campaña anterior** se asocia con una tasa muy alta (65,32%).
- **Los contactados por móvil se suscriben más que los contactados por fijo**: 14,74% frente a 5,16%.
- **Insistir da poco resultado**: con una llamada se suscribe un 13,02% mientras que con más de 10, la tasa baja al 2,99%.

![Tasa de suscripción por periodo económico](imagenes/01_periodo_economico.png)


## Informe
La suscripción depende sobre todo del momento económico en que se contacta al cliente, y muchas diferencias entre perfiles se reducen al comparar dentro de un mismo periodo. Se recomienda al banco empezar por los clientes con éxito en la campaña anterior, contactar por móvil, limitar las llamadas por cliente y concentrar el esfuerzo en momentos favorables.

El informe completo del análisis se encuentra en: [informe](documentos/informe.md).