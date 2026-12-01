# Asistente de apuntes con IA local

> **Estado: boceto.** He hecho pruebas con modelos locales (Ollama); el proyecto aún no tiene código publicado.

## Problema
Estudio con muchos PDF y notas. Buscar una definición o repasar un tema me cuesta más de lo que debería, y no quiero subir mis apuntes a servicios externos.

## Idea
Un asistente que responde preguntas sobre mis apuntes citando el fragmento de origen y genera preguntas de repaso. Todo corre en mi portátil.

## Cómo funcionaría
1. Indexar los apuntes (PDF y Markdown) en fragmentos.
2. Buscar los fragmentos relevantes para cada pregunta (RAG).
3. Responder con un modelo local y mostrar de dónde sale cada respuesta.

## Stack previsto
Python, Ollama y una base de datos vectorial ligera. Relacionado con [StudyFlow](https://github.com/Aybar17/StudyFlow), que ya prepara la parte de documentos.

## Primeros pasos
- [ ] Prueba mínima con un solo PDF.
- [ ] Medir si las respuestas citan el fragmento correcto.
