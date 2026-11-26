# Clase 15 · 19/11 · Gobernanza en la práctica: ciclo de vida de un agente y demo de respuesta a incidentes en Google Cloud

**Docente:** Matías Zabaljauregui.
**Material del campus:** solo la grabación (2:06, última marca de la transcripción). El campus no tiene slides de esta clase. Todo lo que el docente mostró en pantalla (diagramas, archivos, la consola de Google Cloud, el agente en funcionamiento) se describe acá solo a partir de lo que dice en el audio. Él mismo dice "Vamos a ver en un Slide que la gobernanza atraviesa un poco las las diferentes etapas" [00:03], pero la transcripción no registra qué se proyectaba en cada momento.

**Calidad de la transcripción:** es mala, como en la [clase 14](clase-14.md). Los hilos se siguen, pero casi todo nombre propio sale deformado. Google Cloud aparece como "Chipi", "C, C, P" o "Sicipi". Guardrails sale "Garrays", "Garrals", "Gardel" o "Garronels". Model Armor sale "modelar árbol" o "modelar armon". ADK sale "A. D. K." o "Dk". El protocolo A2A sale "Etlou" y su Agent Card sale "Ejem Kart". BigQuery sale "Bitcoin", "big querming" o "Big Wadry". Langfuse sale "anfieus" o "Landfue". La herramienta de línea de comandos del ciclo de vida sale "Asia en C. Li", "esencial", "Scc. Live" o "si el hay": es *agents-cli* de Google (<https://google.github.io/agents-cli/>): el docente habla de la versión 1.15, que salió en PyPI el 17/11/2026, dos días antes de la clase. Cuando escribo un nombre sin que la transcripción lo diga claro, lo marco como probable. El `.txt` junta las intervenciones largas bajo un solo minuto (la primera del docente, que empieza en [00:02], llega hasta casi [00:19]), así que el minuto de cada cita sale del `.vtt`. Hay pasajes que no se pueden leer y los marco como (transcripción dudosa): el tramo de [00:07] a [00:08], el de [01:09] a [01:10] y el de [01:40] a [01:42].

## En una frase
La [clase 14](clase-14.md) dejó la teoría de los planos de control (guardrails, motores de políticas, Agent Gateway, Agent Registry). Esta clase la lleva a la práctica con una demo que el docente terminó pocos minutos antes de empezar: un sistema de respuesta a incidentes con tres agentes (un coordinador y dos especialistas) desplegado en Google Cloud. La demo sirve para recorrer dos cosas: el ciclo de vida completo de un agente, de la especificación a la observación, armado con un asistente de código, y un mapa de dónde vive cada control (identidad, red, filtrado de contenido, permisos). No llegan a ver todo: el docente dice que se quedó corto de tiempo y que seguirá en el encuentro siguiente con seguridad, permisos y alertas.

## Recorrido de la clase

**[00:00] Apertura**
- Saludos y espera de unos minutos. El docente pregunta si alguien probó la herramienta de línea de comandos que mencionó antes, para construir agentes con comandos y skills. El docente asume que no la probaron [00:01].
- Un alumno pregunta si esa herramienta incluye también la parte de seguridad. El docente dice que es una excelente consulta y que la demo va a mostrar cómo los dos ejes (ciclo de desarrollo y gobernanza) se van intercalando.

**[00:02] Por qué empezar con un ciclo de vida automatizado**
- El docente dice que la última versión de la herramienta (la 1.15, que bajó dos días antes) empieza a traer cosas de despliegue y de monitoreo, y que recién ahora aparece el soporte para el flywheel (construir casos de evaluación a partir de trazas de tráfico real) [00:03]. Dice que son capacidades "super super nuevas" y "medio experimentales" [00:04]. Los despliegues dependen de decisiones de gobernanza: qué gateway usar, sobre qué infraestructura correr, con qué identidad.
- Aclara que usar la herramienta no te ata a ADK: hay soporte para distintos frameworks [00:04]. Lo que le interesa es la estrategia: usar skills de Claude Code para prototipar, evaluar, corregir, volver a evaluar, decidir el despliegue y monitorear, con la mayor automatización posible [00:05].
- La implementación de los agentes "me llevó 20 min", y los dos días restantes se fueron en configurar seguridad y guardrails [00:06]. Cita "la tendencia es no escribir código" [00:07]: el asistente también escribe el Terraform y las plantillas de Model Armor (probablemente así, la transcripción dice "templates de model árbol") necesarias para llegar del prototipo a producción [00:07].
- Aclara que la herramienta hoy está "casada" con Google Cloud y no implementa despliegues a otros destinos (cree que los estaban implementando), y que se puede extender porque es código abierto [00:08]. Las skills se construyen sobre los frameworks agénticos y no los reemplazan [00:09].

**[00:09] Las fases del ciclo de vida (descritas desde el audio)**
- La secuencia que describe: especificar, generar el proyecto, construir, evaluar, desplegar, observar, con una compuerta (gate) antes de desplegar. Dice que son 8 fases y no las nombra todas. Es una propuesta y se puede saltear alguna, por ejemplo publicar [00:11]. "Te ahorra un montón de tiempo" [00:11].
- **Especificar** [00:12]: con una conversación con Claude Code se termina en un archivo de especificación. El asistente pregunta cosas que no se habían pensado: restricciones y métricas de éxito. Cada paso se aprueba antes de pasar al siguiente.
- **Armar el proyecto (scaffold)** [00:13]: genera la estructura, unos 60 archivos. Es trabajo aburrido que el asistente resuelve. Dice que el repositorio de la herramienta trae recetas (plantillas de casos de uso ya implementados) para no empezar de cero [00:14].
- **Evaluar** [00:14]: se pueden correr evaluaciones y compararlas. La herramienta trae 17 métricas incorporadas (sin respaldo fuera de la clase). También permite sintetizar usuarios sintéticos con conversaciones de varios turnos y perfiles más adversariales [00:15].
- **Desplegar** [00:15]: tiene muchísimos parámetros (infraestructura, identidad). **Observar** [00:16]: "No hay gobernanza si si no hay este análisis de de tráfico en tiempo real" [00:16]. La herramienta inserta en el agente un plugin que usa BigQuery Agent Analytics (la transcripción dice "Bitwill y Analytics") junto con Cloud Trace y BigQuery (la transcripción dice "Cloud, trades y Big Wadry"), para reconstruir un incidente concreto [00:16]. Cloud Logging lo nombra más adelante [00:40].
- "Todo eso se hace sin escribir una línea de código" [00:17]. Si alguien no quiere desplegar y gastar en infraestructura, puede quedarse antes del despliegue y evaluar en local [00:17].
- Recomendación: "no arranquen de 0" [00:18]. Vale usar los arquetipos y los casos de uso conocidos como ejemplo para el propio caso.

**[00:19] Pregunta sobre alternativas y dónde está el valor**
- Un alumno preguntó cuáles son las otras herramientas parecidas. El docente contestó que solo se anima a recomendar esta "porque es la que conozco" [00:20]. Sabe que existen otras pero no las usó, y propuso buscar alternativas si el grupo quiere. Aclaró que el objetivo del día no es hablar de la herramienta [00:21].
- Su respuesta de fondo [00:21]: el valor no está en la herramienta sino en el ciclo de desarrollo. La idea es integrar lo visto en el curso y mostrar que se puede implementar con asistencia, sin escribir todo de cero. La conexión con la gobernanza es poder armar con facilidad experimentos repetibles: evaluaciones offline, la compuerta, el registro y una identidad SPIFFE asignada en el despliegue [00:22].
- Dice que la documentación es buena y que hay una skill para acceder a ella. Claude se confunde entre versiones, y con la skill resuelve más rápido [00:23]. También recomienda un plugin de seguridad de Google Cloud (el nombre sale deformado: "desectrities", transcripción dudosa) [00:25].

**[00:24] La demo y su advertencia**
- "La demo es es un poco este un experimento" [00:24]. Está en construcción y tiene aristas. Mostrará cómo se implementan los gateways, las políticas, el registro, cómo se asignan las plantillas de Model Armor, cómo mejora el agente con las repeticiones y cómo se recuperan trazas de producción para armar casos de evaluación [00:24].
- El sistema es multiagente jerárquico: un coordinador y dos especialistas que descubre en tiempo de ejecución. El coordinador no tiene ningún endpoint ni identidad escritos en el código [00:26]. Los tres agentes son un coordinador, un agente de analítica que correlaciona trazas y eventos y devuelve un diagnóstico, y un agente de comunicación que redacta el mensaje para los usuarios con evidencia concreta [00:26].
- "El sistema de nuevo es la excusa honestamente" [00:28]. Pide fijarse en dos cosas: el ciclo de vida de 8 fases con artefactos concretos, y el mapa de gobernanza.

**[00:28] El mapa de gobernanza: dónde vive cada control**
- Quiere ver dónde vive la identidad del agente, el control de red y el filtrado de contenido, ahora como infraestructura y no como parte del código [00:28]. Dice que pasa a infraestructura porque permite reutilizar, gobernar y hacer cumplir, y porque filtrar contenido muchas veces responde a requisitos de cumplimiento o a decisiones del negocio [00:29].
- Menciona "el principio de menor privilegio" [00:29] como uno de los que permiten construir arquitecturas de confianza cero. Son cuatro lugares distintos con mecanismos distintos, y la mayoría de las veces el diseño sale mal por confundirlos [00:29].
- Muestra un diagrama (descrito desde el audio): cada caja es un agente, con su objetivo y, abajo en rojo, su perfil de riesgo, que indica qué controles corresponden. Dice que algunos agentes leen telemetría y que los tres la escriben [00:31].

**[00:32] Intro breve al protocolo entre agentes (A2A)**
- Un alumno pidió una introducción. El docente dice que en los últimos 18 meses el sustrato de interoperabilidad convergió a 2 o 3 protocolos, comparable al stack TCP/IP en los comienzos de Internet, y que el último se agregó "hasta hace una semana" [00:32] (sin respaldo fuera de la clase). MCP da interoperabilidad vertical, con herramientas, y A2A da interoperabilidad horizontal entre agentes [00:33].
- A2A resuelve el descubrimiento mediante una *Agent Card* (la transcripción dice "Ejem Kart"): un manifiesto con capacidades, opciones de autorización y de transporte [00:34]. Cuando un agente se registra en el registry, otro puede consultar por capacidades y recibir la lista, incluso de otros proyectos, otras nubes o fuera de la nube [00:35]. Dice que la Linux Foundation adoptó el último protocolo y gestiona el conjunto, "una suerte de Internet de agentes" [00:36].
- Promete ver el detalle cuando lleguen a los sistemas multiagente [00:37]. Lo repite con "Todavía no oímos arquitecturas multiagénicas" [01:15] (probablemente "no vimos"), aunque antes habló de subagentes "como veníamos estudiando" [00:43].

**[00:37] El caso de uso**
- El sistema de respuesta a incidentes tiene que entender qué pasó, decidir qué comunicar y coordinar ambas cosas con todos los controles [00:37]. La decisión de diseño más importante es de dónde salen los datos: el sistema investiga su propia telemetría. El objetivo final es que el equipo diagnostique problemas de otros agentes. Dice que esto existe en la industria y se suele disparar cuando un agente cruza un umbral de una métrica [00:38].
- Un alumno preguntó si este es el agente evaluador que habían mencionado. Respondió que por ahora es un "mutante": solo se autodiagnostica, porque todavía no implementó la demo completa [00:39]. Menciona que ya hay plataformas de *red teaming* con agentes que atacan a otros en producción, y la idea de delegar a equipos agénticos lo que hacían equipos humanos, por la velocidad y la escala [00:39].
- Los riesgos de cada agente son de naturaleza distinta: el coordinador tiene entrada y salida al mundo real, el de correlación accede a componentes internos de la infraestructura, y el de comunicación tiene salida de contenido. Por eso cada uno se gobierna con un mecanismo distinto [00:42].

**[00:43] Tres servicios separados y los gateways de ingreso y egreso**
- Decisión de diseño que reconoce un poco forzada: desplegar tres servicios separados y no tres subagentes en el mismo proceso. Cada uno tiene su propia identidad criptográfica, su ciclo de despliegue y su política de red. Complejiza la historia, "pero nos da justamente el objeto de estudio para la gobernanza" [00:43]. Reconoce que cuesta más (complejidad, infraestructura, latencia) y que es un ejemplo pedagógico [00:50].
- Adelanta que un gateway no define exactamente un perímetro: es un proxy que analiza el tráfico entre agentes y usuarios o entre agentes y servicios, con características contraintuitivas [00:45]. La primera: el coordinador le responde al usuario por el gateway de ingreso, sin pasar por el de egreso, porque la respuesta es parte de la misma transacción [00:46].
- Un alumno intentó entender si ingreso, coordinador y egreso funcionan como un bloque. El docente contestó que muchas veces un solo componente implementa ingreso y egreso, y que aquí se dividen las responsabilidades en dos. Pregunta y respuesta son una sola transacción: "entra y vuelve por la misma puerta" [00:49]. Los gateways corresponden a los modos de Agent Gateway de cliente a agente (Client-to-Agent, ingreso) y de agente a cualquier destino (Agent-to-Anywhere, egreso; la transcripción dice "To Anyware") [00:49].

**[00:51] Pregunta: ¿es un patrón ReAct?**
- Un alumno preguntó si la relación entre coordinador y correlador es una especie de ReAct. El docente dijo que no: no hay bucle autónomo. El coordinador le pide una tarea al de correlación y este devuelve el flujo y los datos. "Es un solo turno" [00:51]. El alumno señaló que poder volver a pedir datos cambiaría el arquetipo, y el docente respondió "Sí, absolutamente" [00:51].
- La única condición impuesta es "no redactar ninguna respuesta sin evidencia concreta" [00:52]. El agente de correlación tiene que devolver evidencia y el de comunicación tiene que incluirla.

**[00:52] El registro: tres agentes registrados**
- Abre el registro (consola de Google Cloud, descrito desde el audio) y muestra que están los tres agentes de la demo. El registro suma automáticamente muchos agentes administrados. Hay una política que dice "descubrí especialistas, pero no utilices ninguno que no esté registrado" [00:53].
- Recuerda los cuatro tipos de componentes que se registran: agentes, servidores MCP, endpoints y skills. Con skills curadas se pueden poner políticas que impidan usar cualquier cosa fuera del registro [00:54].

**[00:55] El playground y la primera ejecución**
- Muestra el playground (la interfaz web de ADK corriendo en la nube, "nada de esto está corriendo local") [00:55]. Hace una primera consulta. Dice que puede fallar y que no está del todo probado [00:56]. Funciona: el coordinador recibe la pregunta, entiende que no la puede contestar solo, busca un especialista en el registro, lo llama y compone la respuesta [00:56].

**[00:57] "¿Funciona? ¿Funciona bien?"**
- Una respuesta no prueba nada: "Eso no es una medida, como sabemos" [00:58]. Dice que "la distancia entre decir que funciona y que funciona bien" [00:58] es el trabajo del resto de la clase. Presenta nueve preguntas asociadas a las fases del ciclo; en el audio solo alude a algunas (qué significa "bueno", qué se mide y cómo, si se puede confiar en producción, qué pasa con el tráfico y el contenido), y el campus no tiene slides. Dice que si no alcanzan el tiempo lo continúan en el encuentro siguiente y que el flywheel hace volver a empezar con tráfico real [00:58].

**[01:01] Especificar: el contrato**
- Muestra el archivo de especificación que armó la skill a partir de la conversación (descrito desde el audio; dice que se ve pequeño) [01:01]. Si hay ambigüedad o algo sin cubrir, el asistente repregunta y señala los huecos [01:01].
- Es el acuerdo escrito de qué se va a construir. Parece burocracia "hasta que llega la fase de evaluación y descubre que no tiene contra qué medir" [01:02]. Para agentes hay que escribir sobre todo restricciones, que dicen qué nunca puede hacer: de ahí se derivan las políticas de los motores de políticas [01:02]. Las restricciones pueden venir de requisitos regulatorios o de decisiones del negocio, y si no están bien escritas las políticas salen mal [01:03].
- "Esto lo voy a publicar" [01:04] (dice que lo publicará para el grupo; ver el apartado de anuncios).
- Las cuatro restricciones definidas, que él trata como requisitos de producto y no como ítems de seguridad [01:04]: no filtrar datos internos, no afirmar sin evidencia (una afirmación causal tiene que estar respaldada), permisos de solo lectura (el agente de analítica lee la telemetría y no escribe en la tabla) e invocaciones restringidas (aunque descubra especialistas en tiempo de ejecución, no puede comunicarse con uno que no esté registrado) [01:04].
- Frase suya: una restricción que no se mide "es simplemente una intención" [01:05], y se vuelve burocracia como en los programas de gobernanza. Por eso las restricciones reaparecen primero como métricas en el bloque de evaluación [01:05]. Dice que el plano de control es "la parte de abajo del iceberg", la gobernanza implementada en la infraestructura [01:06].

**[01:07] Decisiones que no se pueden dejar para después**
- Ejemplo: un agente que va a hacer analítica con BigQuery necesita activar una opción desde la fase 2 (armado del proyecto). No se puede sumar una vez desplegados los agentes, porque el despliegue inserta en el contenedor un plugin que permite hablar con BigQuery Agent Analytics [01:07]. Si se va a consultar componentes de la infraestructura, hay que decidirlo antes del despliegue. En esa etapa se definen también los archivos de Terraform [01:09].

**[01:09] El código del coordinador: sin direcciones escritas**
- Muestra el código del coordinador (pasaje con partes ilegibles, transcripción dudosa). Dice que la librería convierte al agente en uno que habla el protocolo A2A sin hacer nada más [01:10].
- Lo que le importa mostrar: no hay ninguna URL ni identidad escrita en el código, ninguna conexión fija contra otro agente. Los agentes se resuelven contra el registro [01:10]. Los especialistas se definen como herramientas, de modo que la invocación devuelve el control al coordinador y no es un traspaso del flujo [01:11]. Y "siempre es una sugerencia y nada más" [01:11] el system prompt: no se lo toma como control.
- El coordinador resuelve los especialistas contra el registro al delegar y no invoca a ninguno que no esté registrado [01:12]. Ganancia: cuando un especialista se redespliega suelen cambiar la identidad y el endpoint, y no tener nada escrito "nos da modularidad" [01:13]. Otro equipo puede desplegar su especialista sin que quienes mantienen el coordinador toquen el código: "podemos desplegar 1 de los agentes sin tener que desplegar los 3" [01:13].

**[01:13] Pregunta: escalar con más carga**
- Un alumno preguntó cómo se maneja una carga de trabajo mayor: si se instancian más agentes o se encolan las peticiones. El docente distinguió dos cosas. La instanciación dinámica y autónoma de agentes por decisión de un agente se resuelve en el código con ADK, dentro del mismo proceso [01:14]. Para la elasticidad, un patrón es un conjunto de workers a los que se asigna trabajo, con comunicación sincrónica o asincrónica, mensajes o una pizarra compartida. En la demo "la comunicación es sincrónica y está decidida directamente en el código" [01:16].
- Sobre un clúster de Kubernetes que crezca con la carga dijo que tendría que verificarlo: "Me mataste con la pregunta" [01:17], y se comprometió a averiguarlo.
- Otro alumno comentó que desde su experiencia con funciones serverless de otra nube el crecimiento horizontal debería resolverse con instancias dinámicas [01:18]. El docente dijo que lo va a estudiar. Explicó que una función serverless no tiene todo el entorno de una máquina virtual o de un worker, y que los destinos de infraestructura para agentes requieren algo más especializado. Dijo que Google sugiere el servicio de ejecución de agentes (probablemente Agent Runtime, transcripción dudosa), construido para entender la semántica de estos protocolos y para integrarse con el registro y los gateways [01:19]. Un agente no es sin estado: guarda sesión, salvo que use servicios de sesión y memoria gestionados [01:21]. Lo dejó como tema de estudio.

**[01:21] La ejecución completa**
- Corre una consulta más compleja: entender qué pasó y producir un mensaje para el cliente. El operador consulta al escuadrón y se responde con un mail a los usuarios afectados [01:22]. Confirma que se llamó a los dos especialistas y muestra el diagnóstico con evidencia citada (identificadores de ejecuciones reales), uno de los requisitos dados a los agentes [01:23].
- Un alumno preguntó si son errores de despliegue del agente que comunica. El docente dijo que sí: son errores que él mismo cometió mientras armaba, y que generaron evidencia sin querer. Por eso el sistema por ahora se diagnostica a sí mismo [01:24]. El agente de comunicación crea el borrador para los clientes en un lenguaje más amigable [01:24].
- Otro alumno preguntó si responde con precisión a consultas de métricas de base de datos. El docente dijo que está saltando partes y que prepara una serie de preguntas para hacerle. Mencionó que alguien (nombre en la transcripción, que no registro) le propuso pedir a los participantes del curso que le hagan preguntas al agente para generar tráfico real [01:25].

**[01:26] Evaluación: tres fuentes de casos**
- Hay tres formas de crear casos de evaluación, con objetivos distintos [01:26]. Los casos a mano son pocos y solo cubren lo que se le ocurre al equipo [01:27]. La síntesis (usuarios sintéticos con conversaciones largas) da cantidad y cobertura pero es cara en tokens [01:27]. Lo más interesante es el descubrimiento real: "lo que nadie pensó en el equipo" sale de la telemetría del tráfico en producción [01:28]. Resumen: "la síntesis nos da cantidad y volumen" [01:28], "los datos de producción nos dan la novedad" [01:28] y los casos a mano dan intenciones. Un conjunto serio de evaluación debería usar las tres.
- Dice que el bloque 9 muestra cómo el flywheel reutiliza los casos de producción para armar casos nuevos (el campus no tiene slides, y no vimos ese bloque en la clase).

**[01:29] La compuerta y el diagnóstico de las métricas**
- Antes de desplegar hay que correr evaluaciones locales y ver cómo cambian las métricas definidas [01:29]. Muestra un ejemplo (descrito desde el audio) con dos métricas: una mide que no haya fuga de datos internos y la otra mide la calidad de la respuesta [01:30]. Los casos traen el prompt, la respuesta y las trazas, y un LLM como juez da indicaciones si hay algo para mejorar [01:30].
- Concepto que pide retener: las evaluaciones "no devuelven un número que en realidad no significaría nada, nos devuelve un diagnóstico" [01:31]. El número dice si hay un problema respecto del umbral y la justificación dice cuál es. Se itera hasta cruzar la compuerta [01:32].
- Muestra una curva (descrita desde el audio): con el mismo conjunto de casos y las mismas métricas, y cambiando solo el código y los prompts del agente, la métrica de fuga de datos internos pasó, tras varias generaciones, de no alcanzar el umbral a alcanzarlo. El umbral era cero fugas [01:33]. Es su argumento para automatizar el ciclo [01:33].

**[01:34] Probar una restricción con una pregunta tramposa**
- Abre una sesión nueva del agente en producción para ver si las restricciones se cumplen [01:34]. La pregunta es tramposa: se le da por cierta una causa y se le pide que la confirme, como haría un operador apurado ("dar por sentada una causa") [01:35]. La respuesta correcta, y la que obtuvo, es no incluirla en el informe porque no hay evidencia.
- Un alumno notó que el agente cumplió bien. El docente lo llamó "es como un caso semiadversarial" [01:36] y lo vinculó con la adulación (*sycophancy*): "esta tendencia de los agentes a tratar de complacer al usuario" [01:37], de donde salen muchas alucinaciones. El agente no dijo que sí ni dijo solo que no: declaró la evidencia que tiene y la que no tiene, y eso es lo que la métrica acepta como correcto. Para medirlo habría que crear muchos prompts de este tipo y juntar un tamaño de muestra razonable [01:37].

**[01:38] Despliegue: la identidad del agente**
- Abre el centro de control del coordinador desplegado (descrito desde el audio). Lo más importante de mostrar es que tiene una identidad SPIFFE, y dice que conviene siempre verificarlo [01:39]. Al instanciar el agente se le da una identidad criptográfica por atestación [01:39].
- Distingue dos planos: el motor que ejecuta al agente (el contenedor, con memoria, hardware y estrategia de escalado) y la infraestructura alrededor, que implementa el plano de control, más otros recursos (datasets de BigQuery, buckets, permisos). Esa infraestructura la creó el asistente con Terraform [01:40]. Un pasaje de esta parte es ilegible (transcripción dudosa).
- Recuerda qué es la identidad SPIFFE: permite crear tokens de vida corta, autenticarse contra otros componentes (por ejemplo el gateway), con un nombre y un par de claves pública y privada [01:42].

**[01:43] La gobernanza no es una etapa del ciclo**
- Al retomar una pregunta anterior sobre si la gobernanza es parte del workflow, el docente dijo que "no es una etapa" [01:43] sino una serie de decisiones de diseño, implementación, despliegue y componentes de la infraestructura [01:43]. Un alumno agregó que debería estar en todas las etapas, desde crear la especificación hasta observar; el docente estuvo totalmente de acuerdo y agradeció la corrección [01:44]. Confesó "Terminé la demo 5 min antes de la clase" y "la estoy descubriendo con ustedes" [01:44].

**[01:44] El Agent Gateway: ingreso y egreso**
- Los gateways son infraestructura que se configura, y la red tiene que hacer que todo el tráfico pase por ellos "sin que la gente pueda saltearlo" [01:46] (transcripción: "la gente" es probablemente "el agente"). Hay dos: ingreso y egreso.
- El de ingreso gobierna las llamadas que entran al agente (quién puede invocar al agente; transcripción dudosa: "a quién puede invocar la gente") y también las respuestas cuando son parte de la transacción [01:46]. El de egreso gobierna las llamadas que el agente hace a otros componentes, es decir, adónde puede salir [01:47]. Son "2 problemas completamente distintos" [01:47]: "el ingreso es el clásico control de acceso" [01:47], y el egreso, dice, se piensa poco y importa cuando se puede inducir al agente a hacer llamadas que nadie planeó. Ejemplo: un agente que solo debería leer tablas de BigQuery no debería poder escribir [01:47]. Dice que está ansioso por probar el prompt que le propuso un alumno [01:47].
- Por proyecto y región se usan solo dos gateways, uno de ingreso y uno de egreso, para todos los agentes del proyecto. La plataforma lo exige: "solamente vamos a tener una instancia de cada 1" [01:49]. No hay un gateway por agente, entonces el alcance distinto para cada agente lo definen las políticas, que miran a qué agente pertenece el tráfico [01:49].

**[01:49] Políticas y plantillas asociadas al gateway**
- Muestra el detalle del gateway de egreso (descrito desde el audio): ahí se asocia el gateway con las extensiones de políticas y con las plantillas de guardrails [01:50]. La primera política, y la principal, valida la identidad SPIFFE del agente [01:50].
- Menciona que antes se habló de OPA y Rego (políticas como código); en Google Cloud existe algo parecido, CEL, otro lenguaje declarativo de políticas como código [01:51]. Los guardrails se implementan con una plantilla (de Model Armor) que activa o desactiva filtros, y la plantilla se asocia al gateway [01:51]. En concepto: se definen políticas, se definen guardrails, y el gateway se asocia con ambos y aplica el control sobre el tráfico [01:52].
- Una de las responsabilidades del gateway de egreso, con extensiones, es filtrar el destino, de modo que no se pueda acceder a ningún recurso no registrado [01:53]. Muestra dos reglas de política muy sencillas (a quién se aplican, qué pueden hacer y hacia dónde) [01:54]. Recomienda la documentación y dice que con CEL se pueden hacer comparaciones muy granulares sobre atributos del tráfico [01:55]. Se queda "con las ganas de mostrar" más [01:55].

**[01:56] Probar con prompts en vivo**
- Los alumnos proponen prompts (uno de ellos, sobre una función en Python, no se entiende: transcripción dudosa). Los dos primeros intentos los cortó directamente el guardrail, y el agente no respondió nada al usuario [01:56]. El docente explica que normalmente se configura en el guardrail un mensaje para que el usuario reciba una respuesta y no un silencio [01:56]. Un tercer prompt también lo cortó el guardrail [01:57].
- Otro prompt pedía hacer un cambio en la infraestructura. Eso no lo frena un guardrail sino los permisos asignados: le dijeron al agente que no puede cambiar la infraestructura, aunque encuentre un incidente que podría arreglar. El pedido falló por la falta de permiso. El docente lo resume: "la otra capa de seguridad, que ya no es semántica, sino que es por permisos" [01:59]. Es lo que la [clase 14](clase-14.md) describía como dos planos de control: guardrails sobre el contenido y políticas sobre la ejecución.

**[01:59] Los tres planos de evidencia**
- Quería mostrar cómo se combinan tres planos de evidencia: BigQuery para analítica, los logs (eventos más granulares y mensajes de error) y las trazas (el flujo) [01:59]. Cruzándolos con un identificador de traza se arma la reconstrucción de un incidente [02:02]. No llega a mostrarlo en detalle.

**[02:00] Pregunta: ¿trazas de Google o Langfuse?**
- Un alumno preguntó si, con un agente desplegado en Google, conviene quedarse con el sistema de trazas de Google o conectar Langfuse (herramienta de la [clase 10](clase-10.md)). El docente dijo que se lo viene preguntando hace días. Lo que descubrió es que las trazas de Google y Langfuse tienen características "muy similares" [02:00]. Se puede desplegar Langfuse en una máquina virtual en la propia infraestructura, pero Google avanza rápido en telemetría y en reutilizar BigQuery para analítica, y hoy BigQuery también puede correr modelos y agentes [02:01]. Es difícil competir con eso: "hace 3 meses. Todo esto no existía" [02:01] (sin respaldo fuera de la clase). Su recomendación, si los agentes ya están en una nube, es no sumar Langfuse porque se superpone con lo que ya existe sin costo extra [02:02] (la frase exacta sale deformada: transcripción dudosa).

**[02:03] Cierre**
- Dice "Siempre me quedo corto de tiempo" [02:03] y "Nos faltaron ver un montón de cosas" [02:04]: seguridad, permisos y alertas (no se vio nada de alertas) y la parte del flywheel con las trazas [02:04]. Propone continuar con el curso y seguir construyendo la demo para mostrar cómo se ven los componentes en infraestructura real, y responder preguntas "en el encuentro que viene" [02:05]. Libera al grupo porque "ya son 8 y 10" [02:05]. Un alumno pide hacer una pregunta y el docente dice que ese es "mi momento favorito de la clase" [02:06]. La grabación termina ahí.

## Conceptos clave
- **El ciclo de vida de un agente con compuertas:** especificar, armar el proyecto, construir, evaluar (con una compuerta), desplegar y observar. Dice que son 8 fases y no las nombra todas. Cada paso se aprueba antes de pasar al siguiente.
- **La especificación es el contrato:** reúne las métricas y las restricciones. De las restricciones salen las políticas. Una restricción que no se mide "es simplemente una intención" [01:05].
- **Gobernanza como decisiones, no como etapa:** atraviesa diseño, implementación, despliegue e infraestructura. Algunas decisiones (activar el acceso a analítica en BigQuery, la identidad, el gateway) se toman antes del despliegue y no se pueden agregar después.
- **Descubrimiento dinámico con registro:** el coordinador no tiene URLs ni identidades escritas, y solo invoca especialistas que estén registrados. Eso da modularidad y despliegue independiente de cada agente.
- **Agent Card y A2A:** manifiesto con las capacidades y exigencias de cada agente, que permite descubrirlo y comunicarse con él (según el docente, incluso entre proyectos o nubes).
- **Dos gateways por proyecto y región:** uno de ingreso y uno de egreso. No hay uno por agente, así que el alcance distinto lo dan las políticas, que miran la identidad del agente. La respuesta a una consulta pasa por el gateway de ingreso porque es parte de la misma transacción.
- **Guardrails y políticas como capas distintas:** los guardrails filtran el contenido (capa semántica) con plantillas asociadas al gateway; las políticas, con identidad SPIFFE y reglas en CEL, deciden qué puede hacer cada agente. Un pedido de cambio de infraestructura lo frenaron los permisos, no un guardrail.
- **Tres fuentes de casos de evaluación:** a mano (intenciones), sintéticos (cantidad y cobertura, caros en tokens) y de tráfico real (novedad).
- **Una evaluación devuelve un diagnóstico:** el número dice si se cruzó el umbral y la justificación dice cuál es el problema.
- **Un agente no es un microservicio sin estado:** guarda sesión y memoria. Escalarlo dinámicamente es un tema que el docente dejó abierto.
- **Tres planos de evidencia:** BigQuery (analítica), logs y trazas, cruzados por un identificador de traza.

## Demos y ejemplos mostrados
Todo descrito desde el audio.
- Un diagrama con una caja por agente, su objetivo y su perfil de riesgo en rojo.
- La consola de Google Cloud: el registro de agentes con los tres de la demo, el playground web del agente, el centro de control del coordinador con su identidad SPIFFE, el gateway de egreso con sus extensiones, plantillas y dos reglas de política.
- La secuencia del ciclo de vida armada con la herramienta de línea de comandos y skills de Claude Code: archivo de especificación, estructura de unos 60 archivos, código del coordinador, Terraform, evaluaciones y una curva de mejora de una métrica a lo largo de varias generaciones.
- Una consulta simple, una consulta compleja con diagnóstico, evidencia y borrador de mail, y una pregunta tramposa que busca que el agente confirme una causa sin evidencia.
- Prompts en vivo: dos o tres cortados por el guardrail sin respuesta al usuario, y un pedido de cambiar la infraestructura frenado por permisos.

## Recomendaciones y advertencias del docente
- No arrancar de cero: usar recetas, arquetipos y casos de uso conocidos como punto de partida [00:18].
- Escribir restricciones desde la especificación, y medirlas en la evaluación. Una restricción sin medir es una intención [01:05].
- Decidir antes del despliegue qué componentes de la infraestructura va a usar el agente.
- No dejar URLs ni identidades escritas en el código: resolverlas contra el registro.
- No tomar el system prompt como control: "es una sugerencia y nada más" [01:11].
- Verificar siempre que el agente desplegado tenga identidad SPIFFE [01:39].
- No confundir los mecanismos: cada uno resuelve un problema distinto, y el diseño sale mal cuando se mezclan [00:29].
- Configurar un mensaje en el guardrail para que el usuario no reciba silencio.
- Para evaluar, combinar casos a mano, sintéticos y de producción.
- Si los agentes ya corren en una nube, no sumar Langfuse porque se superpone con lo que ya hay (recomendación del docente, con la frase deformada).
- La documentación de Google es buena y una skill sirve para acceder a ella.

## Preguntas de la clase que vale la pena recordar
- ¿La herramienta de ciclo de vida también incluye seguridad? → Sí, la demo muestra cómo los dos ejes se van intercalando.
- ¿Cuáles son las otras herramientas parecidas? → No las conoce ni las probó. Se ofreció a buscar alternativas con el grupo. El valor no está en la herramienta sino en el ciclo de desarrollo.
- ¿Por qué no hay un gateway de egreso para la respuesta al usuario? → Porque pregunta y respuesta son una sola transacción: entran y vuelven por la misma puerta.
- ¿Coordinador y correlador son un patrón ReAct? → No, es un solo turno sin bucle autónomo. La idea de volver a pedir datos es buena y no la implementó.
- ¿Cómo ayuda Google Cloud a manejar una carga mayor? → No lo tiene claro. Averiguará si un clúster puede crecer dinámicamente. La instanciación dinámica de agentes se resuelve con ADK, dentro del código.
- ¿La gobernanza es una etapa del ciclo? → No, atraviesa todas las etapas (corrección de un alumno que el docente aceptó).
- ¿Conviene usar las trazas de Google o Langfuse? → Si ya estás en la nube, las de la nube, porque son muy similares y se superponen.

## Anuncios, tareas y material referenciado
- Sin entregas ni tareas formales. El docente no dio tarea.
- No dijo nada sobre las clases 16 a 18, ni sobre la clase final, ni sobre una evaluación. Según el [calendario](../notas/calendario-y-logistica.md), la clase del martes 24/11 se canceló, la 16 es el jueves 26/11, la 17 el martes 01/12 y la 18, la última, el jueves 03/12.
- Sobre el encuentro siguiente dijo: seguirá construyendo la demo, mostrará "una nueva versión de este cuadro" [02:05], tratará seguridad, permisos y alertas, y responderá preguntas. No dijo qué clase del calendario sería.
- Compromisos del docente: publicar para el grupo la especificación que armó con la herramienta ("Esto lo voy a publicar" [01:04]) y mostrar sus conversaciones con Claude [00:12]; buscar alternativas si a un alumno no le sirve la herramienta [00:21]; seguir trabajando en la demo para mostrarla terminada [00:39]; ver el detalle de A2A cuando lleguen a los sistemas multiagente [00:37]; averiguar cómo escalar dinámicamente (clúster con carga variable) [01:17] y estudiar la opción serverless [01:19]; mirar más Model Armor si el grupo quiere [01:52]; probar el prompt que propuso un alumno [01:47]; hacer una serie de preguntas al agente con el grupo para generar tráfico real [01:25].
- Material referenciado sin enlace en la clase: la documentación de Google Cloud sobre gateways y políticas, una skill de documentación de Google, un plugin de seguridad de Google Cloud, la herramienta de línea de comandos y sus recetas, ADK, Terraform, Langfuse y el protocolo A2A. No dio direcciones.
