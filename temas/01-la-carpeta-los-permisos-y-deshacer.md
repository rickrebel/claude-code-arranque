# Tema 1. La carpeta, los permisos y el botón «Deshacer»

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

## Qué es y para qué te sirve

Cuando abres una sesión en la pestaña Code de la app de Claude, eliges una carpeta. Esa carpeta es el lugar de trabajo de Claude: ahí lee, ahí crea archivos y ahí los edita. Todo lo que necesitas que vea (tus documentos, tus notas, las instrucciones de este paquete) conviene que viva dentro de ella. En algunos casos puede leer fuera de ella, pero su terreno normal es esa carpeta.

Claude no solo conversa: hace cosas. Edita archivos y ejecuta comandos, que son instrucciones que le da directamente a tu computadora (por ejemplo, mover o renombrar archivos). Por eso existe un sistema de permisos: decide qué puede hacer Claude sin preguntarte y qué tiene que consultarte antes.

## Cómo se ve en la app

Debajo de la caja donde escribes hay una fila de controles. Uno de ellos es el selector de carpeta y otro es el **selector de modo de permiso**. Los modos, según la documentación oficial (puede que tu app los muestre con otros nombres o traducidos):

- **Manual**: Claude te pregunta antes de editar un archivo o de ejecutar un comando. Ves el cambio propuesto y lo aceptas o lo rechazas.
- **Accept edits** (aceptar ediciones): Claude edita archivos sin preguntarte, pero sigue preguntando antes de ejecutar comandos que no sean de simple lectura o de manejo básico de archivos.
- **Plan**: Claude lee y explora, y te propone un plan sin tocar tus archivos. Sirve para tareas grandes: primero ves el camino, luego lo apruebas.
- **Auto**: Claude trabaja sin pedirte permiso a cada paso; en tu lugar, un segundo modelo revisa en segundo plano que cada acción corresponda a lo que pediste. Solo aparece si tu plan y el modelo elegido lo permiten.
- **Bypass permissions** (saltarse los permisos): no pregunta casi nada. La documentación oficial dice que solo se use en máquinas aisladas, así que no es para tu computadora de todos los días.

Puedes cambiar de modo en cualquier momento de la sesión. El modo que eliges se recuerda para esa carpeta, salvo Plan, que vale solo para la sesión. Revisa el selector antes de tu primer mensaje para saber en cuál estás.

Cuando Claude te pide permiso, contestas sí o no. Si dices que no, Claude no lo hace; dile por qué y qué prefieres. Algunas acciones riesgosas, como borrar carpetas importantes con un comando, te las pregunta en cualquier modo.

Después de cada respuesta en la que Claude cambió archivos aparece una línea como «Se modificaron 3 archivos», con el conteo de lo que cambió, y un botón **«Deshacer»** por archivo. Ese botón regresa el archivo a como estaba antes de ese cambio. Funciona aunque no tengas git instalado (el tema 4 explica qué es git): Claude Code guarda por su cuenta una copia de lo que edita, lo que la documentación llama puntos de restauración.

## Pruébalo ahora

Funciona en el modo en que estés; no hace falta cambiarlo (solo en Plan Claude no crea archivos, así que para este ejercicio usa cualquier otro).

1. Fíjate en qué modo estás.
2. Escríbele a Claude: «Crea un archivo que se llame prueba.md con tres ideas para mi semana».
3. Si estás en Manual, Claude te va a pedir permiso: acéptalo. En Accept edits o en Auto no aparece ningún aviso, porque en esos modos la app deja que Claude edite archivos sin preguntarte; es normal.
4. Ahora escríbele: «Agrega una cuarta idea a prueba.md».
5. Debajo de la respuesta, busca «Se modificaron…» y pulsa «Deshacer» en prueba.md. Abre el archivo: la cuarta idea ya no está.
6. Si quieres, pídele: «Explícame qué modo de permiso me conviene para lo que hago». La documentación oficial sugiere empezar las tareas complejas en Plan.

## Límites y tropiezos

- **«Deshacer» no es un historial.** La documentación dice que sirve para recuperarse rápido dentro de una sesión y que no sustituye al control de versiones. Guarda copias para tus últimos 100 mensajes de cada sesión (cada mensaje tuyo crea un punto de restauración) y las borra unos 30 días después del último uso.
- **No alcanza a todo.** Cubre lo que Claude cambió con su herramienta de edición de archivos. Lo que Claude haga solo con un comando (mover, borrar o generar archivos así) puede quedar fuera, igual que lo que editen sus subagentes (asistentes auxiliares que verás en el tema 8). Si dudas, pregúntale: «¿Esto que hiciste se puede deshacer con el botón?».
- **Puede pisar tus propios cambios.** Si tú editaste a mano un archivo que Claude también tocó, regresarlo a un punto anterior puede borrar lo que escribiste después. Haz una copia antes.
- **Si el botón no está o no sirve**, pídeselo con palabras: «Regresa prueba.md a como estaba antes de tu último cambio». Claude sabe qué hizo en la conversación.
- **Dónde poner la carpeta.** Este paquete recomienda crearla fuera de Documentos y de OneDrive (por ejemplo `C:\Users\<tu usuario>\claude\`). Hay reportes, que no hemos verificado, de fallos al escribir en carpetas que OneDrive sincroniza; en nuestra prueba en Windows no falló nada.

## Para saber más

- Modos de permiso en la app de escritorio: https://code.claude.com/docs/en/desktop#choose-a-permission-mode
- Los modos de permiso en detalle: https://code.claude.com/docs/en/permission-modes
- Cómo funcionan los permisos y la carpeta de trabajo: https://code.claude.com/docs/en/permissions
- Puntos de restauración y sus límites: https://code.claude.com/docs/en/checkpointing
