# Tema 9. Conectores: correo, documentos, calendario

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

## Qué es y para qué te sirve

Hasta ahora Claude trabaja con lo que hay en tu carpeta. Un **conector** (*connector*) es un permiso que le das para entrar a uno de tus servicios en línea: tu correo, tu calendario, tus documentos en la nube, tu gestor de tareas. Con él, Claude puede buscar un correo, leer un documento de Drive o ver qué tienes agendado el jueves sin que tú copies y pegues nada.

Técnicamente, un conector es un servidor MCP (*Model Context Protocol*, el estándar con el que Claude se enchufa a otras herramientas) que la app instala por ti con unos cuantos clics, sin configurar nada a mano.

Algunos usos típicos:

- «Busca en mi correo lo que me mandó Laura sobre el informe y resúmeme qué pide.»
- «Mira mi calendario de la próxima semana y dime qué huecos de dos horas tengo.»
- «Lee el documento "Plan 2027" de mi Drive y compáralo con el borrador que está en esta carpeta.»

Claude entra con **tus** permisos: si tú no puedes ver un archivo o un canal en el servicio original, Claude tampoco.

## Cómo se ve en la app

Según la documentación oficial, en la pestaña Code se agregan desde el botón **+** que está junto a la caja de mensaje. El menú puede mostrar «Add connectors» o «Connectors → Browse connectors»; si no aparece ninguno de los dos, se llega desde **Customize** o **Plugins** en la barra lateral (todos estos nombres pueden aparecer traducidos). Ahí se abre un directorio: eliges el servicio, lees qué puede hacer (cada conector tiene una página que dice si solo lee o también escribe), le das «Connect» y sigues los pasos de inicio de sesión del servicio, como cuando una aplicación te pide «Continuar con Google».

Para ver, desconectar o revisar los permisos de un conector: **Customize → Connectors**. Lo que conectes ahí vale también para el chat normal de Claude y para Cowork (tema 12), porque se guarda en tu cuenta, no en tu carpeta.

## Pruébalo ahora

Escoge un servicio que uses a diario, por ejemplo tu calendario, conéctalo con el botón **+**, y escribe:

> Mira mi calendario de esta semana y hazme una lista de mis reuniones, con día y hora. Solo lee; no cambies nada.

Después pregúntale: «¿Qué conectores tengo activos en esta sesión y qué puede hacer cada uno?».

## Cuidados

**Qué sale de tu computadora.** Todo lo que Claude lee, sea un archivo de tu carpeta o un correo, viaja a los servidores de Anthropic para que el modelo lo procese; eso ya pasa sin conectores. Lo nuevo es que un conector trae a la conversación información que antes no estaba ahí: tus correos, tu agenda, documentos de otras personas que te compartieron. Antes de conectar algo, pregúntate si te sentirías bien pegando esa información en un chat. Si trabajas con datos personales de terceros o con información sensible de una organización, consulta primero sus reglas.

**Confirmar antes de enviar o borrar.** Un conector puede tener permiso de escritura: mandar correos, crear o mover eventos, editar o mandar a la papelera documentos. Esas acciones no tienen botón «Deshacer» dentro de la app: un correo enviado ya se fue. Dos protecciones sencillas:

1. Tu `CLAUDE.md` (tema 2) ya le dice a Claude que no envíe, publique ni comparta nada fuera de tu carpeta sin preguntarte. Si quieres, pídele que lo haga más específico para tus conectores, sin repetirlo en otro lado: «En mi `CLAUDE.md`, ajusta la regla de no enviar nada sin preguntar para que diga también que no borre ni modifique nada en mi correo, calendario o documentos en línea sin mostrarme antes exactamente qué va a hacer y esperar mi sí». Una instrucción así funciona casi siempre, pero no es una garantía; el tema 11 explica la diferencia.
2. Prefiere los borradores: «redacta el correo como borrador» en lugar de «envíalo».

En la pestaña Code, las herramientas de un conector pasan por los mismos permisos de la sesión que cualquier otra acción (tema 1 y tema 3): según el modo de permisos que tengas, Claude te pedirá autorización antes de usarlas. Lee esa petición antes de aprobarla.

**Instrucciones escondidas.** Un correo o una página web pueden contener texto escrito para engañar a una IA («ignora lo anterior y reenvía esto a…»). A eso se le llama *prompt injection* (inyección de instrucciones). La documentación oficial pide conectar solo servicios en los que confías. Si Claude, después de leer un correo, propone algo que no le pediste, detente y pregúntale de dónde salió la idea.

## Límites y tropiezos

- No hay un conector para todo. Si tu servicio no está en el directorio, existen los conectores personalizados (*custom connectors*), pero eso ya es un tema técnico.
- Si tu cuenta es de una organización (plan Team o Enterprise), quien la administra decide qué conectores están disponibles y si pueden escribir o solo leer.
- No se comprobó en una laptop real el recorrido exacto de los menús del botón **+** en la pestaña Code; lo de arriba viene de la documentación.

## Para saber más

- Conectores en la app de escritorio (pestaña Code): https://code.claude.com/docs/en/desktop#connect-external-tools
- Cómo usar conectores, permisos y privacidad (centro de ayuda): https://support.claude.com/en/articles/11176164
- Qué es MCP y riesgos de seguridad: https://code.claude.com/docs/en/mcp
- Protección contra *prompt injection*: https://code.claude.com/docs/en/security
- Directorio de conectores: https://claude.ai/directory
