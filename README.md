# ⚖️ RAG sobre legislación argentina
## Recuperar evidencia antes de generar una respuesta

Construimos y evaluamos un sistema de **Retrieval-Augmented Generation** sobre normas argentinas: limpiamos el corpus, recuperamos artículos relevantes y usamos un modelo abierto para responder con citas.

**282 normas · 12.716 secciones · BM25 + embeddings + reranking · Qwen3 con Ollama**

Proyecto académico en equipo de IA Generativa Avanzada y Sistemas Multi-Agente, Licenciatura en Tecnología Digital, Universidad Torcuato Di Tella.

[Leer informe](informe.md) · [Conocer el corpus](corpus_card.md) · [Ver decisiones](decision_log.md) · [Abrir recuperación](03_retrieval.ipynb)

## El problema

La respuesta puede estar en una ley, una modificatoria o una versión anterior. Además de encontrar texto parecido, necesitamos conservar la identidad del documento, entregar evidencia dentro de una ventana de contexto finita y comprobar si las citas respaldan la respuesta.

El trabajo publicado cubre auditoría, preparación documental, conjunto de evaluación, recuperación y generación fundamentada. La conversación y memoria forman parte del alcance más amplio del laboratorio del curso; las etapas 5–7 no están publicadas en este repositorio.

## Qué implementamos y evaluamos

| Componente | Decisiones estudiadas |
|---|---|
| Corpus | Selección reproducible, limpieza, detección de artículos y metadatos |
| Segmentación | Fragmentos hijos para recuperar y padres para entregar contexto |
| Recuperación | BM25, embeddings multilingües BGE-M3 y fusión RRF |
| Reranking | Cross-encoder multilingüe con Sentence Transformers |
| Generación | Qwen3:8B en Ollama, respuesta estructurada y citas |
| Evaluación | Documento/sección recuperada, evidencia entregada, respuesta, citas y abstención |

## Resultados de recuperación

Medición guardada sobre **30 preguntas respondibles de test**, manteniendo un presupuesto de entrega de 3.000 tokens por pregunta:

| Configuración | Sección correcta entre las primeras 5 |
|---|---:|
| BM25 | 0,27 |
| Recuperación densa | 0,50 |
| Configuración con prefijo, fusión, reranking y padres | 0,70 |

La comparación de denso frente a BM25 supera el criterio estadístico utilizado en el informe. Las mejoras de cada componente agregado no son todas concluyentes con esta muestra. El reporte también analiza fallas de generación aun cuando llega la evidencia correcta.

Las cifras y límites están en [el informe](informe.md), que conserva su estado de borrador. Las citas, el control de contexto y la abstención se evalúan por separado: un JSON válido no demuestra una respuesta correcta.

## Recorrido por los notebooks

1. [00_auditoria_r3.ipynb](00_auditoria_r3.ipynb): auditoría del corpus elegido.
2. [01_documents.ipynb](01_documents.ipynb): limpieza y construcción de documentos.
3. [02_eval_set.ipynb](02_eval_set.ipynb): preguntas y evidencia de referencia.
4. [03_retrieval.ipynb](03_retrieval.ipynb): índices y comparación de recuperadores.
5. [04_grounded_answers.ipynb](04_grounded_answers.ipynb): respuestas, citas y evaluación.

Los notebooks intercambian artefactos; deben ejecutarse en orden y conservar el mismo directorio de trabajo. `00_corpus_audit.ipynb` es el ejemplo base del curso sobre otro corpus.

## Entorno

```bash
git clone https://github.com/lourdesMV/Proyecto-RAG.git
cd Proyecto-RAG
python -m venv .venv
```

Activar el entorno y luego:

```bash
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook
```

Abrir los notebooks en el orden anterior. El generador requiere **Ollama** y `qwen3:8b`; el código incluye preparación del servidor en Colab. Para las corridas completas se usó una GPU T4. Las primeras descargas incluyen corpus y modelos, y los artefactos se generan al ejecutar.

En Colab, elegir GPU antes de preparar el entorno y activar la persistencia en Drive si se necesitan conservar artefactos. Revisar `REPO_URL` en la primera celda: debe apuntar a este repositorio. Los scripts de `tools/` complementan los notebooks; el flujo principal publicado es el de los notebooks, ya que no todas las etapas tienen archivo `.py`.

## Datos, créditos y alcance

Corpus basado en `legalize-dev/legalize-ar` e InfoLEG, con selección y versiones documentadas en [corpus_card.md](corpus_card.md). Se conserva el contenido jurídico y la trazabilidad hacia las fuentes.

El proyecto se apoya en la infraestructura y material docente del **Retrieval & Memory Lab**, de Francisco Traversaro. [Consigna](assignment.md), [fuentes del curso](corpora.md) y [licencia MIT del código](LICENSE). Las licencias y atribuciones de los datos se detallan en la tarjeta del corpus.

Es un experimento académico con fuentes fijadas, no una base jurídica exhaustiva ni actualizada en tiempo real.
