
Empiezo diario semanal

**Cosas que están:**

- Datos revisados y incoherencias/dudas detectadas y clasificadas para comentar con los médicos
- Primer baseline de inferencia
- Primer método provisional de evaluación de output
- Filtrado de frameworks de agentes \(crewAI y langchain\) → Langchain
- Diseño de la estructura de datos
- Revisión del SOTA \(work in progress\)

**Pendientes:**

- Iker: script conversión datos 

**Siguientes pasos:**

- Implementar agente baseline
- Analizar la situación de evaluación y pensar como evaluar
  - Gonzalo: pequeño esquema / transpas con los outputs / esquema gold y dificultades para tener la imagen mental. 
- Plantear bien experimentos y contrastarlo con el SOTA.
  - Qué memorias se van a usar
  - Cómo llevan a cabo el baseline de texto en el SOTA?
  - Pruebas y experimentos
  - Evaluaciones
  - Research questions
  - Casos críticos:
    - Si no hay pruebas complementarias gold:
      - Penalizar al modelo?
      - Saltar frase
      - Mejorar prompting?
      - Algún modelo lo hace bien / mal
      - Esto daría para su propio tema????
- Organizar reunión con los médicos.
- Ir escribiendo una memoria / diario
- Generar un postprocesado que del árbol/grafo salga cada caso rama

TODO: 
- Transparencias de outputs y golds para tener la imagen mental [✓]
	- Dificultades de la evaluación: 
		- Es una clasificación multiclase pero no sabemos a que clase pertenece cada predicción. Evaluar todas las combinaciones y asignar la de mayor nota ??
		- Que hacemos si el caso no tiene pruebas complementarias, solo exploración y tratamientos.
	- Actualizar transpa 16-19 con el nuevo input y output y la 20-21 para incluir el gt de tratamientos y la actualización de memoria
- Implementar agente baseline de texto plano [✓]
	- Se ha implementado un prueba sencilla para ver el funcionamiento. Parece que el modelo es capaz de seguir las instrucciones e indicar de forma clara que información desea almacenar en la memoria.
	- [[AgentClinic]] implementaba una memoria similar a la nuestra (lo comentan en el paper) pero en el código no aparece ninguna mención a ninguna memoria.
	- Duda: cuando se le presenta al agente el ground truth para que actualice su memoria no se si hacer una actualización desde cero (borrar toda la memoria y medirle al modelo que lo escriba todo de nuevo) o simplemente pedirle que añada al final de la memoria lo que crea conveniente (append)
	- Duda: El agente in-context responde a todo en español (como debe ser), pero el agente con memoria gestiona la memoria y responde en ingles. Creo que lo mejor es que gestione la memoria en ingles (porque al final eso va a ser lo que se perpetue) pero las respuestas deben ser en castellano
	- Duda: Cuando se le presenta el ground truth al modelo se le debe incluir las justificaciones o solo las entidades
- Implementación de la evaluación de la memoria []
- Cambiar modelo del judge (junto con prompts y procesamiento) [✓]