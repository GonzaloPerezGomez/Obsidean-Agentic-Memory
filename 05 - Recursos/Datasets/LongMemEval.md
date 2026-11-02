---
titulo: "LongMemEval"
tags:
  - dataset
  - recurso
  - memory
  - evaluation
  - long-term
  - temporal
aliases: ["LongMemEval Benchmark"]
fuente: "https://github.com/zep-ai/longmemeval"
fecha_creacion: "2026-10-26"
---

# LongMemEval

## Descripción

> Benchmark riguroso diseñado para evaluar las capacidades de memoria a largo plazo y razonamiento temporal en agentes LLM a lo largo de horizontes conversacionales muy extensos y sesiones múltiples.

A diferencia de los tests tradicionales de "aguja en el pajar" (*needle-in-a-haystack*) que solo miden recuperación léxica en contextos estáticos, LongMemEval evalúa si el agente es capaz de rastrear cambios de estado temporal (hechos que eran ciertos en el pasado pero cambiaron), resolver correferencias complejas a través de semanas de diálogo e integrar información dispersa en distintas sesiones sin degradación por fatiga de contexto.

## Características Principales

- **Dimensiones de evaluación:**
  - *Razonamiento temporal:* Distinguir el estado actual frente a estados históricos obsoletos.
  - *Síntesis cross-session:* Combinar pistas fragmentadas en diferentes conversaciones.
  - *Retención factual y de preferencias:* Consistencia sobre atributos del usuario a largo plazo.
- **Métricas:** Exactitud de respuesta (QA Accuracy), fidelidad temporal y latencia de recuperación.

## Papers que lo utilizan en la bóveda

- [[rasmussenZepTemporalKnowledge2025]] — Evaluación de la arquitectura de grafos temporales Zep, alcanzando mejoras de hasta un 18.5% en razonamiento temporal frente a MemGPT.
- [[fangLightMemLightweightEfficient2026]] — Evaluación de LightMem, logrando un aumento de hasta 7.7% en precisión con una reducción de más de 30× en llamadas a API.
