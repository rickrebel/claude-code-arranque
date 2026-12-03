# Tema 14. El cierre de sesión y sus agentes

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

Este es un tema avanzado. Supone que ya viste el tema 8 (subagentes) y, de preferencia, el tema 4 (git) y el tema 13 (documentación). Vale la pena cuando tus sesiones de trabajo ya son largas, tocan varios archivos y te ha pasado que al día siguiente no recuerdas qué se decidió o descubres algo que se quedó a medias.

## Qué es y para qué te sirve

Ricardo, quien preparó este paquete, piensa cada sesión de trabajo en cuatro momentos:

1. **Apertura.** Antes de ponerse a trabajar, Claude reúne el contexto: qué quedó pendiente, qué se decidió antes. Luego se acuerda contigo qué se va a hacer.
2. **Ejecución.** Se hace el trabajo.
3. **Presentación.** Claude te entrega en un solo mensaje lo hecho, lo que necesita tu decisión y lo que quedó abierto.
4. **Cierre.** Se revisa lo hecho, se deja por escrito y se guarda la versión.

El cierre es lo que más se suele saltar, y es lo que hace que la siguiente sesión arranque bien. La secuencia de Ricardo tiene cinco pasos, en este orden:

1. **Un auditor** revisa los archivos que se editaron y busca contradicciones: una regla que dice una cosa en un archivo y otra en otro, algo repetido en dos lugares, algo que quedó en el archivo equivocado.
2. **El cierre documental**: un agente nuevo lee lo que pasó en la sesión y escribe el registro (qué se hizo), las decisiones tomadas y las tareas que se abrieron o se cerraron (el formato de esos documentos es el tema 13). Tú revisas lo que escribe.
3. **Un crítico** busca lo que la sesión pasó por alto, lo que hizo mal y, sobre todo, lo que Claude decidió en tu lugar cuando te tocaba decidir a ti (el tema 3 explica qué es tuyo).
4. **Los ajustes**: lo que encontraron el auditor y el crítico se corrige. Lo que necesita tu decisión se te pregunta; no se aplica solo.
5. **Guardar la versión con git** (tema 4): un commit que deja todo lo de la sesión en el historial.

## Por qué cada paso lo hace un agente nuevo

El Claude que trabajó contigo toda la sesión es el peor revisor de esa sesión. Ya dio por buenas sus propias decisiones, su conversación está llena y empieza a perder detalle de lo que se dijo al principio, y tiende a contar la sesión como él la recuerda, no como pasó. Un agente nuevo llega sin esas suposiciones: solo sabe lo que le das, y revisa contra eso. Es la misma idea del crítico del tema 8, aplicada a toda la sesión.

Por eso al auditor y al crítico se les da lo que pediste y los archivos tal como quedaron, no las conclusiones de Claude. Si les pasa sus conclusiones, tienden a confirmarlas.

## El cierre arranca cuando tú lo pides

Ni la sesión ni Claude deciden cuándo se termina: el cierre empieza solo cuando tú lo pides. Puede que a media sesión todavía quieras cambiar algo, y un cierre adelantado deja por escrito una versión que ya no vale.

## Pruébalo ahora: un cierre a mano

No necesitas configurar nada. Al terminar una sesión en la que se editaron varios archivos, dile a Claude:

> Vamos a cerrar la sesión. Uno por uno y esperándome entre cada paso: 1) lanza un subagente nuevo que revise los archivos que editamos hoy y me diga si se contradicen entre sí o repiten algo; 2) escribe un registro breve (en `documentacion/registros/` si ya monté el sistema del tema 13; si no, en `notas/`) con lo que hicimos, lo que decidí yo y lo que quedó pendiente; 3) lanza otro subagente nuevo, que no conozca nuestra conversación, con mi encargo original y los archivos como quedaron, para que diga qué se pasó por alto y qué decidiste tú que me tocaba decidir a mí. No apliques nada de lo que encuentren hasta que lo veamos juntos. Al final, si la carpeta tiene git, haz un commit.

Esta versión simplificada deja el registro al mismo Claude de la sesión, no a un agente nuevo; para empezar está bien. El tema 13 te dice dónde y cómo guardar esos registros si ya armaste tu sistema de documentación.

## Cuando ya lo haces seguido: guardar cada agente

Si te descubres pidiendo el mismo cierre una y otra vez, guarda cada agente en `.claude/agents/` de tu carpeta, como en el tema 8. Pídeselo a Claude uno por uno; estas son descripciones de encargo listas para adaptar:

> Crea un subagente de esta carpeta llamado `auditor`. Su trabajo: revisar los archivos que se le indiquen y señalar contradicciones entre ellos, cosas repetidas y contenido que está en el archivo equivocado, citando la parte exacta de cada archivo. No edita nada; devuelve una lista. Muéstrame el archivo antes de guardarlo.

> Crea un subagente de esta carpeta llamado `cierre`. Su trabajo: a partir de lo que pedí en la sesión y de los archivos que cambiaron, escribir un registro (en `documentacion/registros/` si existe esa carpeta; si no, en `notas/`) con lo que se hizo, las decisiones que tomé yo (con mis palabras cuando las haya) y las tareas abiertas o cerradas. Lo que no pueda confirmar lo marca como duda. Muéstrame el archivo antes de guardarlo.

> Crea un subagente de esta carpeta llamado `critico-de-cierre`. Que solo pueda leer, no editar. Su trabajo: comparar lo que pedí con lo que quedó en los archivos y decir qué se pasó por alto, qué está mal y qué decidió Claude que me tocaba decidir a mí, citando dónde. Muéstrame el archivo antes de guardarlo.

Después basta con decir: «Vamos a cerrar: usa `auditor`, luego `cierre`, luego `critico-de-cierre`, y espérame entre cada uno».

Ricardo hace que su agente de cierre lea el archivo donde Claude Code guarda la conversación completa, para no depender del resumen de nadie. En la app de escritorio no comprobamos que un subagente pueda leer ese archivo; si quieres intentarlo, pídele a Claude que lo busque y te diga si lo encuentra.

## Límites y tropiezos

- **Cuesta.** Tres agentes nuevos gastan de tu plan cada vez. Para una sesión corta de un solo archivo, basta con el cierre a mano o con nada.
- **Los agentes también se equivocan**, con la misma seguridad con que aciertan. Lo que traen es material para que tú decidas, no verdad.
- **Sin git no hay paso cinco.** Sigue sirviendo todo lo demás; el tema 4 explica cómo empezar con git.
- **El orden importa.** El crítico va después del registro porque también revisa el registro: si lo que dice el registro no pasó, eso es un hallazgo.

## Para saber más

- Subagentes: cómo crear los tuyos — https://code.claude.com/docs/en/sub-agents
- Qué recibe un subagente al empezar — https://code.claude.com/docs/en/sub-agents#what-loads-at-startup
- La app de escritorio — https://code.claude.com/docs/en/desktop
