# Diccionario de datos

## Descripción

Este documento describe las variables incluidas en la hoja `Datos` del archivo `Analisis_Zarumilla_corregido_actividad.xlsx`, correspondiente al estudio de afluencia peatonal en el Parque Zarumilla de Juliaca, Perú.

## Variables de observación

| Variable | Descripción | Codificación o unidad |
|---|---|---|
| N.° | Número correlativo del registro. | Entero |
| Fecha | Fecha de observación. | AAAA-MM-DD |
| Hora inicio | Hora de inicio del intervalo observado. | HH:MM |
| Franja (M/T) | Periodo del día en que se realizó la observación. | M = mañana; T = tarde |
| Tipo día (F/O) | Clasificación de la jornada. | F = festivo; O = ordinario |
| Día semana | Día de la semana correspondiente a la observación. | Sábado, domingo o lunes |
| Actividad (S/N) | Indica la presencia de actividades organizadas o programadas. | S = sí; N = no |
| Clima (D/N) | Condición climática registrada. | D = despejado; N = nublado o lluvia |
| Temp. °C | Temperatura registrada durante la observación. | Grados Celsius (°C) |
| Conteo | Número de cruces peatonales registrados en el segmento de observación. | Entero |
| Grupo grande (S/N) | Identifica intervalos en los que un grupo de personas cruzó conjuntamente. | S = sí; vacío = no marcado |
| Incluir (0 = excluir) | Indica si el registro participa en los análisis estadísticos. | 1 o vacío = incluido; 0 = excluido |
| Afluencia (alta/baja) | Clasificación del conteo según la mediana global de los registros incluidos. | Alta = supera la mediana; baja = igual o inferior |
| Observaciones | Descripción cualitativa de las condiciones o acontecimientos registrados en campo. | Texto libre |
| Conteo válido (auxiliar) | Variable auxiliar calculada para los análisis, considerando el criterio de inclusión. | Calculada |
| Conteo² (auxiliar) | Cuadrado del conteo válido, utilizado en cálculos estadísticos. | Calculada |

## Criterios de codificación

- La variable `Actividad` se utiliza exclusivamente para identificar actividades organizadas o programadas, como ensayos y eventos.
- La variable `Afluencia` se obtiene mediante la mediana de los conteos incluidos en el análisis.
- La variable `Grupo grande` permite identificar cruces simultáneos de grupos de personas.
- Los registros excluidos mediante `Incluir = 0` no participan en los cálculos estadísticos.

## Unidad de observación

La unidad de observación corresponde a un intervalo de conteo peatonal en un segmento fijo de 16,48 m del Parque Zarumilla. El conteo representa cruces registrados y no necesariamente personas únicas.

## Estructura de la base de datos

El archivo Excel contiene cuatro hojas:

- `Leeme`: instrucciones, códigos y criterios de uso.
- `Datos`: registros de observación.
- `Resumen`: estadísticas descriptivas por grupos y jornadas.
- `Analisis`: pruebas estadísticas y cálculos complementarios.

## Consideraciones

Los registros corresponden a cuatro jornadas de observación. Debido a la estructura temporal de los datos y al número limitado de jornadas, los resultados inferenciales deben interpretarse con carácter exploratorio.
