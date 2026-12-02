# Tema 12. Lo global, la web y Cowork

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió. Cowork y la web cambian rápido: verifica en especial esa parte.

Tres preguntas que llegan con la soltura: ¿cómo hago que mi forma de trabajar valga en todas mis carpetas?, ¿puedo usar esto desde el navegador?, ¿qué es Cowork?

## 1. Lo global: la carpeta `.claude` de tu usuario

Hasta ahora todo vive en tu carpeta de trabajo y vale solo cuando la abres en la pestaña Code. Existe otro nivel: una carpeta `.claude` dentro de tu carpeta personal de usuario. En Windows está en `C:\Users\<tu-usuario>\.claude\`; en macOS, en `/Users/<tu-usuario>/.claude/`. Lo que pongas ahí vale **en todas las carpetas** que abras con Claude Code: un `CLAUDE.md` global, reglas (`rules/`), skills y subagentes. Claude Code también guarda ahí cosas suyas, como su memoria automática, así que no estará vacía.

Se comprobó en una laptop con Windows el 2026-12-02 que la pestaña Code carga todo esto.

**Cuándo conviene subir algo a lo global.** Cuando empiezas a trabajar en una segunda carpeta (otro proyecto, otro cliente) y te descubres repitiendo lo mismo: tu forma de escribir, tu ortografía, «pregúntame antes de borrar». Si dudas, déjalo en la carpeta: subirlo después es fácil.

**Cómo hacerlo sin consola.** La pestaña Code no deja editar a mano nada dentro de una carpeta `.claude`. Dos salidas:

- Pedírselo a Claude, que sí puede crear y editar esos archivos (comprobado): «Copia mis reglas de escritura de mi forma de trabajar (en `mi-forma-de-trabajar/` o en `.claude/rules/`, según dónde estén) a mi `CLAUDE.md` global, y quítalas de esta carpeta para que no estén dos veces».
- Abrir el archivo con un editor de texto (tema 7).

**Dos cuidados.** Primero, si una instrucción global y una de la carpeta se contradicen, Claude puede seguir cualquiera de las dos; no gana automáticamente la más cercana. Segundo, lo global vive solo en tu computadora: no viaja a la web, ni a Cowork, ni a otra computadora.

## 2. Claude Code en la web

En `claude.ai/code` puedes usar Claude Code desde el navegador, sin la app. La diferencia de fondo es **dónde corre**: no en tu computadora, sino en una máquina en la nube de Anthropic. La app de escritorio también puede lanzar sesiones así, eligiendo un entorno «Cloud» al empezar.

- **Exige GitHub.** Para trabajar con tus archivos, la sesión en la nube parte de una copia de un repositorio tuyo en GitHub (tema 4).
- **Solo ve lo que está en el repositorio.** Tu `CLAUDE.md` de la carpeta, sus `.claude/rules/` y sus skills viajan si los subiste. Tu `.claude` global no: vive en tu computadora. Lo que sí carga son los skills que tengas activados en tu cuenta de claude.ai.
- **Sigue trabajando aunque cierres la laptop**, y la puedes revisar desde el teléfono.
- **Hasta donde revisamos, su panel de archivos solo muestra**: para cambiar algo, se lo pides a Claude. No se probó en esta guía.

Cuándo te sirve: para tareas largas que quieres dejar corriendo, o para trabajar desde una computadora que no es la tuya.

## 3. Cowork

Cowork es otro modo de la app de Claude (también en la web y el celular) pensado para encargarle tareas largas, como armar una presentación con unos datos. Anthropic está fusionando Cowork con el chat normal, así que puede que en tu app ya no aparezca con ese nombre.

- **Corre en servidores de Anthropic.** Desde el 6 de octubre de 2026, en los planes Pro, Max y Ultra, las tareas nuevas de Cowork corren en la nube y no hay forma de cambiarlo. Tus carpetas se quedan en tu computadora: Cowork solo alcanza las que conectas, a través de la app de escritorio y mientras está abierta, y baja una copia de cada archivo que necesita.
- **Tiene su propio mecanismo de skills.** Skills, plugins y conectores se administran desde **Customize** (puede aparecer traducido) en la barra lateral y se guardan en tu cuenta. No lee tu carpeta `.claude` global: si un skill tuyo vive solo ahí, para usarlo en Cowork tienes que agregarlo en Customize.
- **No hace `git push`**, es decir, no puede subir tus cambios a GitHub; solo puede bajar.
- No se pudo confirmar si Cowork lee el `CLAUDE.md` de una carpeta conectada: la documentación oficial se contradice.

Lo que sí comparten las tres superficies son los **conectores** (tema 9): se guardan en tu cuenta y sirven en la pestaña Code, en la web, en Cowork y en el chat normal.

## En resumen

| | Pestaña Code | Web (`claude.ai/code`) | Cowork |
|---|---|---|---|
| Dónde corre | Tu computadora | La nube | La nube |
| Qué lee de tu configuración | Todo: tu carpeta y tu `.claude` global | Solo lo que está en el repositorio de GitHub | Lo que configures en Customize |
| Necesita GitHub | No | Sí | No |

Tu harness (todo lo que configura cómo trabaja Claude contigo) está pensado para la pestaña Code; para llevarlo a la web, el camino es subir tu carpeta a GitHub (tema 4).

## Pruébalo ahora

> Muéstrame qué hay en mi carpeta `.claude` global y explícame para qué sirve cada cosa. No cambies nada. Luego dime qué parte de mi forma de trabajar de esta carpeta valdría la pena subir a lo global.

## Para saber más

- Qué hay en la carpeta `.claude` de tu usuario y de tu proyecto: https://code.claude.com/docs/en/claude-directory
- `CLAUDE.md` global, reglas de usuario y orden de carga: https://code.claude.com/docs/en/memory
- Claude Code en la nube (qué carga y qué no): https://code.claude.com/docs/en/claude-code-on-the-web y https://code.claude.com/docs/en/cloud-environments
- Cowork: https://claude.com/docs/cowork/overview
- Cowork en la nube desde el 6 de octubre de 2026: https://support.claude.com/en/articles/15520349
- Qué permite Cowork con GitHub: https://claude.com/docs/cowork/guide/network-access
- Customize, skills y conectores en la app de escritorio: https://code.claude.com/docs/en/desktop#extend-claude-code
