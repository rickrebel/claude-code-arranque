# Claude Code para empezar: tu paquete de arranque

Esta carpeta es un punto de partida para trabajar con Claude Code sin saber programar. La bajas, la abres en la app de escritorio de Claude y Claude te entrevista para conocer tu forma de trabajar. Después te acompaña en tu trabajo y, poco a poco, te va enseñando lo que necesitas saber de Claude Code, con un temario que avanza a tu ritmo.

No necesitas usar la terminal (esa ventana negra donde se escriben comandos), ni programar, ni instalar nada más que la app.

Preparado para la charla «Claude Code para no programadores» de Bandatos, el 2 de diciembre de 2026. La app se probó ese día en una laptop con Windows 11; este instructivo y la entrevista todavía no se han seguido de punta a punta, y nada de macOS se ha probado.

## Qué necesitas

- Una computadora con Windows o macOS.
- La app de escritorio de Claude, que se baja de https://claude.com/download.
- Una cuenta de Claude con plan de pago (Pro o superior). El plan gratuito no incluye Claude Code.

## Primeros pasos

### 1. Instala la app e inicia sesión

Baja la app de https://claude.com/download, instálala como cualquier programa y entra con tu cuenta. Arriba verás varias pestañas; la que vas a usar se llama **Code**.

### 2. Baja esta carpeta

En esta página de GitHub, haz clic en el botón verde **Code** (arriba de la lista de archivos) y luego en **Download ZIP**. Se baja un archivo comprimido, normalmente a tu carpeta Descargas.

### 3. Descomprímela en un lugar tranquilo

Te recomendamos ponerla en tu carpeta personal y no dentro de Documentos, Escritorio ni OneDrive: hay reportes de fallos al escribir archivos en carpetas que se sincronizan con la nube. El nombre y el lugar los eliges tú.

**En Windows:**

1. Abre el Explorador de archivos, escribe `%USERPROFILE%` en la barra de dirección (arriba) y presiona Enter. Esa es tu carpeta personal, por ejemplo `C:\Users\ana`.
2. Ve a Descargas, haz clic derecho sobre el ZIP y elige **Extraer todo…**. Como destino, elige tu carpeta personal.
3. Te queda una carpeta llamada `claude-code-arranque-main`. Puedes cambiarle el nombre, por ejemplo a `claude`.

**En macOS (sin probar):**

1. En Descargas, haz doble clic en el ZIP: aparece una carpeta llamada `claude-code-arranque-main`.
2. Abre una ventana de Finder, elige **Ir > Inicio** en el menú (esa es tu carpeta personal, la de la casita) y arrastra ahí la carpeta. Si usas iCloud para Escritorio y Documentos, evita esas dos por la misma razón que OneDrive.
3. Puedes cambiarle el nombre, por ejemplo a `claude`.

**Ojo:** a veces se crea una carpeta dentro de otra con el mismo nombre. La carpeta correcta es la que tiene adentro, directamente, los archivos `README.md`, `CLAUDE.md` y `ENTREVISTA.md`.

### 4. Ábrela en la pestaña Code

Abre la app, entra a la pestaña **Code** y, en la fila de controles que está debajo de la caja donde se escribe, haz clic en el control de carpeta y elige la carpeta del paso 3. A partir de ahí, todo lo que hagas en esa sesión ocurre dentro de esa carpeta.

### 5. Escribe tu primer mensaje

En la caja de mensaje escribe:

> Lee ENTREVISTA.md y entrevístame

y presiona Enter. Claude te hará preguntas de una en una, en dos partes: cómo dejar lista tu carpeta y cómo te gusta trabajar. Toma más o menos veinte minutos y la puedes pausar. Si en algún momento la app te pide permiso para algo, Claude te explicará qué es.

### Cada vez que vuelvas

Abre la app, entra a **Code** y empieza una sesión nueva con la misma carpeta; es lo normal. Tus conversaciones anteriores quedan en la barra lateral, por si quieres retomar alguna. Si dejaste la entrevista a medias, escribe «Sigamos con la entrevista», sea en una sesión nueva o en la anterior.

## Qué hay en la carpeta

| Archivo o carpeta | Qué es |
|---|---|
| `README.md` | Este instructivo. |
| `CLAUDE.md` | Instrucciones que Claude lee al empezar cada sesión: cómo hablarte, qué no hacer sin preguntarte, cómo acompañarte con el temario. |
| `ENTREVISTA.md` | El guion de la entrevista inicial. Se usa una vez. |
| `TEMARIO.md` | La lista de temas por aprender, con casillas que se van marcando. |
| `temas/` | Un documento por tema del temario. |
| `mi-forma-de-trabajar/` | Lo que Claude sabe de ti: a qué te dedicas, cómo quieres que te hable y las correcciones que le has hecho. Se llena en la entrevista. Si tienes un editor de texto, la entrevista pasa lo de ti y cómo hablarte a `.claude/rules/` (el tema 7 explica por qué); tus correcciones se quedan siempre aquí. |

Todo es tuyo: puedes cambiar cualquier archivo. Tu trabajo también va aquí, en las carpetas que quieras crear (o que le pidas a Claude que cree).

## Editar a mano

Cuando Claude menciona un archivo, haz clic en su nombre y se abre en el panel de archivos de la app, donde puedes editarlo; los cambios se guardan solos. Así puedes editar `CLAUDE.md`, `mi-forma-de-trabajar/`, `TEMARIO.md` y cualquier archivo tuyo. Para `CLAUDE.md`, la documentación describe además una tarjeta **Instructions** (puede aparecer traducida) en el panel de detalles de la sesión; requiere una versión reciente de la app y no la comprobamos en nuestra prueba.

Lo que el panel no deja editar es lo que está dentro de una carpeta llamada `.claude` (verás el aviso «Este archivo no se puede editar aquí»). Para eso tienes tres salidas:

- Pedirle a Claude que haga el cambio.
- Hacer clic derecho sobre el archivo, elegir la opción para mostrarlo en el Explorador (en la documentación, *Show in Explorer*; en macOS, *Show in Finder*; puede aparecer traducida) y abrirlo con el Bloc de notas o TextEdit.
- Instalar un editor de texto y usar la opción para abrirlo en otra aplicación del mismo menú (en la documentación, *Open in*; puede aparecer traducida). La entrevista y el tema 7 te cuentan más.

## Si algo sale mal

- **Claude cambió algo que no querías.** Debajo de cada respuesta aparece «Se modificaron N archivos» con un botón **Deshacer** para cada archivo. También puedes escribirle «deshaz lo último que hiciste».
- **Claude va por mal camino.** Detenlo con el botón de parar, junto a la caja de mensaje, o escríbele la corrección aunque siga trabajando: la lee en cuanto termina el paso en curso.
- **Quieres volver a empezar.** Baja el ZIP otra vez y descomprímelo en otro lugar.

El botón «Deshacer» funciona con lo que Claude edita, pero no es un historial de versiones de tu carpeta. Para eso existe git, que la entrevista te ofrece instalar y que explica el tema 4.

## Licencia

Este paquete está en el dominio público (licencia [CC0 1.0](LICENSE)): puedes copiarlo, cambiarlo y compartirlo como quieras, sin pedir permiso ni dar crédito.
