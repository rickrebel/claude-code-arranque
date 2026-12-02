# Tema 4. Versiones con git

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

## Qué es y para qué te sirve

Con Claude tus archivos cambian rápido. Tarde o temprano querrás volver a cómo estaba algo la semana pasada, o ver qué cambió entre ayer y hoy. Para eso sirve guardar versiones.

**Git** es el programa más usado en el mundo para eso. Funciona así: cuando decides que tu carpeta está en un buen punto, le pides que guarde una versión (en la jerga, un *commit*). Cada versión es una foto de todos tus archivos, con fecha y un mensaje que dice qué cambió. Una carpeta donde git guarda versiones se llama **repositorio**. Con eso puedes ver la lista de versiones, comparar dos y regresar a cualquiera, sin límite de tiempo.

No necesitas aprender git: Claude lo maneja; tú le dices cuándo guardar y qué buscar.

## Qué tienes sin git

Sin git ya tienes el botón «Deshacer» que viste en el tema 1: debajo de cada respuesta, un botón por archivo que lo regresa a como estaba. Pero tiene límites:

- Vale para recuperarte rápido dentro de una sesión. La documentación oficial dice que guarda copias para tus últimos 100 mensajes de cada sesión, que borra esas copias unos 30 días después y que no sustituye al control de versiones.
- No alcanza a todo: lo que Claude cambie con comandos o con sus subagentes puede quedar fuera.
- No te deja ver una comparación lado a lado. En la app, el panel «Cambios» dice «Los cambios requieren un repositorio de Git».

## Cómo instalar git

**En Windows**, descarga Git for Windows desde https://git-scm.com/install/windows y ejecuta el instalador. Ricardo, quien preparó este paquete, lo instaló en la laptop de prueba y dice que es fácil. Si alguna pantalla del instalador te hace dudar, descríbesela a Claude o mándale una captura. Si la app de Claude estaba abierta mientras lo instalabas, ciérrala por completo y vuelve a abrirla, para que lo encuentre.

**En macOS**, Apple incluye git en sus herramientas para desarrolladores (Command Line Tools). Lo más sencillo es pedirle a Claude: «Revisa si tengo git instalado; si no, ayúdame a instalarlo». Lo usual es que macOS abra una ventana ofreciendo instalar esas herramientas y que aceptes. Esto no lo comprobamos en la prueba de este paquete, que fue en Windows.

## Pruébalo ahora

Si ya hiciste tu primer commit en la entrevista inicial, tu carpeta ya es repositorio: salta al párrafo siguiente. Si no, con git ya instalado, escríbele a Claude:

> «Convierte esta carpeta en un repositorio de git y guarda una primera versión con un mensaje que diga qué contiene. Explícame en pocas palabras qué hiciste».

La carpeta de este paquete, si la bajaste como ZIP y no hiciste el commit en la entrevista, todavía no es repositorio; por eso el primer paso es convertirla. Claude puede preguntarte un nombre y un correo: git los anota en cada versión como autor. Se configuran una sola vez para toda tu computadora, no solo para esta carpeta; si ya lo hiciste en la entrevista, no te los volverá a pedir.

Luego pide un cambio cualquiera («agrega una línea a prueba.md») y abre el panel **«Cambios»**: ahora te muestra qué cambió desde la última versión guardada. Según la documentación, puedes abrir la comparación también haciendo clic en los conteos (como `+12 -1`) de la tarjeta «Cambios» del panel de detalles, y comentar una línea pasando el cursor sobre ella y pulsando el **+** que aparece junto a su número; para mandar todos tus comentarios juntos, **Ctrl+Enter** en Windows o **Cmd+Enter** en macOS. Claude lee tus comentarios y hace los ajustes.

Frases útiles para el día a día:

- «Guarda una versión con lo que llevamos».
- «¿Qué cambió desde la última versión?».
- «Regresa informe.md a como estaba en la versión del lunes».

Una costumbre que ayuda: guarda una versión antes de pedirle algo grande a Claude. Si sale mal, regresas a esa foto.

## GitHub, un respaldo opcional

Git guarda las versiones dentro de tu propia computadora. Si la computadora se pierde, se pierden también. **GitHub** es un sitio web donde puedes subir una copia de tu repositorio como respaldo (la acción de subirla se llama *push*). Es opcional y gratuito.

Si lo quieres: crea una cuenta en GitHub, crea ahí un repositorio **privado** (para que solo tú lo veas) y pídele a Claude: «Conecta mi carpeta con este repositorio de GitHub y sube mis versiones: [pega la dirección]». La primera vez tendrás que iniciar sesión en GitHub; cómo se ve esa ventana no lo comprobamos en la prueba de este paquete, así que deja que Claude te guíe paso a paso.

## Límites y tropiezos

- **Nada se guarda solo.** Si nunca pides guardar una versión, no hay historial.
- **Tu correo viaja con las versiones.** Si algún día haces público un repositorio, el nombre y correo de cada versión se ven. Si te importa, pídele a Claude que use un correo que no te moleste mostrar.
- **Cuidado con lo que subes.** Antes de subir algo a GitHub, aunque sea privado, pregúntate si ahí hay datos personales o confidenciales que no deberían salir de tu computadora. Puedes pedirle a Claude que ciertos archivos nunca entren a las versiones.
- **El panel necesita un repositorio, no solo git.** Instalar git no basta: el panel «Cambios» seguirá diciendo «Los cambios requieren un repositorio de Git» hasta que la carpeta se convierta en repositorio. Si ya lo es y el aviso sigue, cierra la app por completo y ábrela otra vez.

## Para saber más

- Puntos de restauración y por qué no sustituyen a git: https://code.claude.com/docs/en/checkpointing
- Panel de cambios y comentarios en la app de escritorio: https://code.claude.com/docs/en/desktop#review-changes-with-diff-view
- Git for Windows: https://git-scm.com/install/windows
- Instalar git en macOS: https://git-scm.com/install/mac
- Crear una cuenta en GitHub: https://docs.github.com/es/get-started/start-your-journey/creating-an-account-on-github
- Crear un repositorio en GitHub: https://docs.github.com/es/repositories/creating-and-managing-repositories/creating-a-new-repository
