# Tema 2. Tu `CLAUDE.md` y tu forma de trabajar

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

## Qué es y para qué te sirve

Cada sesión con Claude empieza en blanco: no recuerda lo que hablaron ayer. Para que no tengas que explicarle cada vez quién eres y cómo te gusta trabajar, existe un archivo llamado `CLAUDE.md`. Es un archivo de texto con instrucciones que Claude lee al empezar cada sesión, antes de tu primer mensaje.

El nombre termina en `.md` porque está escrito en Markdown: texto normal con unas pocas marcas sencillas, como `#` al inicio de una línea para un título o `-` para una lista. No necesitas saber más que eso.

En este paquete, el `CLAUDE.md` está en la raíz de tu carpeta. Trae las instrucciones de arranque (cómo hablarte, el temario) y, además, apunta a la carpeta `mi-forma-de-trabajar/`. Ahí vive lo tuyo: lo que contaste en la entrevista inicial y lo que vayas agregando. Si en la entrevista dijiste que tienes un editor de texto, `sobre-mi.md` y `como-hablarme.md` quedaron en `.claude/rules/` (tema 7), y en `mi-forma-de-trabajar/` queda tu archivo de correcciones, que siempre vive ahí.

## Cómo se carga

Dentro del `CLAUDE.md` verás líneas con una arroba seguida de una ruta, algo como `@mi-forma-de-trabajar/archivo.md`. Eso se llama importar: le dice a Claude «lee también este otro archivo, como si estuviera escrito aquí». Así tu forma de trabajar queda en archivos separados, fáciles de encontrar y de editar, pero Claude los lee completos en cada sesión.

Algunos detalles que da la documentación oficial:

- La ruta se cuenta desde el archivo que importa. Si el nombre de un archivo tiene espacios, hay que escribir una diagonal invertida antes de cada espacio; es más sencillo usar nombres sin espacios (con guiones, como `mi-forma-de-trabajar`).
- Una ruta entre comillas invertidas (`` ` ``) no se importa: se queda como texto.
- Importar no ahorra espacio: lo importado cuenta como si estuviera en el `CLAUDE.md`.
- Existe también un `CLAUDE.md` personal, que vale para todas tus carpetas; eso se ve en el tema 12.

## Cómo se ve en la app y cómo se edita

Tienes tres caminos:

1. **Pedírselo a Claude.** «Agrega a mi forma de trabajar que prefiero respuestas cortas». Es el más cómodo y funciona para cualquier archivo.
2. **A mano, en el panel de archivos.** Abre el panel de archivos de la sesión, haz clic en `CLAUDE.md` o en un archivo de `mi-forma-de-trabajar/` y escribe. Por defecto, lo que escribes se guarda solo. En nuestra prueba en Windows, el panel dejó editar a mano el `CLAUDE.md` de la raíz y un archivo de una subcarpeta normal, fuera de `.claude`; los archivos dentro de `.claude` no se pudieron editar desde ahí (el tema 7 explica cómo).
3. **La tarjeta «Instructions».** Según la documentación (no la comprobamos en nuestra prueba), en el panel de detalles de la sesión, a un lado del chat, la tarjeta «Instructions» (puede aparecer traducida) muestra y edita el `CLAUDE.md` de la carpeta. Junto a ella está «Memory» (también puede aparecer traducida), que muestra la memoria automática (tema 5). La documentación dice que requieren una versión reciente de la app; si no las ves, actualízala.

Un cambio que haces a mano entra con seguridad en la siguiente sesión que abras, porque el archivo se lee al empezar. Si quieres que la sesión actual lo tome en cuenta, díselo: «Acabo de cambiar mi CLAUDE.md, vuelve a leerlo».

## Qué conviene escribir y qué no

La documentación oficial lo resume así: escribe ahí lo que de otro modo tendrías que volver a explicar. Buenas señales para agregar algo:

- Claude cometió el mismo error por segunda vez.
- Escribiste la misma aclaración que escribiste la sesión pasada.
- Alguien nuevo en tu trabajo necesitaría saberlo para ayudarte bien.

Escribe instrucciones concretas, que se puedan comprobar: «Escribe en español de México, con acentos y signos de apertura» funciona mejor que «escribe bien». «Mis bases de datos están en la carpeta datos/» funciona mejor que «ten todo ordenado».

Lo que no conviene:

- **Textos largos.** La documentación recomienda menos de 200 líneas por archivo: entre más largo, peor lo sigue.
- **Instrucciones que se contradicen.** Si dos dicen cosas opuestas, Claude puede elegir cualquiera. Revísalas de vez en cuando.
- **Procedimientos de muchos pasos** que solo usas a veces. Eso va mejor en un skill (tema 6).
- **Contraseñas o datos delicados.** Estos archivos se leen en cada sesión y, si algún día subes la carpeta a internet (tema 4), irían con ella.

Una advertencia honesta: Claude toma el `CLAUDE.md` como contexto, no como una orden que la máquina obliga a cumplir. Lo sigue mejor entre más claro y breve sea, pero puede fallar. Para las reglas que no deben romperse nunca hay otros mecanismos (tema 11).

## Pruébalo ahora

Escríbele a Claude: «Lee mi CLAUDE.md y lo que importa, y dime en cinco líneas qué entendiste de cómo quiero trabajar. Luego dime qué te falta saber de mí».

Si algo no te representa, corrígelo a mano en el panel o pídele a Claude que lo cambie. Abre una sesión nueva y pregúntale lo mismo para ver la diferencia.

## Para saber más

- Cómo Claude recuerda tu proyecto (`CLAUDE.md`, importaciones, memoria automática): https://code.claude.com/docs/en/memory
- Tarjetas «Instructions» y «Memory» en la app de escritorio: https://code.claude.com/docs/en/desktop#see-session-details
- Editar archivos en el panel de la app: https://code.claude.com/docs/en/desktop#open-and-edit-files
