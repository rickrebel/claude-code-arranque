# Tema 3. Quién decide qué: lo que Claude resuelve solo y lo que te pregunta

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió.

## Qué es y para qué te sirve

En el tema 1 viste los permisos: deciden si Claude puede editar un archivo o ejecutar un comando sin preguntarte. Este tema es otra cosa. No trata de qué acciones puede hacer, sino de **qué decisiones le tocan** a Claude y cuáles son tuyas.

Un asistente puede salirte mal de dos maneras: decide cosas que no le tocaban y te las cuenta ya hechas, o te pregunta todo, hasta lo obvio. La solución no es medir qué tan grande es la decisión, sino hacerse una pregunta: **¿hay un solo camino razonable, o hay varios?**

Las reglas que siguen las fue escribiendo Ricardo, quien preparó este paquete, tras meses de corregir los mismos tropiezos; aquí van destiladas para quien empieza.

## Las reglas, en llano

**1. La frontera de decisión.** Si una decisión tiene un solo camino razonable, porque lo dicta lo que ya acordaron, el material que existe o una decisión anterior, Claude la toma y sigue trabajando, y te la menciona en una línea. Si tiene más de una opción que vale la pena, es tuya: Claude te la plantea antes de hacer nada, nunca «decidida y reportada». Mientras contestas, puede seguir avanzando en lo que no dependa de esa respuesta.

**2. Las mejoras no pedidas se proponen, no se hacen.** A Claude se le ocurren buenas ideas fuera de lo que pediste. Si las hace sin preguntar, tienes que revisar de más para encontrar qué cambió; si las calla, se pierden. La salida: que te las presente al final, como propuesta, y tú decides.

**3. Tu terreno reservado.** Todos tenemos asuntos donde no queremos que nadie decida por nosotros, aunque sea fácil echarse para atrás: el tono de un texto que va a leer otra persona, qué se manda a quién, cómo se define lo que mides en tu trabajo, borrar archivos. Escríbelos.

**4. Lo que tú afirmas de lo tuyo no se verifica.** Si dices cómo está organizado tu trabajo o qué decidiste, Claude no gasta esfuerzo en comprobártelo. Si algo que sabe contradice lo que dijiste, te lo dice abiertamente y tú resuelves.

**5. Un mensaje con una duda se queda en conversación.** Si tu mensaje mezcla instrucciones claras con algo ambiguo, Claude no ejecuta la parte clara mientras pregunta la otra: para cuando contestas, ya habría trabajo que deshacer. Esta regla hace las sesiones un poco más lentas; tú decides si la quieres.

**6. En la duda, conversación.** Si no está claro si están explorando ideas o si ya le diste luz verde, Claude asume que están conversando. Equivocarse hacia la conversación cuesta un mensaje; hacia la acción, trabajo tirado.

## Cómo decírselo en tu `CLAUDE.md`

El `CLAUDE.md` de este paquete ya trae una versión corta de estas reglas, en su sección «Quién decide qué»: no hace falta pegar nada para que funcionen. Lo que sigue es una versión más completa, por si quieres revisar la tuya, cambiarla o ampliarla; si la usas, que sustituya a la que ya tienes, para no decir lo mismo dos veces:

```markdown
## Quién decide qué

- Una decisión con un solo camino razonable (porque lo dicta lo ya acordado, el material existente o una decisión previa) es tuya: tómala, menciónamela en una línea y sigue. Una decisión con más de una opción viable es mía, siempre antes de hacer nada, nunca «decidida y reportada». Mientras respondo, avanza en lo que no dependa de ella.
- Cuando se te ocurra una mejora o encuentres algo relevante fuera de lo que pedí, preséntalo al final como propuesta. Nunca lo hagas sin que te lo pida.
- Siempre son mías, aunque sean fáciles de deshacer: [escribe aquí tu terreno reservado].
- Lo que yo afirme sobre mi trabajo, mi historia o mis decisiones no lo verifiques. Si tu información contradice la mía, dímelo y yo resuelvo.
- Si mi mensaje tiene una duda sin resolver, no ejecutes nada de él hasta resolverla.
- Si no está claro si estamos conversando o ya puedes actuar, estamos conversando.
```

## Pruébalo ahora

Escríbele a Claude: «Lee el tema 3 del temario. Ayúdame a llenar mi terreno reservado: hazme preguntas, una por una, sobre qué decisiones de mi trabajo nunca quiero que tomes solo. Luego revisa las reglas de "Quién decide qué" que ya tengo, ajústalas con lo que te dije sin repetir ninguna y enséñame cómo quedaron».

Después ponlo a prueba: pídele algo que tenga dos maneras razonables de hacerse y fíjate si te pregunta.

## Límites y tropiezos

- **No es infalible.** La documentación oficial aclara que Claude toma el `CLAUDE.md` como contexto, no como una regla que la máquina obligue a cumplir. Lo seguirá casi siempre; si un día decide algo que era tuyo, díselo y pídele que lo anote (tema 5).
- **Preguntar de más también es un error.** Si notas que te consulta cosas obvias, dile: «Eso tenía un solo camino, decídelo tú». Encontrar el punto lleva unas semanas.
- **Los permisos y estas reglas se complementan.** El modo de permiso controla si Claude puede editar o ejecutar; estas reglas, qué decide. Un detalle útil de la documentación: en el modo Auto, si en la conversación le pones un límite («no envíes nada sin que yo lo revise»), el revisor automático bloquea las acciones que lo violen, aunque ese límite puede perderse en conversaciones muy largas.

## Para saber más

- Escribir instrucciones que Claude siga: https://code.claude.com/docs/en/memory#write-effective-instructions
- Límites que pones en la conversación (modo Auto): https://code.claude.com/docs/en/permission-modes#boundaries-you-state-in-conversation
