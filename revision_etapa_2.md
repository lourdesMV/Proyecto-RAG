# Revisión humana de la Etapa 2

**Estado:** borrador asistido por IA, pendiente de revisión grupal y **no congelado**  
**Fecha de generación:** 2026-10-20  
**Corpus de referencia:** 282 documentos, 12.716 secciones  
**Hash fijado del corpus:** `d7b5354303d2f1c19bc3fa039e71630fe5f7a84f9b4d3c75f6e387b944d0c3b1`

## Qué se generó

| Conjunto | Cantidad | Dev | Test |
|---|---:|---:|---:|
| Preguntas individuales | 36 | 8 | 28 |
| Diálogos | 10 | 2 | 8 |
| Turnos de diálogo | 44 | — | — |
| Escenarios multi-sesión | 4 | 1 | 3 |
| Sondas de memoria | 24 | — | — |

Distribución de preguntas individuales:

| Categoría | Cantidad |
|---|---:|
| `topical` | 18 |
| `identifier` | 6 |
| `metadata` | 8 |
| `out_of_corpus` | 4 |

Cada una de las seis habilidades de memoria (`extraction`, `multi_session`, `temporal`,
`knowledge_update`, `abstention` y `preference`) aparece cuatro veces.

## Alcance temático

El borrador cubre defensa del consumidor, datos personales, derechos de niñas, niños y
adolescentes, salud mental, teletrabajo, trabajo en casas particulares, iniciativa popular,
Constitución Nacional y tarjetas de crédito.

Los cuatro casos fuera del corpus se refieren a las leyes 27.610, 26.529, 27.499 y 25.188. La
ausencia de esos cuatro `doc_id` fue comprobada contra el corpus fijado, pero el grupo debe decidir
si representan preguntas adyacentes suficientemente realistas para su usuario objetivo.

## Controles automáticos ya realizados

- Los tres JSONL parsean correctamente.
- Los 36 `item_id` son únicos.
- Todos los `doc_id` y `section_id` gold existen en `documents.jsonl`.
- Todo ítem respondible tiene gold a nivel de sección.
- Los turnos están numerados y sus dependencias usan el vocabulario del schema.
- Las sesiones están en orden cronológico y todas las referencias entre sesiones existen.
- Las cantidades mínimas y máximas del assignment se cumplen.
- Un prechequeo sin stemming detectó una copia de cinco palabras en `st-005`; la pregunta fue
  reformulada.
- `st-021` y `st-024` conservan coincidencias literales largas porque son preguntas de categoría
  `identifier`, donde la literalidad es deliberada.

El chequeo definitivo con stemming español y el BM25 de diagnóstico se ejecutan desde
`02_eval_set.ipynb` en Colab.

## Riesgos que el grupo debe revisar especialmente

1. **Vigencia jurídica.** El objetivo es evaluar el corpus, no brindar asesoramiento legal. Aun
   así, hay que comprobar que cada respuesta refleje exactamente la versión contenida en el
   documento, incluidas las notas de sustitución.
2. **Teletrabajo.** `LEY-27555#art-6` y `LEY-27555#art-8` contienen textos sustituidos por el DNU
   70/2023. Revisar con cuidado `st-016` y `dlg-006`.
3. **Tarjetas de crédito.** La Ley 25.065 contiene artículos e incisos afectados por el DNU
   70/2023. Revisar completo `dlg-010`.
4. **Código Civil y Comercial.** Solo se usa `LEY-26994#art-7`. Se evitó expresamente
   `LEY-26994#anexoi/art-1`, marcado como corrupto en la Etapa 1.
5. **Claves de respuesta.** El puntaje por contención acepta cualquiera de las cadenas de
   `answer_key`. Comprobar que ninguna clave permita aprobar una respuesta sustantivamente
   incorrecta.
6. **Preguntas de sí/no.** Verificar `expected_verdict` por separado de `answer_key` y distinguir
   una respuesta negativa de una abstención.
7. **Escenarios ficticios.** Confirmar que no haya datos de personas reales y que en cada
   escenario exista un dato actualizado y otro nunca mencionado.

## Protocolo de revisión

Cada fila debe ser leída por una persona distinta de quien hace su corrección final.

### `single_turn.jsonl`

- [ ] La pregunta suena como una consulta real y se entiende sin contexto.
- [ ] La categoría es correcta.
- [ ] La respuesta está efectivamente en el artículo gold.
- [ ] El `doc_id` y el `section_id` son la mejor evidencia, no solo una sección relacionada.
- [ ] La `answer_key` es corta, suficiente y no admite una respuesta equivocada.
- [ ] El `expected_verdict` es correcto cuando corresponde.
- [ ] Los casos `out_of_corpus` son cercanos al dominio y requieren abstención.
- [ ] La división `dev`/`test` es aceptada por todo el grupo.

### `dialogues.jsonl`

- [ ] Cada conversación mantiene un tema y una progresión plausible.
- [ ] `depends_on` describe realmente la dependencia del turno.
- [ ] Cada respuesta `assistant` es correcta: será el historial fijo de la Etapa 5.
- [ ] Cada `oracle_rewrite` se entiende sin leer el historial.
- [ ] Los turnos no respondibles no tienen gold ni veredicto.

### `scenarios.jsonl`

- [ ] La persona es ficticia.
- [ ] Las fechas y sesiones están en orden.
- [ ] Hay al menos un hecho que cambia.
- [ ] Hay al menos un dato nunca mencionado que exige abstención.
- [ ] `evidence_sessions` identifica todas y solo las sesiones necesarias.
- [ ] Las sondas que requieren legislación tienen gold; las puramente personales pueden no tenerlo.
- [ ] Las seis habilidades están representadas de forma real, no solo nominal.

## Registro de responsables

| Archivo | Primera revisión | Revisión cruzada | Aprobación grupal |
|---|---|---|---|
| `eval/single_turn.jsonl` | Pendiente | Pendiente | Pendiente |
| `eval/dialogues.jsonl` | Pendiente | Pendiente | Pendiente |
| `eval/scenarios.jsonl` | Pendiente | Pendiente | Pendiente |

## Condición para congelar

No debe existir `eval/FROZEN.json` mientras esta revisión esté pendiente. Cuando todas las filas
anteriores estén aprobadas:

1. ejecutar `02_eval_set.ipynb` completo;
2. resolver los casos marcados por contaminación y BM25;
3. cambiar `FREEZE_AFTER_HUMAN_REVIEW = True`;
4. volver a ejecutar la última celda;
5. descargar `eval/FROZEN.json` si se generó en Colab;
6. agregar los cuatro archivos de `eval/` a Git y hacer el commit antes de comenzar la Etapa 3.
