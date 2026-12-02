# Tema 7. Un editor de texto y la carpeta `.claude`

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

## Qué es la carpeta `.claude` y para qué te sirve

Dentro de tu carpeta de trabajo hay (o habrá) una carpeta llamada `.claude`, con punto al principio. Es donde Claude Code busca la configuración propia de esta carpeta:

- `rules/`: reglas que Claude lee al empezar cada sesión, igual que tu `CLAUDE.md`.
- `skills/`: tus skills (tema 6).
- `agents/`: tus subagentes guardados (tema 8).
- `settings.json`: ajustes y permisos.

Existe además la carpeta `.claude` de tu usuario (en Windows, `C:\Users\<tu-usuario>\.claude`), que vale para todas tus carpetas de trabajo; esa es del tema 12. El punto al principio del nombre es una convención para carpetas de configuración: en macOS el Finder las esconde (para verlas, Cmd + Mayúsculas + punto); en Windows, por lo general, se ven normalmente.

## Por qué el panel la muestra pero no la deja editar

Lo comprobamos en una laptop con Windows: el panel de archivos muestra la carpeta `.claude`, pero al intentar editar a mano el `SKILL.md` de un skill (tema 6) apareció «Este archivo no se puede editar aquí». La documentación nombra además `.claude/settings.json` y `.mcp.json` como archivos que el panel solo muestra; no probamos uno por uno los demás archivos de `.claude`, así que cuenta con que tampoco se dejen editar. Lo que está fuera de `.claude`, incluido el `CLAUDE.md` de la raíz, sí se edita. La app no explica el motivo y no hay ajuste documentado que lo cambie. Por eso, si no tienes un editor de texto, este paquete guarda tu forma de trabajar en `mi-forma-de-trabajar/`, que sí editas en el panel.

## Las tres salidas para editar lo que está en `.claude`

**1. Pedírselo a Claude.** No requiere instalar nada: Claude sí puede crear y editar archivos dentro de `.claude` (lo comprobamos). Ejemplo: «En la regla de ortografía, agrega que uses comillas latinas». Según la documentación (no lo probamos), en los modos de permiso que preguntan, Manual y Accept edits, cada edición dentro de `.claude` te pide permiso (en Accept edits, aunque las demás ediciones no lo pidan).

**2. Mostrarlo en el Explorador y abrirlo con el Bloc de notas.** En el panel de archivos, haz clic derecho sobre el archivo y elige la opción para mostrarlo en el Explorador (en la documentación, *Show in Explorer*; puede aparecer traducida). Se abre la carpeta en el Explorador de Windows. Ahí, clic derecho sobre el archivo → **Abrir con** → **Bloc de notas**. Editas, guardas con Ctrl + S y listo. Este camino viene de la documentación; no lo probamos de punta a punta. En macOS la opción equivalente se llama, según la documentación, *Show in Finder*; tampoco la probamos.

**3. Un editor de texto instalado y el menú «Abrir en».** Con clic derecho sobre un archivo, según la documentación la app ofrece **«Abrir en»** (en la documentación, *Open in*; puede aparecer traducida) y lista los editores que encuentra instalados. La documentación menciona como ejemplos VS Code, Cursor y Zed.

## Qué editor conviene y cómo se instala

Recomendamos **Visual Studio Code** (VS Code): es gratuito, funciona en Windows y macOS, la documentación lo nombra para el menú «Abrir en», se puede poner en español y muestra los `.md` con formato (Ctrl + Mayúsculas + V). Además tiene una extensión oficial de Claude Code, para trabajar con Claude dentro del mismo editor; no hace falta para este paquete, pero vale la pena cuando ya te sientas en confianza: https://code.claude.com/docs/en/vs-code. Su defecto es que trae muchísimas funciones que no vas a usar: ignóralas, igual que las invitaciones a instalar otras extensiones.

Cómo instalarlo:

1. Entra a https://code.visualstudio.com/ y descarga la versión para tu sistema.
2. **En Windows**, abre el instalador y acepta sus opciones. Si ofrece agregar «Abrir con Code» al menú del Explorador, márcalo: te sirve para la salida 2.
3. **En macOS**, abre el archivo descargado y arrastra la aplicación a Aplicaciones.
4. Cierra la app de Claude y vuelve a abrirla. No comprobamos si hace falta para que VS Code aparezca en «Abrir en», pero con git sí hizo falta.

En Windows, una opción más ligera es Notepad++ (https://notepad-plus-plus.org/), gratuito y sencillo. No comprobamos si aparece en «Abrir en»; con la salida 2 funciona igual.

## Mover tu forma de trabajar a `.claude/rules/` (si lo prefieres)

Con un editor instalado ya no dependes del panel, y puedes, si quieres, mover `sobre-mi.md` y `como-hablarme.md` de `mi-forma-de-trabajar/` a `.claude/rules/`, el lugar donde Claude Code espera las reglas de una carpeta. Para Claude da lo mismo: los archivos de `.claude/rules/` se cargan solos al empezar cada sesión, y los de `mi-forma-de-trabajar/` se cargan porque tu `CLAUDE.md` los importa con líneas que empiezan con `@`. La diferencia es para ti: dónde te resulta más cómodo editarlos. `correcciones.md` se queda siempre en `mi-forma-de-trabajar/`: Claude escribe en él a menudo, y así lo sigues editando en el panel sin depender del editor. Si no tienes editor, quédate como estás. Si en la entrevista inicial ya tenías editor (o lo instalaste entonces), esto ya está hecho.

Si decides moverlo, pídeselo a Claude así:

> Quiero pasar mi forma de trabajar a `.claude/rules/`. Mueve ahí `sobre-mi.md` y `como-hablarme.md` de `mi-forma-de-trabajar/`, deja `correcciones.md` donde está, quita del `CLAUDE.md` las dos líneas con `@` que importaban los archivos movidos y actualiza cualquier instrucción que los mencione. Muéstrame cómo quedó todo.

Después abre una sesión nueva y pregúntale: «¿Qué reglas cargaste al empezar esta sesión?». Así confirmas que no se perdió nada.

## Pruébalo ahora

En el panel de archivos, abre la carpeta `.claude` y haz clic derecho sobre cualquier archivo: fíjate en la opción para mostrarlo en el Explorador y en «Abrir en». Si aún no tienes carpeta `.claude`, dile a Claude: «Explícame qué hay en la carpeta `.claude` de esta carpeta de trabajo y para qué sirve cada cosa».

## Límites y tropiezos

- **No edites a mano `settings.json` si no sabes qué hace.** Un error de formato puede impedir que se apliquen tus ajustes. Pídeselo a Claude.
- **Si editas un archivo afuera mientras Claude trabaja**, guarda antes de pedirle algo, para que lea tu versión.
- **El Bloc de notas no muestra el formato** de los `.md`: verás los `#` y `**` tal cual. Es normal.

## Para saber más

- Editar archivos en la app y los archivos de solo lectura — https://code.claude.com/docs/en/desktop#open-and-edit-files
- Abrir archivos en otras aplicaciones (*Open in*, *Show in Explorer*) — https://code.claude.com/docs/en/desktop#open-files-in-other-apps
- Qué hay en la carpeta `.claude` — https://code.claude.com/docs/en/claude-directory
- Reglas en `.claude/rules/` e importar archivos con `@` — https://code.claude.com/docs/en/memory
