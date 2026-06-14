# Entregable Especialización – Inteligencia Artificial para el Proyecto JustIA

## Descripción General

Este repositorio contiene el desarrollo de cuatro actividades prácticas enfocadas en la aplicación de técnicas de Inteligencia Artificial y Procesamiento de Lenguaje Natural (NLP) para el fortalecimiento del proyecto **JustIA**, una iniciativa orientada a apoyar la gestión documental y la atención jurídica dentro del Consultorio Virtual de la Corporación Universitaria de Asturias.

Las actividades implementadas abordan diferentes enfoques de IA aplicada al ámbito jurídico:

- Clasificación automática de documentos jurídicos mediante BETO.
- Extracción de entidades nombradas (NER) con spaCy.
- Sistema de preguntas y respuestas jurídicas basado en recuperación semántica (RAG).
- Agrupamiento temático de documentos jurídicos mediante embeddings y clustering.

---

## Objetivo del Proyecto

Explorar el uso de técnicas modernas de Inteligencia Artificial para mejorar procesos de clasificación documental, extracción de información, búsqueda semántica y organización de documentos jurídicos dentro de sistemas de apoyo legal.

---

# Actividad 1 – Clasificación Jurídica con BETO

## Objetivo

Construir un clasificador automático capaz de identificar la temática de fragmentos jurídicos utilizando un modelo Transformer preentrenado para español.

## Tecnologías utilizadas

- Python
- Hugging Face Transformers
- BETO (BERT para español)
- PyTorch
- Pandas
- Scikit-Learn
- Datasets

## Temáticas clasificadas

- Penal
- Civil
- Laboral
- Familia

## Proceso realizado

1. Construcción del dataset jurídico.
2. Tokenización mediante BETO.
3. División entrenamiento/prueba.
4. Fine-Tuning del modelo.
5. Evaluación con Accuracy y F1-Score.
6. Pruebas de inferencia.

## Resultados esperados

- Clasificación automática de documentos jurídicos.
- Identificación de categorías legales.
- Base para sistemas de gestión documental inteligente.

---

# Actividad 2 – Extracción de Entidades Jurídicas (NER)

## Objetivo

Implementar un sistema de reconocimiento de entidades nombradas para identificar información relevante dentro de textos jurídicos.

## Tecnologías utilizadas

- Python
- spaCy
- EntityRuler
- displaCy

## Entidades identificadas

### Normas Jurídicas

- Ley 100 de 1993
- Ley 1257 de 2008
- Código Penal Colombiano

### Tipos de Violencia

- Violencia intrafamiliar
- Violencia económica
- Violencia patrimonial

### Delitos

- Hurto calificado
- Lesiones personales
- Despido sin justa causa

### Jurisdicciones

- Corte Constitucional
- Consejo de Estado
- Fiscalía General de la Nación
- Tribunales y Juzgados

## Proceso realizado

1. Construcción de textos jurídicos simulados.
2. Configuración del modelo spaCy.
3. Implementación de EntityRuler.
4. Definición de patrones jurídicos.
5. Extracción automática de entidades.
6. Visualización con displaCy.

## Resultados esperados

- Identificación automática de entidades jurídicas.
- Apoyo en indexación documental.
- Extracción de metadatos legales.

---

# Actividad 3 – Sistema de Preguntas y Respuestas Jurídicas (RAG)

## Objetivo

Desarrollar un prototipo de consulta jurídica automatizada basado en recuperación semántica de información.

## Tecnologías utilizadas

- Python
- SentenceTransformers
- Scikit-Learn
- Pandas

## Base de conocimiento

Se construyó una colección documental compuesta por:

- Ley 1010 de 2006 (Acoso Laboral)
- Ley 1257 de 2008
- Ley 100 de 1993
- Código Civil Colombiano
- Código Penal Colombiano
- Constitución Política de Colombia
- Código de Infancia y Adolescencia

## Proceso realizado

1. Construcción de la base documental.
2. Generación de embeddings semánticos.
3. Implementación de búsqueda mediante similitud coseno.
4. Recuperación de respuestas.
5. Presentación de la fuente jurídica correspondiente.

## Ejemplos de consultas

- ¿Qué derechos tengo si soy víctima de acoso laboral?
- ¿Qué significa hurto?
- ¿Qué derechos tienen los niños?
- ¿Qué puedo hacer si vulneran mis derechos fundamentales?

## Resultados esperados

- Recuperación inteligente de información jurídica.
- Respuestas fundamentadas en documentos.
- Mayor trazabilidad y transparencia.

---

# Actividad 4 – Clustering Jurídico mediante Embeddings

## Objetivo

Agrupar automáticamente documentos jurídicos según su similitud temática utilizando embeddings semánticos y algoritmos de clustering.

## Tecnologías utilizadas

- Python
- SentenceTransformers
- Scikit-Learn
- KMeans
- t-SNE
- Matplotlib

## Temáticas analizadas

- Penal
- Civil
- Laboral
- Familia

## Proceso realizado

1. Construcción de un dataset con 100 documentos jurídicos.
2. Generación de embeddings mediante Sentence-BERT.
3. Aplicación del algoritmo KMeans.
4. Reducción de dimensionalidad mediante t-SNE.
5. Visualización de agrupamientos.

## Resultados esperados

- Descubrimiento automático de patrones temáticos.
- Organización documental inteligente.
- Búsqueda contextual basada en similitud semántica.

---

# Estructura del Proyecto

```text
EntregableEspecializacion/
│
├── actividad_1_beto_clasificacion.ipynb
├── actividad_2_ner_juridico_spacy.ipynb
├── actividad_3_rag_juridico.ipynb
├── actividad_4_embeddings_clustering_justia.ipynb
│
├── dataset_justia.csv
│
├── README.md
│
└── documentos/
    ├── Informe_Actividad_1.docx
    ├── Informe_Actividad_2.docx
    ├── Informe_Actividad_3.docx
    └── Informe_Actividad_4.docx
```

---

# Competencias desarrolladas

Durante el desarrollo de este proyecto se aplicaron conocimientos relacionados con:

- Procesamiento de Lenguaje Natural (NLP).
- Transformers.
- BETO.
- Sentence-BERT.
- Recuperación Semántica.
- Embeddings.
- Clustering.
- Aprendizaje Supervisado.
- Aprendizaje No Supervisado.
- Inteligencia Artificial aplicada al Derecho.

---

# Aplicación en JustIA

Los prototipos desarrollados permiten visualizar cómo la Inteligencia Artificial puede apoyar procesos jurídicos mediante:

- Clasificación automática de documentos.
- Extracción de información relevante.
- Consultas jurídicas automatizadas.
- Organización inteligente de expedientes.
- Búsqueda contextual basada en significado.

Estas capacidades pueden contribuir a mejorar la eficiencia operativa del Consultorio Virtual y ampliar el acceso a información jurídica para poblaciones vulnerables.

---

# Autor

**David Carrasco**

Especialización en Desarrollo de Software  
Corporación Universitaria de Asturias  
2026

---

# Licencia

Proyecto desarrollado con fines académicos para la Especialización en Desarrollo de Software de la Corporación Universitaria de Asturias.
