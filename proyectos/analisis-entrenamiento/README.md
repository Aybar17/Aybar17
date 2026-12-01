# Análisis de mi entrenamiento

> **Estado: boceto.** Todavía no hay código. Esta carpeta recoge la idea y el plan.

## Problema
Registro cada sesión de gimnasio, pero no sé responder con datos a preguntas sencillas: ¿progreso de verdad en cada ejercicio?, ¿cuánto volumen hago por grupo muscular?, ¿qué semanas fallo?

## Idea
Exportar mis registros reales (CSV de la app de entrenamiento) y analizarlos como un caso de ciencia de datos de principio a fin.

## Preguntas que quiero responder
1. Evolución de la carga estimada (1RM) en los ejercicios principales.
2. Volumen semanal por grupo muscular y su relación con el progreso.
3. Constancia: semanas completas, rachas y huecos.

## Stack previsto
Python (pandas, matplotlib) para la limpieza y R (ggplot2) para la visualización, como en la asignatura de Análisis Exploratorio.

## Primeros pasos
- [ ] Exportar el histórico y documentar las columnas.
- [ ] Limpiar nombres de ejercicios y fechas.
- [ ] Primer informe con tres gráficos.
