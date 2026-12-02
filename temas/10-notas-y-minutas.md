# Tema 10. Notas, minutas y registros de reuniones

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

## Qué es y para qué te sirve

Cada conversación con Claude empieza casi en blanco. Lo que sí carga siempre es tu `CLAUDE.md` (tema 2) y su memoria automática (tema 5); todo lo demás que pasó en conversaciones anteriores, lo que hablaste en una reunión, lo que decidiste el martes, se pierde si no quedó escrito en algún archivo.

La solución es vieja y sencilla: **una carpeta donde queda por escrito lo que pasó y lo que se decidió**. La diferencia es que ahora no tienes que redactarlo tú. Le pasas a Claude tus apuntes desordenados, la transcripción de una grabación o un correo largo, y él lo convierte en una minuta ordenada y la guarda. La próxima vez que trabajes en ese asunto, Claude puede leer esas minutas y saber dónde se quedaron las cosas.

Así tu trabajo gana memoria entre conversaciones, y esa memoria es tuya: archivos de texto que puedes abrir, leer y corregir en el panel de archivos.

## Cómo se ve en la app

Nada especial: son carpetas y archivos dentro de tu carpeta de trabajo, visibles en el panel de archivos y editables a mano (están fuera de `.claude`). Una forma sencilla, que puedes cambiar a tu gusto:

- `notas/`: lo que llega crudo. Apuntes sueltos, ideas, correos que pegas, transcripciones.
- `reuniones/`: una minuta por reunión, con la fecha al principio del nombre para que se ordenen solas, por ejemplo `2026-12-02-reunion-con-el-equipo.md`.

Una buena minuta tiene pocas partes: quiénes estuvieron, de qué se habló (breve), **qué se decidió**, **qué queda pendiente y a cargo de quién**, y de dónde salió (el archivo de notas o la grabación). Lo que más vale a futuro son las decisiones y los pendientes; el resumen de la plática se puede recortar.

Cuando tengas la transcripción de una grabación, pídele a Claude que la guarde en `notas/` tal cual llegó, sin corregirla, y que escriba la minuta aparte. Si después dudas de algo que dice la minuta, puedes volver al texto original.

## Pruébalo ahora

Pega en el mensaje unos apuntes reales de tu última reunión, aunque estén desordenados, y escribe:

> Con estos apuntes haz una minuta y guárdala en la carpeta `reuniones/` con la fecha de hoy al principio del nombre. Separa lo que se decidió de lo que quedó pendiente, y para cada pendiente pon quién lo tiene. Si algo no queda claro en mis notas, pregúntame antes de inventarlo.

Luego, para que Claude lo haga siempre igual sin que tengas que repetirlo:

> Agrega a mis instrucciones que mis minutas van en `reuniones/` con ese formato, y que al empezar a trabajar en un asunto revises si hay minutas recientes sobre él.

Y en una conversación de otro día, prueba la memoria:

> Lee las minutas del último mes y dime qué pendientes siguen abiertos.

## Ideas para después

- **Una bandeja de entrada.** Lo que te llega sin orden (un audio transcrito, un correo, una lista de ideas) va primero a `notas/`. De vez en cuando le pides a Claude: «Revisa lo nuevo de `notas/` y dime qué es decisión, qué es pendiente y qué es solo contexto». Con eso se arma la minuta, se actualiza un documento o se descarta.
- **Que los pendientes vivan en un solo lugar.** Si las minutas se acumulan, pídele a Claude que mantenga un archivo `pendientes.md` que se actualice con cada minuta nueva.
- **Convertirlo en skill.** Cuando el formato de minuta ya te guste, puedes convertirlo en un skill (tema 6), por ejemplo `/minuta`, para lanzarlo con una palabra.
- **Con conectores** (tema 9), Claude puede leer el correo donde llegaron los acuerdos o revisar en tu calendario quién estuvo en la reunión.

## Límites y tropiezos

- **Claude puede equivocarse al resumir.** Puede atribuir una frase a quien no la dijo o convertir una idea en decisión. Lee cada minuta antes de darla por buena, sobre todo la parte de decisiones; pedirle que te pregunte lo dudoso ayuda mucho.
- **Las transcripciones automáticas traen errores**, sobre todo en nombres propios y siglas. Si se lo dices a Claude («la transcripción es automática; los nombres pueden venir mal»), será más cuidadoso.
- **No todo cabe.** Si las minutas crecen mucho, pídele a Claude que lea solo las recientes o las de un tema, no todas.
- **Datos de otras personas.** Una minuta guarda lo que otras personas dijeron. Piensa en quién más tiene acceso a tu carpeta, sobre todo si la subes a GitHub (tema 4): un repositorio público lo puede leer cualquiera.
- **Transcribir audio no es parte de este tema.** Claude Code trabaja con el texto; la transcripción de la grabación la sacas con otra herramienta.

## Para saber más

- Cómo recuerda Claude entre sesiones (`CLAUDE.md` y memoria automática): https://code.claude.com/docs/en/memory.md
- Skills, para convertir tu formato de minuta en un comando: https://code.claude.com/docs/en/skills.md
- Panel de archivos de la pestaña Code: https://code.claude.com/docs/en/desktop.md#open-and-edit-files
