# Clase 17 · 1/12 · Agentic Enterprise (2): de un prototipo fallido a un comité de agents gobernado (caso MREP)

**Docente:** Matías Zabaljauregui.
**Fecha:** martes 1/12/2026 (clase 17 del curso, según [el calendario](../notas/calendario-y-logistica.md)).
**Material del campus:** no hay grabación ni transcripción de esta clase: la grabación de Zoom ya había vencido el 14/12, cuando se intentó bajarla. Este resumen describe solo las slides que el docente subió al campus ([`../campus/clase-17/slides_clase2_v4.pptx`](../campus/clase-17/slides_clase2_v4.pptx), 51 slides, y [`../campus/clase-17/agenda_curso_slides.pptx`](../campus/clase-17/agenda_curso_slides.pptx), 16 slides; ninguno tiene notas del orador), no lo que se dijo en clase. No sé qué se explicó, qué se preguntó, qué se demostró ni qué se anunció de viva voz. Lo que sale de la agenda lleva "(agenda, slide N)" y lo que sale de la otra presentación lleva "(slide N)". Las slides 6, 18, 24, 25, 35 y 38 son solo figuras, y la 44 es una figura con un pie de texto: de las figuras no extraje nada.

## En una frase
Según las slides, la clase cuenta cómo un prototipo que enamoró en la demo (el Investment Thesis Generator de ACME Research, el caso usado en las slides) fracasó en el "Día 2", y cómo se rediseña en dos pasos: primero un solo agent bien acotado (MarketDataAgent) y después un comité de agents con roles, handoffs, un gate de compliance y señales de degradación. La pregunta que atraviesa todo es "Cuando el sistema comete un error, ¿quién es el responsable (owner)?" (slide 51).

## Cómo encaja con la numeración del curso
- La agenda numera sus clases dentro de un bloque: la de este día es "Clase 2" y la siguiente es "Clase 3" (agenda, slides 3 y 5). La slide 1 de la agenda dice "Agenda de esta clase y de la próxima", y las slides no mencionan ninguna "Clase 1".
- El calendario del curso (no las slides) ubica la clase 16 el 26/11, la 17 el 1/12 y la 18 el 3/12. Por eso, y solo como inferencia mía, la "Clase 2" de la agenda sería la clase 17 y la "Clase 3" sería la clase 18. Las slides no traen fechas ni el nombre "Agentic Enterprise" dentro de su texto (el nombre está en el título del archivo del campus).

## Recorrido por las slides

**Agenda del bloque (agenda, slides 1 a 6)**
- El arco del curso es de cinco estados de MREP: prototipo, un agent, un comité, el sistema y "En producción" (agenda, slide 2). Cada etapa "resuelve lo que la anterior dejó abierto". La cita de cierre de esa slide: "Una demo funcional no es evidencia de preparación para producción."
- La agenda plantea dos presentaciones: la evolución de MREP y el sistema completo (agenda, slide 3), con tiempos estimados: sección 1 de 12 a 15 min (slides 1 a 8), sección 2 de 30 a 35 min (slides 9 a 28), sección 3 de 33 a 38 min (slides 29 a 51) y "MREP completo" de 50 a 60 min (35 slides, 17 vistas de arquitectura). El archivo de "MREP completo" figura como `MREP_slides.pptx` y no está entre el material del campus de esta clase.
- La agenda enlaza los cuatro hallazgos del Día 2 con lo que cubre hoy y lo que deja para la clase siguiente (agenda, slide 4; ver "Conceptos clave").

**Sección 1 · El punto de partida (slides 1 a 8)**
- Presenta ACME Research y MREP (slides 2 a 4), los cuatro hallazgos del Día 2 (slide 5) y por qué sin un harness de evaluación "la calidad es una opinión" (slide 7). La slide 8 es el mapa de la clase: el fracaso, un agent, un comité y, a continuación, el sistema.

**Sección 2 · Un agent (slides 9 a 28)**
- Diferencia una cadena de prompts de un agent (slide 10), compara una aplicación LLM con un sistema agéntico (slide 11) y plantea el límite de autonomía (slide 12).
- Baja a un agent concreto: principios de diseño de tools (slide 13), el contrato de `get_economic_indicator` (slide 14), la división de responsabilidades entre agent e infraestructura (slide 15) y las decisiones de diseño del MarketDataAgent (slide 16).
- Cierra con lo que ADK no resuelve (slide 17), costos y elección de modelos (slide 19), restricciones de gobernanza (slide 20), Model Armor (slide 21), los cinco desafíos del Día 2 (slide 22), cuatro governance gates (slide 23), antipatrones (slide 26), la prueba de esfuerzo de AgentOps (slide 27) y un resumen de lo que sumó la sección (slide 28).

**Sección 3 · Un equipo de agents (slides 29 a 51)**
- Cuándo conviene dividir en varios agents y cuándo no (slides 30 a 33), cómo se define un rol y el mapeo de roles de MREP (slides 34 a 37), madurez de orquestación (slide 39), cinco modos de falla (slides 40 y 41), observabilidad (slide 42), el antipatrón de las islas de orquestación personalizada (slide 43), agents de otras organizaciones por A2A (slide 44), trade-offs y heurística de decisión (slides 45 y 46), la prueba de presión del comité (slides 47 y 48), la capacidad de plataforma (slide 49) y el cierre (slides 50 y 51).

## Conceptos clave
- **Caso MREP.** "Macro Research and Education Platform": el sistema de inteligencia de mercado de ACME Research, "una firma (ficticia) de research de inversiones" (slide 3). Produce tesis de inversión con datos de SEC filings, earnings, FRED (CPI, PIB, tasas), reportes de industria y noticias (slides 3 y 4). ACME es "un ejemplo deliberadamente ficticio" (slide 3).
- **Los cuatro hallazgos del Día 2** (slide 5): cumplimiento (declaraciones prospectivas sin los disclaimers exigidos por la SEC), systems of record "obsoletos e inconsistentes", seguridad (violación de egress de VPC-SC y tres horas de depuración porque los logs estaban en otro proyecto) e identidad y autonomía (usuarios que tenían que dispararlo y una identidad federada distinta por miembro del equipo). La agenda los cruza con lo que resuelve el comité y lo que queda para la clase siguiente: por ejemplo, para cumplimiento, "Compliance Agent como gate; máx. 3 revisiones" hoy y "Auditoría inmutable, decision replay" después (agenda, slide 4).
- **Agent frente a cadena.** "La señal delatadora: ¿Puede el sistema cambiar su plan en función de los resultados de las tools? Si no puede, es una cadena, no un agent." (slide 10).
- **Límite de autonomía.** Todo agent destinado a producción necesita definir lo que puede hacer de forma independiente, lo que requiere aprobación y dónde debe detenerse y escalar (slide 12).
- **Contrato de una tool = context engineering.** Nombre descriptivo, descripción que explica cuándo usarla, schema con tipos estrictos y tipo de retorno que incluye `as_of` para saber si el dato es reciente (slides 13 y 14).
- **Agent frente a infraestructura.** El agent razona y pide tools; la infraestructura las ejecuta, hace cumplir permisos, presupuestos y timeouts, persiste el estado y registra (slide 15).
- **Cuatro governance gates.** Revisión de arquitectura, de seguridad, DevSecOps y de cumplimiento (slide 23). "Salteate esos elementos y crearás shadow AI." La gobernanza debe operar "como un ciclo de vida" y no como una aprobación única.
- **Cuándo dividir.** Umbral práctico de un single agent: menos de 12 tools, menos de 32K tokens de contexto activo, una persona coherente y flujo lineal o con ramificaciones (slide 31). Señales que pueden justificar varios agents: dominios distintos, puntos de handoff naturales, trabajo paralelo, permisos por rol y requisitos de confiabilidad distintos (slide 32).
- **AI Squad.** "3 a 5 agents por SME", presentado como "una heurística, no un límite arquitectónico estricto" (slide 33).
- **Rol bien definido.** Name, Responsibility, Tools, Boundaries y Handoffs (slide 34).
- **Cinco modos de falla multi-agent.** Bucle infinito, inanición de contexto, acciones en conflicto, autonomía descontrolada y difusión de culpas, cada uno con su prevención (slide 40). Las slides los llaman "emergentes" (slide 41).
- **AgentOps y EvalOps.** AgentOps opera agents en producción; EvalOps evalúa el comportamiento con regresión, trayectorias y benchmarks (slide 42). "AgentOps y EvalOps «no son meros agregados opcionales. Son requisitos del Día 1»" (slide 7).
- **Madurez de orquestación.** Default (agente único), Delegation (supervisor con sub-agents) y Teams (agents coordinados con sesiones independientes) (slide 39).

## Ejemplos y casos de las slides
- **Demo de ACME.** "30 min" por tesis en lugar de "3 días"; "El principal stakeholder aprobó el piloto." (slide 3). Después "Llegó el Día 2, y ahí fue donde el progreso se estancó."
- **MarketDataAgent** (slides 16, 27 y 28). Un agent con modelo `gemini-3.5-flash`, una instrucción de tres oraciones y una sola tool sobre FRED. Cifras de la prueba de esfuerzo: unos US$ 0,02 a 0,05 por consulta, 10.000 solicitudes diarias, máximo 2 clarificaciones y 10 iteraciones. Alertas: errores de FRED mayores al 2 % en 5 min, tasa de clarificación mayor al 15 %, costo p95 mayor a 3 veces el p50. Hay un dueño sin resolver: Platform Team es dueño del runtime, Research Data Team de la tool, y la pregunta queda abierta para el comportamiento (slide 27).
- **Tool bien nombrada.** Renombrar `search_data`, `query_data` y `fetch_data` llevó la precisión de selección de tools "60% → 90%" (slide 14). Si el agent usa por defecto el CPI cuando el usuario quería PCE, la slide habla de una posible asignación incorrecta de US$ 50 M.
- **Modelo por rol.** Research Director en nivel de pensamiento Low y Thesis Generator en High (slide 19). La slide da costo de Flash-Lite frente a Pro de "≈ 1/10" y una interacción que pasa de 3 a 15 pasos de razonamiento.
- **Model Armor.** Un caso en que las reglas por defecto de detección y enmascaramiento de PII "hicieron que el agent fuera materialmente menos útil", y hubo que ajustar la política (slide 21).
- **Pipeline de tres agents en cadena** (slide 30): el Research Agent devuelve datos que el Analyst no puede parsear, el Writing Agent avanza con un análisis incompleto y dos agents intercambian mensajes sin progresar.
- **120 mensajes** entre un Analyst y un Reviewer en una demo financiera por un problema de formato (slide 33).
- **Comité de MREP** (slides 4, 36, 37 y 50). Research Director (supervisor), Market Analyst y Macro Economist (workers de datos), Thesis Generator ("No tiene tools: solo razona") y Compliance Agent (gate que aprueba, devuelve un máximo de 3 veces o escala a un humano). Costo estimado US$ 0,15 a 0,40 por tesis y 15 a 45 s por la ruta secuencial (slide 47).
- **Pruebas de presión del comité** (slide 48). Señales de degradación: rechazo de compliance mayor al 20 % para investigar y mayor al 30 % para escalar; tokens por tesis con p95 mayor a 3 veces el p50; fidelidad del handoff menor al 70 %; completitud de punta a punta con objetivo mayor al 85 %.
- **Casos de otras fuentes que citan las slides** (solo con el nombre de la fuente): un bucle de delegación que quemó "170k tokens" en 15 minutos (slide 41); "17,2x vs 4,4x" de amplificación de errores en topologías peer-to-peer frente a supervisor-worker, y un "techo de saturación" del 45 % atribuido a DeepMind (slide 41); "40%" del código personalizado redundante dos semanas después de una demo (slide 43); consultas a Gartner sobre sistemas multi-agent "+1.445%" (slide 30); "88% vs 74%" de ROI positivo en early adopters frente al promedio (slide 33); "15%" de tomadores de decisiones de IA con aumento del EBITDA, atribuido a Forrester, Predictions 2026 (slide 22). No verifiqué ninguna de estas cifras.
- **A2A con otras organizaciones** (slide 44). MREP se conecta por A2A con un agent de un proveedor de datos, uno del cliente y uno de un organismo regulador que valida la tesis desde afuera. "MCP conecta un agent con sus tools."

## Recomendaciones que dan las slides
- "Empezá con un agent. Dale un rol coherente, tools adecuadas y suficiente contexto. Agotá ese diseño antes de recurrir a la complejidad multi-agent." (slide 30).
- Heurística de siete pasos (slide 46): empezar con un single agent; si alcanza, quedarse con tools MCP; si no, identificar la descomposición natural; diseñar límites de roles y handoffs explícitos; elegir el patrón más simple ("secuencial antes que paralelo"); emparejar modelos con roles; invertir en trazabilidad distribuida.
- "La secuencia que funciona es la inversa: decidí quién operará el sistema en producción y luego elegí la tecnología." (slide 17).
- Resistir el tool sprawl "hasta que la arquitectura se gane esa complejidad" (slides 16 y 17).
- Compliance como gate y no como autor, con el feedback loop acotado a 3 revisiones (slide 37).
- "Apegate a frameworks con respaldo de la industria." Construir solo lo que diferencie al sistema (slide 43).
- "Si no podés responder a estas preguntas con números específicos, no despliegues." (slide 27). Los números "deben establecerse con los expertos de dominio humanos" (slide 48).
- Cada control necesita un equipo que reciba la alerta, alguien que lo apruebe antes del go-live y un propietario que lo mantenga (slide 20).
- Antipatrones nombrados (slide 26): "Agent solo de nombre", "El prototipo es producción" y "El agent omnisciente".

## Lo que anuncian las slides para la clase siguiente
- La agenda dice que la clase 3 del bloque "agrega a MREP: el harness" (agenda, slide 5), con la cita "El agent y el modelo son commodities hoy en día; el harness es el diferenciador." Y agrega: "La próxima clase no agrega agents: agrega todo lo que los rodea." (agenda, slide 4). Si este es el tercer día del calendario, esa clase sería la 18 (jueves 3/12), última del curso (inferencia mía, por el calendario).
- Seis bloques (agenda, slides 6 a 12):
  1. Seguridad, identidad y guardrails: identidad por agent, perímetro, mínimo privilegio, tres capas de guardrails, MCP, OWASP (el Agentic Top 10, ASI01 a ASI10) y Least Agency.
  2. Construir y desplegar: seis etapas (PoC, HLD, revisión de seguridad, ARB, staging y producción), ADRs, entornos y residencia, resiliencia, control de costos y Agent Runtime.
  3. Compliance: estado, memoria y auditoría: cuatro tiers de memoria, auditar el porqué, decision replay, amnesia elegante y write-back gobernado.
  4. AgentOps y EvalOps: rails, pirámide de evaluación, drift cognitivo, HITL, circuit breakers y kill switch.
  5. Ingeniería de plataforma: CI/CD no determinista, shadow y canary, paved road, costos por equipo y AI Center of Excellence.
  6. Modelo operativo y estrategia: Service-as-Software, AI Squad, madurez, riesgos estratégicos y Culture as Code.
- Las slides de cada bloque nombran además el Agent Bill of Materials (agenda, slide 8), SAIF 2.0 (agenda, slide 9), el Agent Registry (agenda, slide 10), los arquetipos DORA (agenda, slide 11) y Applied AI Engineering (agenda, slide 12).
- En vivo: "la arquitectura implementada en Google Cloud" (agenda, slide 1), con una slide de lo ya medido (agenda, slide 13). La agenda dice que cada control tiene "una prueba repetible: bloquea lo prohibido y deja pasar lo legítimo". Están en construcción: release con shadow y canary, evaluación continua, kill switch y auditoría completa.
- Al final: el registro de decisiones contra la evidencia, con las 15 decisiones de MREP marcadas como impuesto y medido, parcial, sustituido por costo o no desplegado por permisos (agenda, slide 14). Y el cierre del arco del curso (agenda, slides 15 y 16): "El modelo no es el cuello de botella. Tu organización lo es."
- Las slides no hablan de tareas, entregas ni evaluación del curso.
