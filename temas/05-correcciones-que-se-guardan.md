# Tema 5. Correcciones que se guardan y la memoria

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

## Qué es y para qué te sirve

Si trabajas con Claude un buen rato, tarde o temprano vas a corregirlo: «eso no te lo pedí», «ese dato no lo comprobaste», «eso lo decidía yo». El problema es que cada sesión nueva empieza sin recordar las anteriores. Si la corrección se queda solo en la conversación, mañana se repite el mismo error.

La idea de este tema es sencilla: **cada corrección se anota, para que no se repita.** En este paquete eso pasa de dos maneras que conviven.

- **Tu archivo de correcciones**, `mi-forma-de-trabajar/correcciones.md`. El `CLAUDE.md` del paquete le pide a Claude que, cada vez que lo corrijas o le confirmes una forma de hacer las cosas que no era obvia, agregue ahí una línea con la fecha y te avise. Ese archivo se carga al empezar cada sesión. Lo abres en el panel de archivos y lo editas a mano como cualquier documento. Se queda siempre en `mi-forma-de-trabajar/`, aunque el resto de tu forma de trabajar esté en `.claude/rules/` (tema 7), para que puedas editarlo a mano sin un editor de texto.
- **La memoria automática de Claude Code** (en inglés, *auto memory*): notas que Claude escribe para sí mismo, sin que se lo pidas. Ahí guarda quién eres y cómo prefieres trabajar, las correcciones que le haces, el estado de lo que tienen en curso y dónde encontrar cosas. No guarda algo en cada sesión: él decide qué vale la pena recordar.

La diferencia: tu archivo lo controlas tú; la memoria la escribe Claude según su criterio, y conviene revisarla de vez en cuando.

## Qué conviene anotar

Ricardo, quien armó este paquete, lleva meses anotando cada corrección que le hace a Claude. Las que más se repiten son de estos tipos:

- **Afirmar sin comprobar:** dice como hecho una cifra que sacó de un documento viejo o de lo que creía recordar.
- **Decidir por ti:** toma una decisión que te tocaba, o da por cerrado un tema que dejaste abierto.
- **Contradecir lo acordado.**
- **Hacer más de lo pedido:** cambios, archivos o pasos que no pediste.
- **Ignorar una instrucción**, o repetir un error ya corregido.
- **Resumir de más o hablar en clave:** frases telegráficas, siglas que nunca te explicó.
- **Repetir lo mismo en varios lugares**, que después dejan de coincidir.

Una buena línea es corta: la fecha, qué pasó y qué esperabas. Lo que funciona bien no se anota, salvo cuando confirma algo que estaba a prueba.

## Cómo se ve en la app

`correcciones.md` aparece en el panel de archivos, dentro de `mi-forma-de-trabajar/`.

La memoria automática no vive en tu carpeta de trabajo, sino en la carpeta `.claude` de tu usuario (en Windows, dentro de `C:\Users\<tu-usuario>\.claude\projects\`), y solo en esta computadora. Para verla, la documentación oficial describe la tarjeta **«Memory»** en el panel de detalles de la sesión, a un lado del chat, junto a «Instructions» (los dos nombres pueden aparecer traducidos): desde ahí se ve y se edita. Requiere una versión reciente de la app; si no la ves, busca actualizaciones (en Windows, Help > Check for Updates…; en macOS, Claude > Check for Updates…; en español los nombres pueden estar traducidos). En nuestra prueba no revisamos esa tarjeta: esto es lo documentado, no algo comprobado.

Siempre te queda la vía más simple: preguntarle a Claude.

## Pruébalo ahora

Dile a Claude, en dos mensajes:

> Muéstrame mi archivo de correcciones y explícame cuándo vas a escribir en él.

> ¿Qué tienes guardado en tu memoria automática sobre mí y sobre esta carpeta?

Si quieres que algo quede en tu `CLAUDE.md` y no en la memoria, díselo así: «agrega esto a mi `CLAUDE.md`».

## Cuándo una corrección se vuelve regla

Tu archivo de correcciones es un historial: cuenta qué pasó, una vez cada vez. Tu `CLAUDE.md` (tema 2) es otra cosa: las pocas reglas que Claude debe tener presentes siempre. La documentación oficial recomienda agregar algo ahí cuando Claude comete el mismo error por segunda vez, o cuando te descubres escribiendo la misma corrección que ya escribiste en otra sesión.

Así que el camino es: la corrección se anota; si se repite, se vuelve regla. La regla es corta y general («cuando cites un dato, di de qué archivo sale»), no la historia completa. La propone Claude, la decides tú:

> Revisa mi archivo de correcciones. Si alguna se repite, proponme una regla corta para mi `CLAUDE.md` o para mi forma de trabajar, pero no la escribas hasta que te diga que sí.

## Límites y tropiezos

- **Ni el `CLAUDE.md` ni la memoria obligan a Claude.** La documentación lo dice: son contexto, no candados. Una regla bien escrita baja mucho los errores, pero no los elimina. Para lo que debe cumplirse siempre existen los hooks (tema 11).
- **La memoria automática puede guardar algo mal entendido.** Si encuentras algo equivocado, pídele a Claude que lo corrija o lo borre.
- **La memoria es de esta computadora.** No viaja contigo a otra máquina.
- **Un archivo de correcciones largo estorba**, porque se lee en cada sesión. Cada tanto, pídele a Claude que agrupe las que se repiten y te proponga cuáles ya pasaron a ser regla.

## Para saber más

- Cómo recuerda Claude tu proyecto: `CLAUDE.md` y memoria automática — https://code.claude.com/docs/en/memory
- Memoria automática en detalle — https://code.claude.com/docs/en/memory#auto-memory
- La tarjeta «Memory» en el panel de detalles de la sesión — https://code.claude.com/docs/en/desktop#see-session-details
