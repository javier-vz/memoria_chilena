# Memoria Chilena — Etapa 26: guía de validación humana

**Objetivo.** Evaluar manualmente la pertinencia de las fuentes recuperadas y la calidad del respaldo documental de las respuestas de la etapa 25. Esta etapa **no valida automáticamente la historia narrada por las obras**: los controles de citas y coincidencias literales son distintos de la evaluación humana.

## 1. Dónde trabajar

La estructura del proyecto **no debe modificarse**:

```text
memoria_chilena/
├── notebooks/
│   ├── 25_Memoria_Chilena.ipynb
│   └── 26_Validacion_Humana.ipynb
└── data/
    ├── input/
    └── output/
        ├── etapa25.zip
        ├── etapa26.zip
        └── etapa26/
            ├── 26_pertinencia_fuentes.csv
            ├── 26_revision_evidencias.csv
            ├── 26_revision_afirmaciones.csv
            ├── 26_revision_respuestas.csv
            ├── 26_metricas_muestra_auditada.csv
            ├── 26_informe_estado.json
            └── 26_INFORME_ESTADO.md
```

`etapa25.zip` puede estar en `data/output/` **o** `data/input/` (el notebook busca en ambos lugares). Los archivos de `data/output/etapa26/` se crean al ejecutar el notebook 26. Este README puede guardarse en la **raíz** del proyecto como `README_ETAPA26.md`, sin reemplazar `README.md`.

**Estado de los datos recibidos:** 5 preguntas, 41 pares pregunta–ficha, 9 evidencias, 6 afirmaciones y 5 orientaciones editoriales. Solo hay **una** respuesta real de Qwen (Q01). El `etapa26.zip` recibido contiene las plantillas, todavía **sin juicios humanos**.

## 2. Procedimiento general

1. Si aún no existen las plantillas, abre `notebooks/26_Validacion_Humana.ipynb` en Jupyter y selecciona **Run All Cells**.
2. Abre los **cuatro CSV de revisión** en `data/output/etapa26/` con Excel o un editor de tablas. Puedes comenzar por uno solo.
3. Lee la **pregunta** de la fila y abre la **ficha original** en la URL indicada. Para atribuir ideas o argumentos al contenido de una obra, consulta también el texto de la obra, si está disponible.
4. Escribe tus juicios en las **columnas humanas** indicadas abajo. Añade siempre una justificación breve y quién revisó el caso.
5. Guarda cada CSV **con el mismo nombre, columnas y valores de identificación**. En Excel usa **CSV UTF-8, delimitado por comas**. Si tu Excel usa punto y coma por la configuración regional, importa el CSV mediante **Datos > Desde texto/CSV**, eligiendo coma como separador.
6. Cierra el CSV en Excel y vuelve a ejecutar **Run All Cells** en el notebook 26. Se leen los CSV editados, se conservan sus anotaciones y se regeneran el informe, las métricas y `data/output/etapa26.zip`.
7. Comparte `data/output/etapa26.zip` para analizar resultados. Puedes entregar una revisión parcial: **no tienes que completar todos los archivos de una vez**.

**No edites las puntuaciones automáticas, títulos, preguntas, identificadores (`mcid`) ni enlaces.** Tampoco edites `26_metricas_muestra_auditada.csv`, `26_informe_estado.json` o `26_INFORME_ESTADO.md`: los genera el notebook.

## 3. Revisión 1: pertinencia de fuentes (41 filas)

Archivo: **`26_pertinencia_fuentes.csv`**.

**Pregunta principal:** ¿La ficha recuperada ayuda a responder **esta pregunta concreta**?

**Para cada fila:** lee `pregunta`, `titulo` y la ficha en la columna `ficha`. La columna `indicio_metadatos` es una pista **automática**, no una decisión humana.

Rellena estas columnas:

| Columna | Qué registrar |
| --- | --- |
| `relevancia_humana` | **`2`** directamente pertinente; **`1`** parcialmente pertinente; **`0`** no pertinente; **`INCIERTO`** si no puede decidirse con la información consultada. |
| `justificacion_revision` | Una frase que explique *por qué* se asignó ese valor, citando el indicio disponible o la limitación. |
| `tipo_fuente_consultada` | Qué examinaste: por ejemplo, `FICHA`, `OBRA` o `FICHA_Y_OBRA` (campo descriptivo, sin vocabulario obligatorio). |
| `obra_consultada` | `SI` solo si efectivamente leíste la obra; en otro caso, `NO`. |
| `revisor_id` | Código estable del revisor, por ejemplo `REV01`. |
| `fecha_revision` | Fecha real de la revisión, en formato `AAAA-MM-DD`. |
| `notas_revision` | Observaciones adicionales, si las hay. |

**Ejemplo de cómo decidir, sin prejuzgar la calificación:** la pregunta Q01 es «¿Qué obras tratan el voto de las mujeres en Chile?». Una de las fichas recuperadas se titula **«El voto femenino»** (`MC0061013`; [ficha en Memoria Chilena](https://www.memoriachilena.gob.cl/602/w3-article-63209.html)). Lee la ficha y comprueba si el título y los demás metadatos permiten recomendarla para **esa pregunta**. Una justificación podría indicar que el título menciona explícitamente el tema, pero que **no se ha comprobado el contenido del texto**. Elige `2`, `1`, `0` o `INCIERTO` según tu propia inspección. No conviertas automáticamente `TITULO_ESPECIFICO` en `2`.

> **Importante:** `INCIERTO` es una evaluación realizada pero sin evidencia suficiente; **no** equivale a `0`. Las métricas de una pregunta se calculan cuando todos sus pares tienen etiquetas `0`, `1` o `2`.

## 4. Revisión 2: suficiencia de evidencias (9 filas)

Archivo: **`26_revision_evidencias.csv`**.

**Pregunta principal:** ¿Qué puede respaldar *realmente* el fragmento citado?

Examina `pregunta`, `campo`, `fragmento` y `url_ficha`. Completa:

| Columna | Valores o indicaciones |
| --- | --- |
| `juicio_evidencia` | `SUFICIENTE_PARA_METADATO`: el fragmento justifica una descripción del registro catalográfico; `REQUIERE_OBRA`: se necesita leer la obra para sostener la interpretación; `NO_RESPALDA`: no respalda lo que se pretende afirmar; `INCIERTO`: la información disponible no permite decidir. |
| `fuente_consultada` | Enlace o descripción de la ficha o del material efectivamente examinado. |
| `obra_consultada` | `SI` si leíste la obra, `NO` si solo revisaste la ficha. |
| `justificacion_revision` | Explica la decisión en una o dos frases. |
| `revisor_id`, `fecha_revision` | Identificador del revisor y fecha efectiva. |

**Regla:** que el fragmento «El voto femenino» aparezca literalmente en un título **solo prueba algo sobre el título**; no demuestra qué tesis, argumentos o posición desarrolla la obra.

## 5. Revisión 3: afirmaciones generadas (6 filas)

Archivo: **`26_revision_afirmaciones.csv`**.

**Pregunta principal:** ¿La oración (`oracion`) está respaldada por la fuente indicada?

Lee `oracion`, `fragmento`, `campo` y `url_ficha`. Las columnas `alertas`, `cita_unica_correcta` y otras verificaciones son **controles automáticos**; no sustituyen tu juicio.

Completa:

| Columna | Valores o indicaciones |
| --- | --- |
| `revision_humana` | `SOSTENIDA_POR_FICHA`: se sostiene con los metadatos consultados; `REQUIERE_OBRA`: exige leer la obra; `NO_SOSTENIDA`: las fuentes examinadas no respaldan la afirmación; `INCIERTA`: no es posible decidir. |
| `justificacion_revision` | Señala la parte específica de la oración respaldada o problemática. |
| `fuente_consultada` | Referencia de la fuente realmente revisada. |
| `obra_consultada` | `SI` o `NO`, según corresponda. |
| `revisor_id`, `fecha_revision` | Quién revisó y cuándo. |

Una cita correcta, por sí sola, **no prueba que la oración sea históricamente verdadera**.

## 6. Revisión 4: respuestas completas (5 filas)

Archivo: **`26_revision_respuestas.csv`**.

**Pregunta principal:** ¿La respuesta es clara, selecciona documentos útiles y se limita a lo que las fuentes permiten sostener?

Compara `respuesta_editorial_25` con la pregunta y las fichas. Si existe un `borrador_qwen_25` real, compáralo **por separado**. Las escalas propuestas son:

| Columna | Qué escribir |
| --- | --- |
| `fluidez_editorial_1_5` | De `1` (muy difícil de leer) a `5` (muy clara y natural). |
| `pertinencia_documental_0_2` | `0`: fuentes no pertinentes; `1`: parcialmente pertinentes; `2`: claramente pertinentes. |
| `fidelidad_editorial_0_2` | `0`: afirmaciones sin respaldo o contradictorias; `1`: respaldo parcial o formulación ambigua; `2`: ajustada a la evidencia consultada. |
| `fluidez_qwen_1_5` | Misma escala 1–5, **solo en Q01**. |
| `fidelidad_evidencia_qwen_0_2` | Misma escala 0–2, **solo en Q01**. |
| `mejora_demostrada` | `SI`, `NO` o `INCIERTO`, **solo en Q01**, comparando Qwen con la orientación editorial. |
| `revision_humana` | Comentario libre con tu evaluación global. |
| `justificacion_revision`, `notas_revision` | Evidencias, problemas y razones de tus puntuaciones. |
| `tipo_fuente_consultada`, `obra_consultada`, `revisor_id`, `fecha_revision` | Fuentes realmente vistas, eventual lectura de obra, revisor y fecha. |

**Crítico:** en la ejecución de la etapa 25 hubo **una sola respuesta real de Qwen: Q01**. Deja **vacías** las tres columnas específicas de Qwen (`fluidez_qwen_1_5`, `fidelidad_evidencia_qwen_0_2`, `mejora_demostrada`) para Q02, Q03, Q04 y Q05. Si las rellenas, el notebook se detendrá con un error.

## 7. Cómo interpretar el resultado

Tras reejecutar el notebook se actualizan:

- `26_informe_estado.json` y `26_INFORME_ESTADO.md`: cuántas evaluaciones humanas se han completado y cuáles siguen pendientes.
- `26_metricas_muestra_auditada.csv`: precisión en las tres y cinco primeras posiciones y nDCG@5 **solo para preguntas cuyos pares hayan sido evaluados completamente con `0`, `1` o `2`**.
- `data/output/etapa26.zip`: paquete de resultados para compartir y auditar.

Las cifras describen **los candidatos revisados**, no todas las fuentes potencialmente relevantes del catálogo. No permiten afirmar *recall* global ni corrección histórica del sistema.

## 8. Recomendaciones para no perder el trabajo

- **Conserva los cuatro CSV originales y una copia de seguridad** antes de revisarlos.
- No cambies nombres de columnas ni borres o dupliques filas. El notebook utiliza claves de identificación para preservar las anotaciones.
- Guarda el archivo como **CSV UTF-8 con separador coma**. No conviertas el documento a formato Excel y luego lo renombres `.csv`.
- Si el notebook muestra un error de valores no reconocidos, revisa mayúsculas, espacios y las etiquetas exactas indicadas en esta guía.
- Si hay dos revisores, conviene conservar copias separadas de sus anotaciones y resolver discrepancias antes de consolidarlas en las tablas finales; el notebook no calcula por sí mismo acuerdo interevaluador.
- **Orden sugerido:** primero los 41 pares de pertinencia; después las nueve evidencias, las seis afirmaciones y las cinco respuestas.

**Siguiente hito:** revisar las etiquetas humanas, identificar desacuerdos o casos inciertos y construir un conjunto de referencia. Solo entonces comparar variantes de recuperación y planificar la ampliación de las fichas y la incorporación de textos completos.
