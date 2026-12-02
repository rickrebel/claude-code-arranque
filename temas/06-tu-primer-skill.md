# Tema 6. Tu primer skill

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

## Qué es y para qué te sirve

Un **skill** (en inglés, «habilidad») es una instrucción guardada para una tarea que repites. En lugar de explicarle a Claude cada vez los mismos pasos («toma mis notas de la reunión, sepáralas en acuerdos y pendientes, pon responsable y fecha a cada pendiente…»), los escribes una vez en un skill y después lo llamas por su nombre.

Ejemplos: convertir notas sueltas de una reunión en una minuta con tu formato; revisar un texto con tus criterios de estilo; preparar el informe mensual con las secciones de siempre; limpiar una tabla de datos con los mismos pasos.

¿En qué se distingue de tu `CLAUDE.md`? El `CLAUDE.md` se lee al empezar cada sesión: ahí van las reglas que Claude debe tener siempre presentes. Un skill solo se carga cuando se usa: ahí van los procedimientos de una tarea concreta. Por eso puede ser largo y detallado sin estorbar el resto del tiempo.

## Cuándo vale la pena

La señal es la repetición. La documentación oficial recomienda crear un skill cuando te descubres pegando una y otra vez las mismas instrucciones o el mismo procedimiento de varios pasos. Si ya hiciste una tarea dos o tres veces y en cada una explicaste lo mismo, es momento. Para algo de una sola vez no vale la pena: por eso la entrevista con la que empezaste es un documento normal y no un skill.

## Cómo pedirle a Claude que lo cree

El mejor momento es justo después de hacer bien la tarea en una conversación, porque Claude ya tiene a la vista cómo la hicieron juntos. Por ejemplo:

> Lo que acabamos de hacer con las notas de la reunión quiero repetirlo cada semana. Conviértelo en un skill de esta carpeta llamado `minuta`. Antes de guardarlo, muéstrame qué pasos va a seguir.

Claude crea una carpeta y, dentro, un archivo llamado `SKILL.md` con dos partes: un encabezado con una descripción breve de cuándo usarlo, y las instrucciones paso a paso. Revisa sobre todo la descripción: Claude la usa para decidir cuándo aplicar el skill por su cuenta.

## Dónde queda

Un skill de tu carpeta de trabajo queda en `.claude/skills/<nombre>/SKILL.md`. Para el ejemplo anterior: `.claude/skills/minuta/SKILL.md`. El nombre de esa carpeta es el nombre con el que lo llamas.

Un skill guardado ahí solo existe en esta carpeta de trabajo. Si algún día quieres un skill disponible en todas tus carpetas, va en la carpeta `.claude` de tu usuario; eso se ve en el tema 12.

## Cómo se invoca

Escribe `/` en la caja de mensaje: aparece la lista de skills y comandos disponibles (esto lo comprobamos en una laptop con Windows). Según la documentación, también puedes llegar a la lista con el botón **+** y la opción de comandos. Eliges tu skill, queda resaltado en la caja, y después de él escribes lo que necesitas, por ejemplo: `/minuta` seguido de las notas de hoy.

Claude también puede usar el skill solo, sin que lo llames, cuando lo que le pides coincide con la descripción. Si prefieres que solo se use cuando tú lo llames, pídeselo: «Configura el skill `minuta` para que solo se use cuando yo lo invoque».

## Cómo se corrige

Aquí hay un tropiezo comprobado: el panel de archivos **muestra** la carpeta `.claude`, pero **no deja editar a mano** nada dentro de ella; al intentarlo aparece «Este archivo no se puede editar aquí». Así que la forma normal de corregir un skill es pedírselo a Claude:

> En el skill `minuta`, agrega que los acuerdos vayan en una tabla con responsable y fecha.

El mejor momento para corregirlo es justo después de que algo salga mal al usarlo: «Esto que acaba de salir mal, corrígelo en el skill para que no vuelva a pasar». Es la misma idea del tema 5: cada corrección se guarda donde evita que el error se repita.

Según la documentación, los cambios a un skill se toman en la misma sesión. Si un skill nuevo no aparece en la lista de `/`, escribe `/reload-skills` o abre una sesión nueva. Si quieres editarlo tú mismo, el tema 7 explica cómo.

## Pruébalo ahora

Piensa en una tarea que repitas cada semana o cada mes, y dile a Claude:

> Quiero crear mi primer skill. Hazme preguntas, una a la vez, sobre una tarea que repito, y luego proponme el skill completo antes de guardarlo.

Cuando esté guardado, escribe `/` en la caja de mensaje y búscalo en la lista.

## Límites y tropiezos

- **Usa nombres cortos, en minúsculas, con guiones y sin acentos ni espacios** (`minuta`, `informe-mensual`). Es la costumbre más segura; un nombre con caracteres raros puede no cargarse.
- **Un skill es una instrucción, no una garantía.** Claude puede saltarse un paso; si pasa, corrige el skill.
- **Pocos y claros.** Dos skills que hacen casi lo mismo confunden a Claude sobre cuál usar.

## Para saber más

- Skills: qué son, cómo se crean, dónde se guardan — https://code.claude.com/docs/en/skills
- Quién puede invocar un skill (tú, Claude o ambos) — https://code.claude.com/docs/en/skills#control-who-invokes-a-skill
- Usar skills en la app de escritorio — https://code.claude.com/docs/en/desktop#use-skills
