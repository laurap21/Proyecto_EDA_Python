# Informe: análisis de variables y tasa de suscripción

## 1. Objetivo

Un banco realizó campañas telefónicas para ofrecer a sus clientes un depósito a plazo. El objetivo de este análisis es identificar qué perfiles de cliente, qué características de la campaña y qué momentos económicos se asocian con una tasa de suscripción mayor o menor que la media.

## 2. Datos

Se han utilizado dos archivos:

- **`bank-additional.csv`**: datos de la campaña, con 43.000 clientes.
- **`customer-details.xlsx`**: datos de 43.170 clientes, repartidos en tres hojas según su año de alta (2012, 2013 y 2014).

Las dos tablas se han unido por el identificador del cliente (`id`), conservando todos los clientes de la campaña. Hay 170 clientes del Excel que no aparecen en ella y quedan fuera del análisis. La tabla final tiene **43.000 filas y 31 columnas**.

## 3. Limpieza de los datos

Se han unificado los nombres de las columnas, los textos y los tipos de dato, y se han eliminado las columnas que no aportaban información. En `pdays`, el valor 999 no era un número real de días, así que se ha sustituido por un nulo.

Antes de tratar los nulos, se ha comparado la tasa de suscripción de los clientes con y sin dato, para comprobar si la ausencia del dato aportaba información:

| Columna | % sin dato | Decisión | Motivo |
|---|---|---|---|
| `default`, `education` | 20,89 y 4,20 | Categoría `unknown` | Los clientes sin dato se suscriben de forma distinta al resto |
| `job`, `marital`, `housing`, `loan` | 0,20 a 2,39 | Categoría `unknown` | Mismo criterio para todas las categóricas |
| `cons_price_idx` | 1,10 | Valor de su periodo económico | Hay un único valor por periodo |
| `euribor_3m` | 21,53 | Mediana de su periodo económico | Dentro de cada periodo varía poco |
| `age` | 11,91 | Se deja nulo | Rellenarlo crearía un pico artificial en los 38 años |
| `date` y derivadas | 0,58 | Se deja nulo | No se puede reconstruir la fecha |
| `pdays` | 96,31 | Se deja nulo | No hay contacto previo registrado |

Los valores atípicos (llamadas muy largas, muchos contactos o edades altas) se han conservado, porque son posibles y aportan información.

## 4. Perfil del cliente

El cliente típico tiene 38 años (mediana), está casado (60%) y trabaja como administrativo, obrero o técnico (casi dos tercios del total). Fue contactado por móvil (64%), recibió una o dos llamadas y la llamada duró unos 3 minutos (mediana de 179 segundos).

**Solo el 11,27% de los clientes se suscribió** (4.844 de 43.000). Esta es la tasa de referencia con la que se compara cada grupo.

## 5. Qué se asocia con la suscripción

### 5.1. El periodo económico es el factor más importante

![Tasa de suscripción por periodo económico](../imagenes/01_periodo_economico.png)

Con el euríbor por debajo del 1% se suscribe el 45,8% de los clientes, frente al 4,8% cuando está por encima del 4%. Sin embargo, el 67% de los clientes fue contactado en este último periodo, lo que explica por qué la media global es tan baja.

El tramo del 2 al 4% no se representa porque solo tiene 15 clientes.

### 5.2. El móvil y el éxito en la campaña anterior

![Tasa de suscripción por tipo de contacto y resultado de la campaña anterior](../imagenes/03_contacto_y_campana_anterior.png)

- **Tipo de contacto:** los clientes contactados por móvil se suscriben más que los contactados por fijo (14,74% frente a 5,16%).
- **Campaña anterior:** los clientes que se suscribieron en la campaña anterior (`success`) alcanzan una tasa del 65,32%.

Estas diferencias se mantienen dentro de cada periodo económico, así que el momento de la llamada no las explica por sí solo. El dato de `success` con el euríbor por encima del 4% no es concluyente, porque solo hay 35 clientes en ese grupo.

### 5.3. Insistir da poco resultado

![Tasa de suscripción por número de llamadas](../imagenes/02_numero_llamadas.png)

La tasa baja del 13,0% con una llamada al 3,0% con más de diez. A partir de la tercera llamada ya está por debajo de la media.

No se puede asegurar que sean las llamadas las que reducen la suscripción. Puede que el cliente se canse, o que tuviera poco interés desde el principio y por eso acumulara llamadas.

### 5.4. La edad influye menos de lo que parece

![Tasa de suscripción por edad y periodo económico](../imagenes/04_edad_y_periodo.png)

A primera vista, los clientes de 65 años o más (46,27%) y los de hasta 24 (23,74%) destacan sobre el resto. Gran parte de esa diferencia se debe a que se les llamó sobre todo en periodos favorables.

Con el euríbor por debajo del 1% o por encima del 4%, la tasa es muy similar en todas las edades. Solo en el periodo intermedio (1-2%) la edad marca diferencias: del 11,3% entre los 35 y los 44 años al 35,4% a partir de los 65.

### 5.5. Otras variables

- **Duración de la llamada:** los suscritos tuvieron llamadas más largas (mediana de 449 segundos frente a 163). Este dato solo se conoce al terminar la llamada, así que no sirve para decidir a quién llamar.
- **Ingresos, hijos y visitas a la web:** no se asocian con la suscripción. Todas sus tasas están entre el 10,80% y el 11,74%.

## 6. Conclusiones y recomendaciones

La suscripción depende sobre todo del momento económico en que se contacta al cliente, y muchas diferencias entre perfiles se reducen al comparar dentro de un mismo periodo. A partir de los resultados, las recomendaciones posibles son:

1. **Empezar por los clientes que ya se suscribieron en la campaña anterior**, el grupo con la tasa más alta.
2. **Contactar por móvil** siempre que sea posible.
3. **Limitar el número de llamadas por cliente**, ya que a partir de la tercera la tasa queda por debajo de la media.
4. **Concentrar el esfuerzo en momentos favorables.** El banco no controla el euríbor, pero sí puede decidir cuándo intensificar la campaña.

## 7. Limitaciones

- Los resultados muestran asociaciones, no causas.
- Las fechas de contacto (`date`) no son coherentes con los indicadores económicos, por lo que no se han usado para sacar conclusiones sobre el momento de la llamada.
- Los ingresos, los hijos y las visitas a la web tienen un reparto muy uniforme, que sugiere que son datos simulados.
- Algunos grupos son muy pequeños y sus tasas deben interpretarse con cuidado.
