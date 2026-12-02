# Tema 8. Subagentes: una segunda mirada

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

## Qué es y para qué te sirve

Un **subagente** es otro Claude al que Claude le encarga un trabajo concreto. Trabaja aparte, en su propia conversación, y al terminar le entrega a Claude solo el resultado: un resumen, una lista de hallazgos, una respuesta.

Piénsalo como pedirle a un asistente que lea cuarenta informes y te traiga una página con lo importante: no necesitas los cuarenta informes sobre tu escritorio, necesitas la página. Esto importa por dos razones.

**La conversación tiene un espacio limitado.** Todo lo que Claude lee en una sesión ocupa lugar en su «memoria de trabajo» (en inglés, *context window*). Si la llena con documentos largos, empieza a perder detalles de lo que hablaron al principio. Un subagente lee aparte y solo devuelve lo esencial.

**Un subagente nuevo llega sin tus suposiciones.** No ve tu conversación: solo sabe lo que Claude le encarga. Eso lo vuelve útil como revisor: no da por bueno lo que ustedes dos ya dieron por bueno.

## Dos usos para empezar

**Un explorador que lee mucho y te trae lo importante.** Úsalo cuando haya que revisar muchos archivos, un documento largo o una carpeta entera para responder una pregunta:

> Usa un subagente para leer todos los documentos de la carpeta `informes/` y tráeme, en una página, lo que dicen sobre el presupuesto de 2026. Para cada dato, di de qué archivo sale.

Pedir de qué archivo sale cada dato no es un detalle: te deja comprobar lo que te trae.

**Un crítico que revisa antes de dar algo por terminado.** Úsalo cuando tengas un documento, un análisis o un texto que está por salir:

> Antes de dar esto por terminado, lanza un subagente nuevo, que no conozca nuestra conversación, para que revise el documento contra lo que te pedí al principio y me diga qué falta, qué está mal o qué no se sostiene. Dale mi encargo original, no tus conclusiones. No apliques nada hasta que lo veamos juntos.

Las dos últimas frases son las importantes: si Claude le pasa sus propias conclusiones, el crítico tiende a confirmarlas; y lo que encuentre lo decides tú, no Claude.

## Cómo pedirlos sin configurar nada

No necesitas instalar ni configurar nada: basta pedirlo con palabras, como en los ejemplos. Claude Code ya trae subagentes de fábrica (uno de ellos, llamado *Explore*, solo lee y no puede modificar archivos), y Claude decide cuál usar.

Según la documentación, en la app de escritorio los subagentes trabajan en segundo plano: puedes seguir escribiendo, y su resultado llega después como un mensaje en tu conversación. Si preguntas antes, Claude te dirá que siguen trabajando. La app tiene un panel de tareas en segundo plano donde aparecen los subagentes en curso y lo que hacen; en nuestra prueba no lo revisamos.

La documentación describe también una variante llamada *fork* («bifurcación»): un subagente que sí hereda toda la conversación, y que Claude puede usar por su cuenta. Para el crítico no conviene, porque pierde la mirada fresca; por eso el ejemplo pide uno «que no conozca nuestra conversación».

## Cómo se guarda uno propio

Si te descubres pidiendo el mismo tipo de subagente una y otra vez (por ejemplo, el crítico con tus mismos criterios), puedes guardarlo:

> Crea un subagente de esta carpeta llamado `critico`. Que solo pueda leer, no editar. Su trabajo: revisar un documento contra el encargo original y decir qué falta, qué está mal y qué no se sostiene, citando la parte exacta. Muéstrame el archivo antes de guardarlo.

Claude lo guarda en `.claude/agents/` de tu carpeta de trabajo. Desde entonces lo llamas por su nombre («Usa el subagente `critico` para revisar el informe») o, según la documentación, escribiendo `@` en la caja de mensaje y eligiéndolo de la lista. Si Claude no lo encuentra, abre una sesión nueva; la documentación indica reiniciar en ese caso.

Igual que los skills, el panel muestra ese archivo pero no deja editarlo a mano. Para corregirlo, pídeselo a Claude o usa las salidas del tema 7.

## Pruébalo ahora

Elige un documento tuyo que ya consideres terminado y dile a Claude:

> Lanza un subagente nuevo, que no conozca nuestra conversación, para que lea `[nombre del documento]` como lo leería alguien que no sabe nada del tema, y me diga qué no se entiende. No cambies nada.

## Límites y tropiezos

- **Cada subagente gasta de tu plan.** Según la documentación, sus consultas cuentan para los mismos límites de uso que tu conversación. Varios a la vez gastan más.
- **Un subagente también se equivoca**, y lo reporta con la misma seguridad con que acierta. Por eso conviene pedirle que diga de dónde saca cada cosa.
- **Solo sabe lo que se le dice.** Si algo importa para su trabajo, que vaya en el encargo. Sí lee tu `CLAUDE.md` (salvo el explorador de fábrica), pero no la memoria automática de la conversación principal.
- **Para un cambio rápido o un ida y vuelta contigo, no hace falta.** Rinden en trabajos aparte que terminan en un resumen.

## Para saber más

- Subagentes: qué son, los de fábrica y cómo crear los tuyos — https://code.claude.com/docs/en/sub-agents
- Qué recibe un subagente al empezar — https://code.claude.com/docs/en/sub-agents#what-loads-at-startup
- La variante *fork* — https://code.claude.com/docs/en/sub-agents#fork-the-current-conversation
- Ver las tareas en segundo plano en la app — https://code.claude.com/docs/en/desktop#watch-background-tasks
