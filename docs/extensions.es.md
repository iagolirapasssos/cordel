# Crear extensiones

Una extensión es un nuevo cajón de bloques para el [Studio](studio.html). Viaja dentro de tu proyecto, funciona en los juegos que exportas y se convierte en código VelloScript y vuelve a ser bloque, como los que ya trae el Studio.

Hay dos maneras de hacer una:

| Manera | Cuándo elegirla |
|---|---|
| [Creador de bloques](maker.html) | Pocos bloques, hechos en la pantalla, que juntan cosas que el Studio ya hace |
| Archivos en VelloScript | Bloques que necesitan código propio: dibujos, reglas, algo que pasa todo el tiempo |

Las dos dan lo mismo: un archivo `.json` pequeño, llamado paquete.

## La extensión más corta

Abre el [Creador de bloques](maker.html), pulsa **Bloque nuevo** y rellena:

| Campo | Qué escribir |
|---|---|
| La frase | `saltar (alto) pasos y volver` |
| Qué es | Un paso |
| Parte `alto` | Acepta número, empieza con 60 |
| El código VelloScript | `await saltito(me, $~alto)` |
| Código que debe ir antes | La función de abajo |

```velo
async fn saltito(me, alto) {
  let suelo = me.y
  me.y = suelo + alto
  await me.wait(0.3)
  me.y = suelo
}
```

Pulsa **Descargar**. En el Studio, abre las extensiones, ve a **Hechas por ti** y elige el archivo. El bloque ya está ahí.

La zona de prueba del Creador de bloques no tiene escenario. Los bloques que usan `me` solo funcionan después de llevarlos al Studio.

## Un ejemplo completo: el clima

La extensión **Clima** hace caer lluvia, nieve y hojas sobre la escena, con viento. Tiene un bloque de cada tipo:

| Bloque | Qué enseña a hacer |
|---|---|
| clima: [lluvia] con fuerza (60) | Un paso, con un menú y un número |
| viento (80) | Un paso que cambia un valor |
| ¿el clima es [lluvia]? | Un sí o no |
| fuerza del clima | Un número |
| con [nieve] durante (3) segundos | Un bloque con otros bloques dentro, que espera |
| cuando el clima cambie a [lluvia] | Un bloque que empieza un cordel |

Para verlo funcionar, abre las extensiones en el Studio y pulsa **Probar el ejemplo completo**.

Los archivos están en [examples/weather](https://github.com/iagolirapasssos/cordel/tree/main/examples/weather): [weather.velo](extensions/weather.velo) es la parte que funciona en el juego, [make.velo](extensions/make.velo) describe los bloques y [weather.json](extensions/weather.json) es el paquete que sale.

### 1. La parte que funciona en el juego

Es VelloScript normal. Una clase guarda las gotas, las mueve y las dibuja:

[[file examples/weather/weather.velo]]

La línea importante es `game.extra("weather", () => Weather(game))`. Entrega el objeto al juego con un nombre. El primer actor que lo pide lo crea, y los demás reciben el mismo. Desde entonces, el propio juego llama a estas funciones, si existen:

| Función | Cuándo se llama |
|---|---|
| `step(dt)` | Antes de cada imagen. `dt` es el tiempo que pasó, en segundos. Se detiene cuando el juego está en pausa |
| `back(c, scale, cam)` | Antes de dibujar los actores: queda detrás de ellos y sigue la cámara |
| `front(c, scale, cam)` | Después de los actores: queda delante de ellos y sigue la cámara |
| `screen(c, scale)` | Después de todo, sin seguir la cámara: bueno para lluvia, paneles y marcadores |

El juego ahorra batería: solo dibuja otra vez cuando algo cambió. Cuando tu dibujo se mueva, escribe `game.dirty = true` en `step`.

`c` es el [canvas 2D del navegador](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D). El punto 0, 0 es el centro del escenario. En el canvas, `y` crece hacia abajo. En los bloques, crece hacia arriba.

### 2. Los bloques

Cada bloque es una frase, sus partes y el código que escribe:

[[file examples/weather/make.velo]]

| En la frase | En qué se convierte |
|---|---|
| `(nombre)` | Un lugar para un valor, donde también se puede escribir |
| `[nombre]` | Un menú, un color, un interruptor, un texto |
| `<nombre>` | Un lugar para más bloques |

| En el código | Qué va ahí |
|---|---|
| `$nombre` | La parte. Un valor va entre paréntesis cuando los necesita |
| `$~nombre` | Lo mismo, sin paréntesis: úsalo cuando el valor está solo, como entre comas |
| `$do` | Los bloques de dentro de `<do>`, con las llaves |
| `$rest` | En un bloque que empieza un cordel, todo lo que cuelga de él |

El código puede tener tres cosas: `before` es lo que debe ir antes del programa, `uses` son los módulos de VelloScript que necesita y `text` es el código del bloque. El `before` entra una sola vez, aunque lo pidan veinte bloques.

La guía para desarrolladores explica [todos los tipos de partes y de aspecto](docs.html#es-crear-un-bloque).

### 3. Haz el paquete y ábrelo

Con [VelloScript](https://iagolirapasssos.github.io/velo-lang/) instalado, dentro de la carpeta de Cordel:

```text
velo run examples/weather/make.velo
```

En el Studio, abre las extensiones y elige el archivo en **Hechas por ti**. ¿Cambiaste algo? Hazlo y ábrelo otra vez: un paquete con el mismo `name` ocupa el lugar del anterior.

También puedes escribir el `.json` a mano. VelloScript solo facilita juntar los archivos.

## Bloques que empiezan un cordel

Usa esta forma, y el bloque también vuelve desde el código:

```velo
{id: "weather.when", role: "start", say: "cuando el clima cambie a [kind]",
  code: {velo: {text: "actor.on(\"weather:$kind\", async fn(me) $rest)"}}}
```

Cuando ocurra, avisa al juego:

```velo
game.tell(nil, "weather:rain")
```

El primer valor es quién debe saberlo: `nil` son todos los actores. Pon el nombre de tu extensión antes de los dos puntos, para que no se mezcle con otras.

## Cosas que tardan

El código de un bloque que espera empieza con `await`, y su función es `async`. Dentro de un bucle, llama a `await me.tick()` en cada vuelta. Eso da el turno a los otros actores y deja que el botón rojo pare tu código. Un bucle sin eso congela el juego.

| Llamada | Qué hace |
|---|---|
| `await me.wait(segundos)` | Espera sin parar a los demás |
| `await me.tick()` | El final de una vuelta del bucle |
| `me.now()` | El tiempo del juego, en segundos. Se queda quieto mientras el juego está en pausa |

## Qué puede usar tu código

| Nombre | Qué es |
|---|---|
| `me.x`, `me.y`, `me.dir`, `me.size` | El lugar, la dirección y el tamaño del actor, para leer y cambiar |
| `me.say(texto)`, `me.wear(disfraz)`, `me.play(sonido)` | Lo que hacen los bloques. Abre el código de cualquier programa para ver los demás |
| `me.touching("edge")`, `me.key("space")` | Preguntas sobre el escenario y las teclas |
| `me.data.vidas`, `game.data.puntos` | Las variables del actor y las de todos |
| `me.keep(nombre, valor)`, `me.kept(nombre)` | Valores para la próxima vez que alguien juegue |
| `game.w`, `game.h` | El tamaño del escenario: 480 y 360, u otro si el proyecto es 16:9, 9:16 o 4:5 |
| `game.mouse` | `x`, `y` y `down` |
| `game.actors` | Todos los que están en el escenario, con las copias |
| `game.tell(nil, "nombre:qué")` | Despierta los bloques que empiezan un cordel |

El código corre dentro de la caja cerrada del juego. No puede leer el proyecto del Studio, otras páginas, contraseñas ni archivos.

## Antes de compartirla

1. Escribe las frases en los idiomas que sabes: `say: {en: "...", pt: "...", es: "..."}`. Vale también para los menús, el cajón y el `tip`.
2. Prueba en los cuatro formatos del escenario. Usa `game.w` y `game.h` en vez de números fijos.
3. Pulsa la bandera dos veces seguidas, pausa y para a la mitad. Todo tiene que volver a empezar limpio.
4. Abre el código del actor, cambia algo y vuelve a los bloques. Tienen que ser los mismos.
5. Exporta un juego y juégalo.

Envía el `.json` a quien quieras. Quien abre un proyecto que usa tu extensión no necesita el archivo, porque va dentro del proyecto. Si alguien quita la extensión, solo salen sus bloques: los cordeles se cierran y hay un botón para deshacer.

Abre solo paquetes de personas en quienes confías: un paquete es un programa, y corre cuando corre el juego.

## Una extensión que viene con el Studio

Para enviar una extensión al propio proyecto, en vez de un paquete la escribes junto a las otras, en `src/stage`. Los archivos `kit_flat.velo` (bloques) y `flat/` (la parte del juego) son un buen modelo.

1. Los bloques, en un archivo `kit_alguna_cosa.velo`, con las ayudas de `kit_tools.velo`: `at` abre el cajón, `go` hace un paso, `get` un valor y `when` un comienzo. Los tres idiomas van en el mismo texto, separados por `|`.
2. En `kit.velo`, una línea en `EXTENSIONS` con el nombre, el icono y el color, y la llamada de tus bloques al final.
3. La parte del juego, en una clase creada por `game.extra`. En `me.velo`, un nombre en `TALKS` te da `me.alguna_cosa`.
4. Para bloques que empiezan un cordel, una línea en la lista de eventos de tu archivo, que se junta a las otras en `reader.velo`.
5. `velo run tests/all.velo` comprueba que cada bloque vuelve desde su código.
