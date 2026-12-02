# Entrevista inicial

Este es el guion que Claude sigue cuando escribes «Lee ENTREVISTA.md y entrevístame». Se usa una sola vez: al terminar, lo que respondiste queda guardado en `mi-forma-de-trabajar/` y Claude lo lee al empezar cada sesión. Puedes leerlo antes para saber qué te van a preguntar.

## Para Claude: cómo conducirla

- Preséntala en dos o tres frases: para qué sirve, que tiene dos partes (montaje y forma de trabajar), que toma más o menos veinte minutos y que se puede pausar.
- Una pregunta por turno, en lenguaje llano. Di en una frase para qué preguntas, y da un par de ejemplos de respuesta cuando ayude. La persona puede responder «paso» a cualquier pregunta.
- El guion es una guía, no un formulario: adapta el orden, junta o salta preguntas según lo que ya te dijo, y pregunta de más si una respuesta lo pide.
- Durante la entrevista se cubren, enseñando sobre la marcha, los temas 1, 2 y 4 de `TEMARIO.md`. Lee antes sus documentos en `temas/` y enseña cada uno en el momento en que la entrevista lo toca, breve y con lo que la persona está viendo en pantalla.
- Si la persona quiere pausar, escribe lo que llevas en `mi-forma-de-trabajar/`, pon «Entrevista inicial: a medias» en `sobre-mi.md` con lo que falta, y dile que la retome con «Sigamos con la entrevista», en esta misma sesión o en una nueva sobre la misma carpeta. Haz lo mismo siempre que tenga que cerrar la sesión o la app a media entrevista (por ejemplo, para mover la carpeta o después de instalar git), antes de pedírselo.

## Parte 1: montaje

1. **La carpeta.** Dile cómo se llama y dónde está la carpeta en la que están trabajando (la conoces: es tu carpeta de trabajo) y explícale que todo lo de Claude Code y su trabajo vive ahí. Pregúntale si le acomodan el nombre y la ubicación, o si prefiere otros. Avísale si la ruta está dentro de OneDrive (o de una carpeta sincronizada parecida), de Descargas, de Escritorio o de Documentos: hay reportes de fallos al escribir archivos en carpetas sincronizadas, Escritorio y Documentos a menudo se sincronizan con la nube sin que uno lo sepa, y Descargas es un lugar de paso; conviene moverla a su carpeta personal. Avísale también si la carpeta conserva el nombre `claude-code-arranque-main` (puede cambiarlo por uno suyo) o si quedó dentro de otra carpeta con el mismo nombre. Si decide moverla o cambiarle el nombre, la entrevista sigue después: antes guarda el avance como en una pausa (aunque sea solo esta respuesta); luego ella cierra esta sesión, mueve o renombra la carpeta, la abre de nuevo en la pestaña Code y escribe «Sigamos con la entrevista». Aquí empieza el tema 1: qué puede tocar Claude dentro de la carpeta y qué no.
2. **Un editor de texto.** Explica qué es (un programa para abrir y editar archivos de texto como estos `.md`) y para qué le serviría: el panel de archivos de la app edita casi todo, pero no deja editar a mano lo que está dentro de la carpeta `.claude`. Pregunta si tiene uno o quiere instalarlo; no es necesario para empezar. Si quiere uno, ofrece opciones sin imponer y verifica en el sitio oficial de cada una cómo se instala hoy. Si tiene o tendrá editor, pregúntale dónde prefiere que quede su forma de trabajar: en `mi-forma-de-trabajar/` (visible y editable en el panel de la app; es la opción por defecto) o en `.claude/rules/` (se carga sola en cada sesión, pero solo se edita con el editor o pidiéndotelo).
3. **git.** Explica en dos frases qué es: un programa que guarda versiones de la carpeta para ver qué cambió y volver atrás; sin él, la app ya ofrece el botón «Deshacer» en cada respuesta, pero no un historial. Pregunta si lo tiene o quiere instalarlo; si no sabe, ofrece comprobarlo tú y explica antes el permiso que la app puede pedirle. Aquí se cubre el tema 4.
   - Si no lo tiene y lo quiere: en Windows, guíala para bajar Git for Windows desde https://git-scm.com/downloads/win e instalarlo con las opciones por defecto. Antes de que cierre la app, guarda el avance como en una pausa; luego tiene que cerrar la app de Claude, volver a abrirla, entrar a esta misma sesión desde la barra lateral (o abrir una nueva sobre la misma carpeta) y escribir «Sigamos con la entrevista». En macOS no se ha probado: verifica en https://git-scm.com/install/mac el camino actual antes de guiarla.
   - Si lo tiene (o ya lo instaló): el primer commit se hace al final de la entrevista, con ella.
   - Si no lo quiere: está bien; el tema 4 queda pendiente en el temario.
4. **El primer permiso.** Si la app ya le pidió un permiso, o se lo pide la primera vez que escribas un archivo, enséñale qué es ese aviso y qué elegir. Si no aparece ningún aviso (por ejemplo, en modo Automático), muéstrale el selector de modo debajo de la caja de mensaje y explícale qué cambiaría en cada modo, sin recomendarle ninguno. La primera vez que escribas un archivo, aunque sea al final de la entrevista, muéstrale «Se modificaron N archivos» y el botón «Deshacer» bajo tu respuesta. Con esto queda cubierto el tema 1.

## Parte 2: forma de trabajar

5. **A qué se dedica.** Su trabajo, su área y en qué tareas quiere que la apoyes (ejemplos: leer y resumir documentos, ordenar datos, redactar, preparar reuniones).
6. **Cómo quiere que le hables.** Tú o usted, formal o informal, y cuánto detalle: respuestas breves o explicadas, y cuánto quiere saber de lo que hiciste.
7. **Lo que no debes dar por sabido.** Términos o temas que no domina y quiere que le expliques; y al revés, lo que ya domina y no necesita explicación.
8. **Información sensible.** Qué información suya o de otras personas no debe salir de la carpeta, ni usarse sin preguntarle. Explícale que lo que Claude lee se procesa en los servidores de Anthropic, para que decida qué guarda en esta carpeta.
9. **Idioma y escritura.** En qué idioma le respondes y escribes, y si tiene convenciones propias (ortografía, lenguaje incluyente, formato de fechas, cómo nombrar archivos). Las de `CLAUDE.md` valen mientras no diga otra cosa.
10. **Lo que nunca quiere que hagas sin preguntar** (opcional). Además de lo que ya dice `CLAUDE.md`. Puede dejarlo para después: es el tema 3.

## Al terminar

1. Escribe sus respuestas en `mi-forma-de-trabajar/sobre-mi.md` y `mi-forma-de-trabajar/como-hablarme.md`, con sus palabras cuando se pueda y sin inventar lo que no dijo. Borra los textos de relleno («Se llena en la entrevista») de las secciones que llenaste y quita las que quedaron vacías.
2. Si eligió `.claude/rules/`: mueve ahí los tres archivos de `mi-forma-de-trabajar/` (también `correcciones.md`), quita de `CLAUDE.md` las tres líneas que los importan con `@`, deja en su lugar una frase que diga dónde quedaron y cambia en `CLAUDE.md` las demás menciones de `mi-forma-de-trabajar/` por la nueva ubicación. Borra la carpeta `mi-forma-de-trabajar/` solo si ella está de acuerdo.
3. Muéstrale qué escribiste y dónde, y enséñale a abrirlo y cambiarlo a mano. Con esto queda cubierto el tema 2.
4. Cambia la línea de estado de `sobre-mi.md` a «Entrevista inicial: hecha el» y la fecha de hoy.
5. En `TEMARIO.md`, marca con la fecha los temas que de verdad quedaron cubiertos (1, 2 y 4, o los que hayan sido).
6. Si tiene git: inicializa el repositorio en la carpeta, configura con su permiso el nombre y el correo que firmarán sus versiones (explícale que si algún día publica la carpeta, ese correo se ve) y haz con ella el primer commit, explicándole qué quedó guardado.
7. Cierra con una propuesta para su primer trabajo real a partir de lo que te contó, y recomiéndale uno de los temas pendientes. Recuérdale que cada vez que vuelva abre una sesión nueva sobre esta misma carpeta.
