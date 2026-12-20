# RAG sobre papers de cosmología (en progreso)

Sistema de búsqueda semántica sobre 16 artículos de revisión de cosmología (materia oscura, energía oscura y ondas gravitacionales). El objetivo es construir un RAG completo, con evaluación de la calidad de la búsqueda.

> **Estado:** en desarrollo. La recuperación de fragmentos funciona; falta la evaluación y la generación de respuestas.

## Qué está hecho

- [x] Descarga de los papers desde arXiv a partir de una lista de identificadores (`papers.txt`).
- [x] Extracción de texto de los PDFs y limpieza (caracteres de control, ligaduras, sellos de arXiv, referencias bibliográficas, puntos guía de índices).
- [x] División del texto en fragmentos de 1000 caracteres con solape de 200.
- [x] Embeddings de los fragmentos con `intfloat/multilingual-e5-small` (corre en CPU).
- [x] Búsqueda semántica: dada una pregunta, devuelve los fragmentos más cercanos.
- [ ] Conjunto de preguntas de evaluación (evals) para medir la recuperación y probar otros tamaños de fragmento.
- [ ] Generación de respuestas con un modelo de lenguaje, citando el fragmento de origen.

## Estructura

- `01_preparacion_corpus.ipynb`: descarga, extracción y limpieza del texto, y división en fragmentos.
- `02_embeddings.ipynb`: cálculo de embeddings y búsqueda.
- `papers.txt`: identificadores de arXiv de los papers usados.

## Cómo reproducirlo

1. Instalar las dependencias: `pip install -r requirements.txt` (para CPU conviene instalar antes PyTorch con `pip install torch --index-url https://download.pytorch.org/whl/cpu`).
2. Ejecutar `01_preparacion_corpus.ipynb` completo. Descarga los PDFs y genera `fragmentos.jsonl`.
3. Ejecutar `02_embeddings.ipynb`. Genera `embeddings.npy` y permite hacer búsquedas.

Los PDFs y los textos derivados no se incluyen en el repositorio por las licencias de los artículos.

## Sobre este proyecto

Lo desarrollé con ayuda de un asistente de IA (Claude), como parte de mi transición de la investigación en astronomía hacia la ciencia de datos. La elección del tema y de los papers, la revisión de los resultados y las decisiones sobre cómo limpiar el texto son mías.