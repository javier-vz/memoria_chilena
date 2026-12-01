# Ayuda para revisar documentos de Memoria Chilena

Estamos probando un buscador experimental de fuentes históricas. Necesitamos ayuda para comprobar si encuentra documentos útiles y si sus respuestas están respaldadas por las fichas originales. **No es necesario saber programar ni completar todos los archivos.**

## Cómo colaborar

1. Abre uno de los archivos CSV en Excel o una hoja de cálculo.
2. Lee la **pregunta** y el documento, fragmento o respuesta de cada fila. Cuando aparezca un enlace a la **ficha**, ábrelo para comprobar la información.
3. Completa solo las columnas de evaluación humana indicadas abajo. Añade una **justificación breve** (una o dos frases).
4. Indica tus iniciales en `revisor_id` y la fecha en `fecha_revision`. En `obra_consultada`, escribe `SI` solo si leíste la obra, no únicamente su ficha.
5. Guarda el CSV con **el mismo nombre** y devuélvenos el archivo. Si no puedes decidir, usa la opción de incertidumbre; no hace falta adivinar.

## Qué rellenar en cada archivo

### 1. `26_pertinencia_fuentes.csv` — 41 casos

**Pregunta:** ¿Este documento sirve para responder la pregunta de esa fila?

En `relevancia_humana`, escribe:
- `2`: directamente pertinente.
- `1`: relacionado, pero solo parcialmente pertinente.
- `0`: no pertinente.
- `INCIERTO`: no hay información suficiente para decidir.

Explica tu decisión en `justificacion_revision`.

### 2. `26_revision_evidencias.csv` — 9 casos

**Pregunta:** ¿El fragmento citado permite sostener lo que se dice de la ficha?

En `juicio_evidencia`, escribe exactamente una opción:
- `SUFICIENTE_PARA_METADATO`: respalda un dato de la ficha, como su título.
- `REQUIERE_OBRA`: habría que leer el texto de la obra para comprobarlo.
- `NO_RESPALDA`: el fragmento no lo sostiene.
- `INCIERTO`: no se puede decidir.

Explica en `justificacion_revision`.

### 3. `26_revision_afirmaciones.csv` — 6 casos

**Pregunta:** ¿La oración está respaldada por el fragmento o la ficha citados?

En `revision_humana`, escribe:
- `SOSTENIDA_POR_FICHA`: sí, la ficha la respalda.
- `REQUIERE_OBRA`: hay que consultar la obra completa.
- `NO_SOSTENIDA`: la ficha no respalda la afirmación.
- `INCIERTA`: no se puede decidir.

Explica en `justificacion_revision`.

### 4. `26_revision_respuestas.csv` — 5 casos

**Pregunta:** ¿La respuesta es clara, utiliza documentos pertinentes y se mantiene fiel a la información disponible?

Evalúa la respuesta de `respuesta_editorial_25`:
- `fluidez_editorial_1_5`: claridad de **1** (muy baja) a **5** (muy buena).
- `pertinencia_documental_0_2`: fuentes **0** (no pertinentes), **1** (parcialmente), **2** (pertinentes).
- `fidelidad_editorial_0_2`: respaldo **0** (insuficiente), **1** (parcial), **2** (suficiente).

**Solo en Q01** hay una respuesta real de Qwen. Si la evalúas, usa también `fluidez_qwen_1_5`, `fidelidad_evidencia_qwen_0_2` y `mejora_demostrada` (`SI`, `NO` o `INCIERTO`). En Q02–Q05 deja vacíos los campos de Qwen. Escribe tus observaciones en `justificacion_revision`.

## Importante

- **No cambies** los títulos, preguntas, identificadores, enlaces ni resultados automáticos.
- Una ficha puede demostrar cuál es el **título** de una obra, pero no necesariamente lo que dice su **contenido**.
- Si solo puedes revisar algunas filas, también sirve. Indica cuáles revisaste y envíanos el CSV con esas evaluaciones.

**¡Gracias por ayudarnos a comprobar la calidad del buscador!**
