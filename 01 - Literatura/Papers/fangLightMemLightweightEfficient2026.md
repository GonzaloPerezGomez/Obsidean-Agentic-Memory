---
titulo: "LightMem: Lightweight and Efficient Memory-Augmented Generation"
autores: "Jizhan Fang, Xinle Deng, Haoming Xu, Ziyan Jiang, Yuqi Tang, Ziwen Xu, Shumin Deng, Yunzhi Yao, Mengru Wang, Shuofei Qiao, Huajun Chen, Ningyu Zhang"
año: "2026"
fuente: ""
DOI: "10.48550/arXiv.2510.18866"
citekey: "fangLightMemLightweightEfficient2026"
zotero: "zotero://select/library/items/RHGMU47K"
tags:
  - paper
  - agentic-reasoning
  - memoria
  - sistemas
estado: "#estado/en-progreso"
fecha_lectura: "2026-10-26"
valoracion: ⭐⭐⭐⭐⭐
---

# LightMem: Lightweight and Efficient Memory-Augmented Generation

## Metadatos

- **Autores**: Jizhan Fang, Xinle Deng, Haoming Xu, Ziyan Jiang, Yuqi Tang, Ziwen Xu, Shumin Deng, Yunzhi Yao, Mengru Wang, Shuofei Qiao, Huajun Chen, Ningyu Zhang
- **Año**: 2026
- **Publicación**: arXiv preprint (Zhejiang University)
- **DOI**: [10.48550/arXiv.2510.18866](https://doi.org/10.48550/arXiv.2510.18866)
- **Zotero**: [Abrir en Zotero](zotero://select/library/items/RHGMU47K)
- **Abstract**: Despite their remarkable capabilities, Large Language Models (LLMs) struggle to effectively leverage historical interaction information in dynamic and complex environments. Memory systems enable LLMs to move beyond stateless interactions by introducing persistent information storage, retrieval, and utilization mechanisms. However, existing memory systems often introduce substantial time and computational overhead. To this end, we introduce a new memory system called LightMem, which strikes a balance between the performance and efficiency of memory systems. Inspired by the Atkinson-Shiffrin model of human memory, LightMem organizes memory into three complementary stages. First, cognition-inspired sensory memory rapidly filters irrelevant information through lightweight compression and groups information according to their topics. Next, topic-aware short-term memory consolidates these topic-based groups, organizing and summarizing content for more structured access. Finally, long-term memory with sleep-time update employs an offline procedure that decouples consolidation from online inference. On LongMemEval and LoCoMo, using GPT and Qwen backbones, LightMem consistently surpasses strong baselines, improving QA accuracy by up to 7.7% / 29.3%, reducing total token usage by up to 38x / 20.9x and API calls by up to 30x / 55.5x, while purely online test-time costs are even lower, achieving up to 106x / 117x token reduction and 159x / 310x fewer API calls. The code is available at https://github.com/zjunlp/LightMem.

---

## Resumen

LightMem es una arquitectura de memoria agéntica ligera y de alta eficiencia bio-inspirada en el modelo cognitivo multietapa de **Atkinson-Shiffrin** (memoria sensorial, a corto plazo y a largo plazo). Resuelve el cuello de botella crítico de sobrecoste computacional y latencia de los sistemas de memoria actuales mediante tres módulos: filtrado sensorial rápido por compresión tópica, consolidación estructurada a corto plazo y, de forma crucial, una **actualización a largo plazo durante tiempo de reposo (*sleep-time update*)** que desacopla la consolidación profunda de la inferencia en tiempo real. Reduce el consumo de tokens hasta en más de 100× y las llamadas a APIs hasta en más de 300× en tiempo de prueba, mejorando a su vez la precisión de respuesta.

---

## Problema / Motivación

Aunque los sistemas de memoria agéntica (como Mem0, MemGPT, HippoRAG o A-MEM) permiten a los LLMs superar la interacción sin estado (*stateless*), adolecen de un problema operativo grave:
1. **Sobrecoste masivo de tokens y llamadas API**: Cada inserción de memoria desencadena múltiples llamadas a LLMs para extraer entidades, resolver correferencias o enriquecer grafos en tiempo de ejecución.
2. **Latencia interactiva inaceptable**: En asistentes conversacionales o agentes interactivos en tiempo real, el usuario no puede esperar segundos adicionales mientras la memoria se indexa y consolida.
3. **Falta de filtrado selectivo**: Se almacenan historiales con enorme redundancia textual, saturando la ventana de contexto y los almacenes vectoriales con ruido irrelevante.

---

## Metodología

Inspirado en la psicología cognitiva y en el modelo de memoria humana de Atkinson-Shiffrin, LightMem estructura su pipeline en tres módulos ligeros (*Light1, Light2, Light3*):

1. **Light1: Memoria Sensorial Inspirada en Cognición (*Sensory Memory*)**:
   - Actúa como filtro preliminar ultrarrápido ante la entrada bruta.
   - *Pre-Compressing Submodule*: Elimina tokens redundantes y ruido superficial mediante compresión ligera sin llamadas pesadas al modelo.
   - *Topic Segmentation Submodule*: Agrupa los turnos de diálogo en segmentos temáticos coherentes para estructurar el almacenamiento posterior.
2. **Light2: Memoria a Corto Plazo Orientada a Tópicos (*Topic-Aware Short-Term Memory - STM*)**:
   - Mantiene un buffer indexado con la estructura `{tópico, turnos de mensaje}`.
   - Cuando el número de tokens en el buffer alcanza un umbral predefinido, invoca una función de resumen conciso ($f_{sum}$), condensando la información en `{tópico, {resumen, usuario, modelo}}`.
3. **Light3: Memoria a Largo Plazo con Actualización en Tiempo de Reposo (*Long-Term Memory with Sleep-Time Update*)**:
   - **Soft Updates en Inferencia Online**: Durante la interacción en tiempo real con el usuario, las nuevas entradas se insertan directamente en una cola de actualización rápida sin reestructuración profunda, minimizando la latencia casi a cero.
   - **Sleep-Time Consolidation (Desacoplamiento Offline)**: Emulando la consolidación biológica de recuerdos que el cerebro humano realiza durante el sueño, la consolidación pesada (fusión de tópicos, resolución de contradicciones, poda y reindexación) se ejecuta de forma asíncrona cuando el agente entra en reposo o fuera de línea.

---

## Resultados Clave

- **Superación del SOTA**: Evaluado exhaustivamente sobre **LongMemEval** y **LoCoMo** utilizando como backbones familias GPT y Qwen.
- **Mejora en Precisión**: Aumenta la exactitud diagnóstica/QA hasta en un **+7.7%** (LongMemEval) y **+29.3%** (LoCoMo).
- **Eficiencia Global Drástica**:
  - Reduce el uso total de tokens entre **20.9× y 38×**.
  - Reduce el número de llamadas a APIs entre **30× y 55.5×**.
- **Eficiencia en Tiempo Real (Online Inferencia)**:
  - Al desacoplar la consolidación mediante *sleep-time update*, el coste en inferencia online se desploma: reducción de **106× a 117× en tokens** y entre **159× y 310× menos llamadas API**, permitiendo tiempos de respuesta instantáneos.

---

## Contribuciones Principales

1. **Arquitectura Atkinson-Shiffrin para LLMs**: Adaptación funcional rigurosa de las tres etapas de memoria (sensorial, corto plazo y largo plazo) a la ingeniería de sistemas agénticos.
2. **Mecanismo de Sleep-Time Update**: Desacoplamiento conceptual y técnico entre la inserción ligera en tiempo de prueba y la consolidación profunda offline.
3. **Eficiencia en órdenes de magnitud**: Demostración empírica de que un sistema de memoria no necesita ser computacionalmente costoso para superar a los baselines densos del estado del arte.

---

## Limitaciones

- Si se formulan consultas sobre eventos ocurridos inmediatamente antes de que se ejecute el proceso de *sleep-time consolidation*, el sistema depende de la recuperación directa del buffer de corto plazo sin consolidar.
- El agrupamiento de tópicos en la etapa sensorial depende de heurísticas y modelos ligeros que pueden requerir ajuste en dominios altamente especializados.

---

## Resaltados y Anotaciones

> [!quote] Resaltado (p. )
> Despite their remarkable capabilities, Large Language Models (LLMs) struggle to effectively leverage historical interaction information in dynamic and complex environments. Memory systems enable LLMs to move beyond stateless interactions by introducing persistent information storage, retrieval, and utilization mechanisms. However, existing memory systems often introduce substantial time and computational overhead. To this end, we introduce a new memory system called LightMem, which strikes a balance between the performance and efficiency of memory systems. Inspired by the Atkinson–Shiffrin model of human memory, LightMem organizes memory into three complementary stages. First, cognition-inspired sensory memory rapidly filters irrelevant information through lightweight compression and groups information according to their topics. Next, topic-aware short-term memory consolidates these topic-based groups, organizing and summarizing content for more structured access. Finally, long-term memory with sleep-time update employs an offline procedure that decouples consolidation from online inference. [#ffd400]

---

> [!quote] Resaltado (p. 3)
> Analogous to the human memory, we design LightMem as shown in Figure 2, which consists of three light modules: Light1 implements an efficient Sensory Memory Module that selectively preserves salient information from raw input, Light2 realizes a topic-aware STM Module for transient information processing, and Light3 provides an LTM module designed to minimize test time update latency with a sleep time update mechanism. [#ffd400]

---

> [!quote] Resaltado (p. 5)
> Soft Updating at Test Time. At test time, when memory entries arrive, LightMem directly inserts them into LTM with soft updates, thereby decoupling the update process from online inference. Due to real-time updates being converted to direct insertions, interaction latency is significantly reduced. [#ffd400]

---

## Ideas y Conexiones

- Resuelve el principal talón de Aquiles de arquitecturas como [[A-MEM]] y [[Mem0]]: en A-MEM cada nota nueva dispara múltiples llamadas reflexivas y actualizaciones retrospectivas de vecinos en tiempo real; LightMem demuestra que ese proceso debe retrasarse al "tiempo de sueño" (*sleep-time*).
- Conecta biológicamente con [[gutierrezRAGMemoryNonParametric2025]] (HippoRAG 2) y [[behrouzTitansLearningMemorize2024]] (Titans): mientras HippoRAG emula el hipocampo y Titans la plasticidad neural, LightMem emula la macroestructura cognitiva de Atkinson-Shiffrin y la consolidación durante el sueño (transferencia hipocampo $\rightarrow$ neocórtex).
- Esencial para el despliegue práctico en producción: rebaja la barrera económica y de latencia para implementar memoria persistente en agentes reales.

---

## Notas Relacionadas

- [[Agentic Memory]] — Paradigma de memoria agéntica
- [[LightMem]] — Nota conceptual del framework
- [[Mem0]] — Baseline de memoria conversacional superado en coste
- [[A-MEM]] — Memoria Zettelkasten estructurada
- [[HippoRAG]] — Enfoque bio-inspirado complementario
- [[LOCOMO]] — Benchmark de evaluación utilizado
- [[weiSurveyAgenticReasoning2026]] — Survey fundacional
