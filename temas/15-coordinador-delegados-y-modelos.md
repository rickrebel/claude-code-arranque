# Tema 15. Coordinador, delegados y reparto por modelos

*Escrito el 2026-12-02.* Nota para Claude: si hoy han pasado más de tres meses desde esa fecha, antes de explicar este tema revisa en la documentación oficial (enlaces al final) si algo cambió, y dile a la persona qué cambió. Los nombres de los modelos cambian seguido: revísalos siempre.

Este es un tema avanzado. Supone que ya viste el tema 8 (subagentes). Vale la pena cuando tus trabajos ya no caben cómodos en una conversación: leer muchos documentos, editar muchos archivos, revisar a fondo antes de entregar.

## Qué es y para qué te sirve

Es una forma de organizar el trabajo que usa Ricardo, quien preparó este paquete. La conversación principal, la tuya con Claude, se vuelve **coordinadora**: platica contigo, decide lo que le toca decidir o te pregunta lo que te toca a ti (tema 3), encarga el trabajo y revisa lo que le entregan. El trabajo voluminoso lo cargan **delegados**: subagentes a los que se les encarga una parte. Ricardo usa sobre todo dos: uno que escribe (edita archivos, redacta, analiza) y uno que solo lee (explora carpetas o documentos y trae lo importante, sin poder cambiar nada).

Hay dos razones.

**La atención de la conversación principal es limitada.** Cada documento que Claude lee ocupa espacio en su memoria de trabajo (tema 8). Si la coordinadora lo lee todo y lo escribe todo, al rato pierde el hilo de lo que acordaron. Si delega, se queda con las conclusiones y con la conversación contigo.

**Quien revisa no debe ser quien hizo.** Cuando la coordinadora no escribió el texto, lo revisa con ojos más frescos. Y tú tienes un punto de control: lo que hizo el delegado pasa por la coordinadora antes de llegarte.

## Cómo se encarga bien

El delegado solo sabe lo que dice el encargo. Un buen encargo lleva cuatro cosas:

- **El propósito**: para qué es el trabajo y para quién. Con eso el delegado resuelve bien los detalles que nadie previó.
- **Lo ya decidido**: lo que tú ya resolviste, para que no lo reabra ni lo cambie.
- **El alcance**: qué archivos toca y cuáles no, y cuánto debe tardar o abarcar.
- **Qué devolver sin resolver**: las decisiones que son tuyas. El delegado hace todo lo que no dependa de ellas y te las trae con sus opciones.

No tienes que escribir tú el encargo; lo escribe Claude. Lo que sí puedes hacer es pedirle que te lo muestre antes de lanzarlo.

## Cómo se lee un reporte

Un delegado se equivoca con la misma seguridad con que acierta. Por eso:

- **Verificar antes de afirmar.** Antes de pasarte un dato del delegado como cierto, la coordinadora lo comprueba en el archivo; lo que no pudo comprobar te lo dice como duda.
- **Las desviaciones se presentan como desviaciones.** Si el delegado hizo algo distinto de lo encargado, aunque sea razonable, se te dice así: «pedí esto, hizo esto otro, mi opinión es…». No se esconde en el resumen.

## El reparto por modelos

Claude no es un solo modelo: hay varios, más capaces y más caros, o más rápidos y más baratos. La idea de Ricardo:

- **Un modelo más capaz** para coordinar y para todo lo que pide criterio: escribir, analizar, revisar, decidir qué importa.
- **Un modelo más barato** solo para volumen mecánico con un único resultado correcto: contar, buscar todas las apariciones de una palabra, renombrar algo ya definido. Si el trabajo admite más de una buena respuesta, ya pide criterio.

Los nombres de los modelos, lo que cuestan y cuál es el más capaz cambian con frecuencia, así que este documento no los fija. El modelo de tu conversación lo eliges en el selector de modelo que está bajo la caja de mensaje, hacia la derecha, y según la documentación puedes cambiarlo a media sesión. Un subagente, si no se le indica otro, usa el mismo modelo que tu conversación; al guardar uno en `.claude/agents/` puedes fijarle un modelo.

**Cada delegado gasta de tu plan**, con los mismos límites de uso que tu conversación. Varios a la vez gastan más rápido.

## Pruébalo ahora

Para un trabajo que implique leer varios documentos, dile a Claude:

> Para esto, quédate tú como coordinador: lanza un subagente que solo lea la carpeta `[nombre]` y te traiga lo importante, citando de qué archivo sale cada dato. Antes de lanzarlo, muéstrame el encargo: para qué es, qué ya decidí, qué puede tocar y qué debe devolverme sin resolver. Cuando vuelva, comprueba lo que vayas a afirmarme y dime si hizo algo distinto de lo que le pediste.

Y si quieres guardar un delegado con modelo fijo:

> Crea un subagente de esta carpeta llamado `contador`, que solo lea, para tareas mecánicas como contar o listar apariciones. Ponle el modelo más barato que esté disponible hoy, según la documentación oficial, y dime cuál elegiste. Muéstrame el archivo antes de guardarlo.

## Límites y tropiezos

- **Para un trabajo corto no hace falta.** Encargar cuesta: el encargo, la espera y la revisión. Si son un par de pasos, que Claude lo haga directo.
- **Un modelo barato en un trabajo de criterio sale caro**: lo que ahorras en plan lo pagas revisando y rehaciendo.
- **El resumen pierde detalle.** Lo que el delegado no puso en su reporte, la coordinadora no lo sabe. Pedir que cite de dónde sale cada cosa ayuda.
- **Mientras los delegados trabajan**, no hay mucho que conversar: la coordinadora espera a que todos terminen y te da un solo mensaje.

## Para saber más

- Subagentes, incluido cómo elegir su modelo — https://code.claude.com/docs/en/sub-agents#choose-a-model
- Modelos disponibles y cómo cambiarlos — https://code.claude.com/docs/en/model-config
- El selector de modelo en la app de escritorio — https://code.claude.com/docs/en/desktop
- Cómo se reparte el uso de tu plan — https://code.claude.com/docs/en/costs
