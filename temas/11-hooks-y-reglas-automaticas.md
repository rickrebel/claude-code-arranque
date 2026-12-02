# Tema 11. Hooks y reglas automáticas

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

## Qué es y para qué te sirve

Hay dos maneras de pedirle a Claude que haga algo siempre.

**Una instrucción escrita.** Tu `CLAUDE.md`, los archivos de `mi-forma-de-trabajar/` y las reglas de las que habla este tema son texto que Claude lee al empezar. La documentación oficial lo dice claro: Claude las lee e intenta seguirlas, sin garantía de que lo haga siempre, sobre todo si son vagas, si se contradicen o si la conversación ya es muy larga. Una instrucción escrita es como pedirle algo a una persona muy cumplida: casi siempre lo hace, y a veces se le olvida.

**Algo que la app ejecuta siempre.** Un **hook** (en inglés, «gancho») es una pequeña acción que la app de Claude, no Claude, ejecuta automáticamente en un momento fijo: cuando mandas un mensaje, cuando Claude está por editar un archivo, cuando termina de responder. No depende de que Claude se acuerde; ocurre cada vez.

Regla práctica: lo que admite criterio va escrito; lo mecánico que debe pasar sin excepción («nunca toques esta carpeta») puede ser un hook.

## Reglas por tema y reglas limitadas a una carpeta

Cuando tu `CLAUDE.md` crece, conviene partirlo por temas; ya lo haces con `mi-forma-de-trabajar/` (tema 2). La forma que trae Claude Code de fábrica es la carpeta `.claude/rules/`: cada archivo `.md` que pongas ahí se carga al empezar cada sesión, igual que el `CLAUDE.md`. La diferencia práctica: lo que está dentro de `.claude` no se edita a mano desde el panel de archivos (el tema 7 trata esa carpeta y cómo editarla con un editor de texto).

Lo que solo `rules/` permite son **reglas limitadas a una parte de tu carpeta**. Al principio de la regla se escribe para qué archivos vale (con un campo llamado `paths`), y Claude solo la carga cuando trabaja con esos archivos. Por ejemplo, una regla de estilo para los textos de `informes/` que no estorbe cuando trabajas en otra cosa. No necesitas aprender la sintaxis: «Crea una regla en `.claude/rules/` que solo se aplique a los archivos de `informes/` y diga que…».

Hay una alternativa que sí puedes editar a mano: un `CLAUDE.md` dentro de una subcarpeta. Claude lo lee cuando empieza a trabajar con archivos de esa subcarpeta. Las dos cosas se comprobaron en una laptop con Windows el 2026-12-02.

Ojo: las reglas siguen siendo instrucciones escritas, con el mismo margen de olvido que el `CLAUDE.md`.

## Un hook, en llano

Un hook tiene tres partes: **cuándo** (el evento: al mandar un mensaje, antes de editar, al terminar), **para qué** (opcionalmente, solo para cierta herramienta o archivo) y **qué hace** (un comando corto que la computadora ejecuta). Se guarda en un archivo de configuración, `.claude/settings.json` de tu carpeta, y está escrito en un formato llamado JSON que no tienes que leer.

Un ejemplo inofensivo y útil: **que cada mensaje tuyo lleve la fecha y la hora**. Un hook en el evento «al mandar un mensaje» (`UserPromptSubmit`) puede ejecutar un comando que escribe la fecha y la hora actuales, y la app se las pasa a Claude junto con tu mensaje. No borra, no envía, no cambia nada.

Otros usos comunes: bloquear la edición de una carpeta que no quieres que se toque nunca, o ejecutar una revisión automática después de cada edición.

## Pruébalo ahora

Este ejercicio es opcional; hazlo solo si ya te sientes cómoda o cómodo con los temas 1 a 3.

> Quiero un hook de proyecto que, cada vez que mande un mensaje, te pase la fecha y la hora actuales. Explícame primero en dos líneas qué vas a escribir y en qué archivo, y espera mi sí. Estoy en [Windows / macOS] y [tengo / no tengo] Git instalado.

Después de crearlo, abre una conversación nueva y pregúntale: «¿Qué fecha y hora es?». Para quitarlo: «Borra el hook de la fecha».

## Por qué es un tema avanzado

- **Un hook ejecuta comandos en tu computadora sin preguntarte cada vez.** No instales un hook que no entiendas, y menos uno que venga en un archivo de alguien más.
- **Un hook mal escrito puede estorbar**: bloquear acciones que sí querías o fallar en silencio. Si Claude empieza a comportarse raro justo después de crear uno, quítalo primero.
- **En Windows depende de Git.** Sin Git instalado, los hooks corren en PowerShell (la línea de comandos de Windows); con Git, en otro intérprete llamado Git Bash. Si instalas Git después de crear un hook, puede dejar de funcionar. Por eso, en el ejercicio, le dices a Claude si tienes Git.
- **No los vas a editar a mano.** Viven dentro de `.claude`, que el panel de archivos no deja editar. Todo se hace pidiéndoselo a Claude.
- No se comprobó si el menú `/hooks`, que en la consola lista los hooks configurados, funciona en la pestaña Code. Pregúntale a Claude «¿qué hooks tengo activos?» y que lea los archivos de configuración.

Lo que sí se comprobó en una laptop con Windows sin Git: un hook de proyecto del tipo `UserPromptSubmit` funcionó desde la pestaña Code.

## Para saber más

- Guía de hooks (con ejemplos): https://code.claude.com/docs/en/hooks-guide.md
- Referencia completa de hooks, incluido Windows sin Git Bash: https://code.claude.com/docs/en/hooks.md
- `CLAUDE.md`, `.claude/rules/` y reglas limitadas por `paths`: https://code.claude.com/docs/en/memory.md
- Qué va en cada archivo de la carpeta `.claude`: https://code.claude.com/docs/en/claude-directory.md
