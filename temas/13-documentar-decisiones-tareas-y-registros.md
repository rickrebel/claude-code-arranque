# Tema 13. Documentar decisiones, tareas y registros

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

Este es un **tema avanzado**. No hace falta para empezar: vale la pena cuando llevas varias semanas trabajando con Claude en un mismo asunto, se te acumulan minutas y archivos, y empiezas a preguntarte «¿esto ya lo habíamos decidido?» o «¿qué quedó pendiente?».

## Qué es y para qué te sirve

El tema 10 resuelve la primera mitad del problema: que lo que pasa en una reunión quede escrito. Con el tiempo aparece la segunda mitad. Las decisiones quedan regadas en muchas minutas, los pendientes también, y un documento viejo dice una cosa mientras otro más nuevo dice otra, sin que nada avise cuál vale.

Ricardo, quien preparó este paquete, usa un sistema de documentación con dos propósitos: **que lo decidido y lo pendiente no se pierdan entre conversaciones**, y **que un documento viejo no contradiga en silencio al vivo**. La idea de fondo es que cada documento tiene un dueño de su cierre: si nadie lo va a cerrar ni a mantener, no se escribe.

Todo son carpetas y archivos `.md` (texto con formato sencillo) dentro de tu carpeta de trabajo. Claude los escribe y los mantiene siguiendo unas pocas convenciones; tú los lees y los corriges en el panel de archivos.

## Los cinco tipos de documento

- **Tareas.** Trabajo que alguien debe. Cada tarea dice qué hay que hacer, a cargo de quién (tú o Claude) y, sobre todo, **cuándo se da por terminada**: una lista de casillas que hay que marcar. Está abierta, cerrada o abandonada (abandonar es una salida honesta, no un fracaso). Se escribe cuando aparece algo que no cabe en la conversación de hoy, o cuando Claude necesita una respuesta tuya.
- **Decisiones.** Lo que se eligió entre caminos razonables, y por qué. Una decisión **no se reescribe**: si después cambias de opinión, se escribe una decisión nueva que dice a cuál reemplaza, y la vieja queda marcada como reemplazada. Así nunca conviven dos decisiones contradictorias sin aviso. Se escribe cuando revertir lo elegido sería caro; no por cada detalle. Si el porqué no se dijo, Claude lo anota como «no registrado» en vez de inventarlo.
- **Referencias.** Cómo son las cosas hoy: cómo funciona un proceso, quién es quién, qué contiene un archivo. Se corrigen en el lugar cada vez que algo cambia, para que siempre digan la verdad actual. Si lo que describían deja de existir, se marcan como obsoletas.
- **Registros.** Fotografías de un momento: minutas, transcripciones, informes. No se actualizan, porque cuentan lo que pasó ese día. **Las minutas del tema 10 son registros.** De una reunión suelen salir dos cosas: el registro con lo que se dijo, y una o varias decisiones con lo que se acordó.
- **Notas.** Lo que escribes tú, como lo escribes: apuntes, ideas, la bandeja de entrada del tema 10. Claude las lee, pero no las reescribe.

Para dudar menos entre tipos, dos preguntas: si mañana las cosas cambian, ¿este documento quedaría mintiendo? Entonces es referencia; si no, es registro. ¿Alguien le debe trabajo a esto? Entonces es tarea.

## Cómo se enlazan

Cada tarea y cada decisión lleva un número que nunca cambia (`tarea-7`, `decision-3`); registros y notas llevan la fecha al principio del nombre. Un documento cita a otro escribiendo su identificador entre dobles corchetes, por ejemplo `[[decision-3]]`, y no la ruta del archivo: así el enlace no se rompe si el archivo cambia de nombre. Una tarea grande puede tener tareas hijas que dicen quién es su tarea madre, y una decisión dice de qué registro salió.

Al principio de cada archivo va un encabezado corto con el tipo, el número, la fecha y el estado (abierta, cerrada, reemplazada). Ese encabezado es lo que permite a Claude responder rápido qué sigue abierto sin leer todo. **Los archivos no se mudan de carpeta** cuando cambian de estado: cambia el encabezado.

## Cómo se abre y se cierra una tarea

Se abre con su lista de casillas: «Listo cuando: se envió el informe; se archivó la respuesta». Mientras se trabaja, las casillas se van marcando. Para cerrarla, cada casilla queda marcada, tachada con la razón de por qué ya no aplica, o pasada a otra tarea que la hereda. Una tarea a tu cargo nunca la cierra Claude solo: te pregunta.

## Cómo se ve en la app

Una carpeta `documentacion/` en tu panel de archivos, con una subcarpeta por tipo: `tareas/`, `decisiones/`, `referencias/`, `registros/` y `notas/`. Si ya usas `notas/` y `reuniones/` del tema 10, no hace falta moverlas: basta decirle a Claude que cuentan como notas y registros.

Para consultar, se pregunta conversando: «¿Qué tareas siguen abiertas y a cargo de quién?», «¿Qué decidimos sobre el presupuesto y cuándo?», «¿Hay alguna decisión reemplazada que todavía cite algún documento?».

## Pruébalo ahora

> Quiero llevar mi documentación con tareas, decisiones, referencias, registros y notas, como explica el tema 13 de este paquete. Crea la carpeta `documentacion/` con una subcarpeta por tipo y un `LEEME.md` que explique en pocas líneas qué va en cada una. Agrega a mis instrucciones que mantengas este sistema a medida que trabajamos: que abras una tarea cuando quede algo pendiente, que escribas una decisión cuando elijamos algo difícil de revertir y que me avises cada vez que crees o cierres un documento. Si ya tengo minutas o notas, dime cómo las acomodarías antes de mover nada.

Y al día siguiente, en otra conversación:

> ¿Qué tareas siguen abiertas y qué decisiones tomamos esta semana?

## Límites y tropiezos

- **No documentes por documentar.** Una decisión por cada detalle infla el sistema hasta que nadie lo lee. Si dudas, pregúntate quién va a cerrar ese documento.
- **Claude puede equivocarse de tipo** o convertir una idea en decisión. Revisa lo que crea, sobre todo las decisiones.
- **Aquí nadie revisa la estructura por ti.** La versión de Ricardo tiene además un validador automático que revisa enlaces rotos y encabezados incompletos, pero requiere instalar Node.js (un programa que no viene con la app) y no viene en este paquete. Sin él, de vez en cuando pídele a Claude: «Revisa que todos los enlaces entre documentos apunten a algo que existe».
- **Datos de otras personas**: lo dicho en el tema 10 vale aquí, sobre todo si subes la carpeta a GitHub (tema 4).

## Para saber más

- Cómo recuerda Claude entre sesiones (`CLAUDE.md` y memoria automática): https://code.claude.com/docs/en/memory
- Skills, si quieres convertir este sistema en una receta propia (tema 6): https://code.claude.com/docs/en/skills
- Panel de archivos de la pestaña Code: https://code.claude.com/docs/en/desktop#open-and-edit-files
