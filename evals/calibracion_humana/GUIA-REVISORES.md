# Guía para la revisión ciega · 2 revisores

| Revisor | Hoja |
| --- | --- |
| Yeison Arley Forero Rodríguez | `hoja-revisor-1.csv` |
| Pablo Esteban Olaya Arias | `hoja-revisor-2.csv` |

Cada hoja ya trae la muestra, la tarea, las huellas, `tipo_revision=individual` y el nombre del revisor. No modifique esas columnas: `acuerdo_juez.py` rechaza la fila si no coinciden con el paquete.

## Antes de empezar

- Trabaje solo con esta carpeta: `m01.patch`, `m02.patch`, `m03.patch`, sus `*.tarea.json` y `rubrica_juez.v1.json`. Consulte el código en la revisión `ae67774` si necesita contexto.
- No abra `evals/reportes/`, `evals/calibracion/`, `skills/revision-humana-entregable-3.md` ni la tabla de puntajes del juez del informe hasta entregar su hoja. No comente sus puntajes con el otro revisor.

## Qué rellenar en cada fila

| Columna | Valor |
| --- | --- |
| `estado` | `real` |
| `fecha` | Fecha y hora ISO con zona, por ejemplo `2026-12-19T10:30:00-05:00` |
| `CAL`, `LEG`, `BOR`, `ASE` | `0`, `1`, `2` o `3` según las anclas de la rúbrica |
| `evidencia_<criterio>` | Una frase con la ruta y la línea del patch que sustenta el puntaje |
| `resolucion` | Vacío en la revisión individual |

`CAL` no aplica a `patch_pruebas`, así que en m01 y m02 escriba `NA` en `CAL` y una evidencia breve como `no aplica a patch_pruebas`. En m03 (`patch_refactorizacion_y_pruebas`) los cuatro criterios aplican. El artefacto se aprueba si cada criterio aplicable obtiene al menos 2.

## Entrega y consenso

1. Cada revisor entrega su hoja completa al resto del equipo.
2. Si los dos puntajes de una muestra difieren en cualquier criterio, un tercer integrante modera. Agrega en una de las hojas una fila con `tipo_revision=consenso`, su nombre en `revisor`, fecha, los puntajes acordados con evidencia y la explicación en `resolucion`. Las filas individuales no se cambian.
3. Para calcular el acuerdo con los reportes reales del juez:

```powershell
python evals/acuerdo_juez.py calcular `
  --hoja evals/calibracion_humana/hoja-revisor-1.csv evals/calibracion_humana/hoja-revisor-2.csv `
  --modelo evals/reportes/paso-7/real/m01.json evals/reportes/paso-7/real/m02.json evals/reportes/paso-7/real/m03.json `
  --salida evals/reportes/calibracion-humana/acuerdo.json
```

Una hoja a medio llenar hace fallar el cálculo con el número de fila y el motivo. Eso es intencional.
