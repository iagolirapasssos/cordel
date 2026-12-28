# Guía

Cordel es un editor de bloques que pones en tu propio sitio web. Esta guía va de una página con dos líneas a un editor con bloques, aspecto y lenguaje de salida tuyos. Todos los programas de aquí están en VelloScript; si tu página es JavaScript puro, las mismas llamadas funcionan con `Cordel` en lugar de `cordel`.

## Ponerlo en una página

Cualquier página HTML puede tener un editor. Copia estas dos líneas:

```
<div data-cordel style="height: 600px"></div>
<script type="module" src="https://iagolirapasssos.github.io/cordel/cordel.js"></script>
```

El `div` puede decir cómo debe ser el editor:

| Atributo | Qué hace |
|---|---|
| `data-lang="pt"` | Idioma de los bloques: `en`, `pt` o `es` |
| `data-theme="night"` | `paper`, `night`, `woodcut`, `sea`, `contrast` o `auto` |
| `data-skin="solid"` | `paper`, `solid`, `outline`, `woodcut` o `glass` |
| `data-groups="start,talk,repeat"` | Solo estos cajones |
| `data-side="run,code"` | Paneles al lado: `run`, `code`, `look`, `problems`, `history` |
| `data-code="#program"` | Empieza con el código VelloScript que está en otro elemento |
| `data-pack="robot.json"` | Añade bloques hechos en el [Creador de bloques](maker.html) |
| `data-shelf="false"` | Esconde el estante. `data-bar="false"` esconde la barra |
| `data-readonly` | Muestra los bloques sin dejar que nadie los cambie |

Para alojarlo tú, construye el proyecto y copia estos archivos a una carpeta: `cordel.js`, `velo-runtime.mjs`, `runner.html`, `runner.css`, `velo.js`, `velo-libs.json` y `velo-pq.mjs`.

## Usarlo desde un programa

En VelloScript, copia la carpeta `src/cordel` a tu proyecto:

```velo
use "./cordel/cordel" as cordel

let editor = cordel.mount("#app", {lang: "pt", theme: "auto"})
editor.on("change", fn(e) { print(editor.code()) })
```

En JavaScript, espera el evento `cordel:ready` y usa `Cordel`:

```js
document.addEventListener("cordel:ready", () => {
  const editor = Cordel.mount("#app", { lang: "pt" });
  editor.on("change", () => console.log(editor.code()));
});
```

### Opciones de mount

| Opción | Qué hace |
|---|---|
| `kit` | Los bloques que se ofrecen. Sin ella vale el kit estándar |
| `packs` | Una lista de paquetes para añadir al kit |
| `lang`, `theme`, `skin` | Como en la tabla de arriba |
| `doc`, `code` | Qué abrir: un proyecto guardado o código VelloScript |
| `groups` | Ids de los cajones que se muestran |
| `side`, `panels` | Paneles que se muestran, y paneles tuyos |
| `shelf`, `bar`, `map`, `zoom` | `false` esconde cada uno de ellos |
| `widths` | El ancho inicial de cada parte, en píxeles: `{rail: 170, drawer: 340, side: 480}`. Las personas pueden arrastrar los bordes |
| `bar_items`, `menu` | Botones y opciones de menú tuyos: `{label, icon, run: fn(editor)}` |
| `block_menu`, `canvas_menu` | Más opciones para el menú de un bloque y el del lienzo |
| `brand` | Un nombre o un elemento al comienzo de la barra |
| `readonly` | No se puede cambiar nada |
| `max_blocks` | El máximo de bloques que puede tener un programa |
| `drag` | `"stack"` mueve un bloque y lo que cuelga de él, `"one"` mueve un solo bloque |
| `grid` | Los cordeles se detienen en múltiplos de este número |
| `undo` | Cuántos pasos recordar (200) |
| `starter` | El bloque con el que empieza un proyecto nuevo |
| `loose` | `true` ejecuta también los bloques que no cuelgan de nada |
| `rtl` | `true` para idiomas que se escriben de derecha a izquierda |
| `base`, `runner` | Dónde están los archivos de Cordel, cuando no están junto a `cordel.js` |

### Qué puede hacer un editor

| Llamada | Qué hace |
|---|---|
| `editor.code()` | El programa en VelloScript. `editor.code("arduino")` usa otro lenguaje del kit |
| `editor.save()` | El proyecto, como datos simples que caben en JSON |
| `editor.load(project)` | Abre un proyecto guardado |
| `editor.load_code(text)` | Convierte código VelloScript en bloques |
| `editor.run()`, `editor.stop()`, `editor.step()` | Ejecuta el programa en una caja cerrada |
| `editor.run({code: text})` | Ejecuta otro código en el mismo lugar |
| `editor.change("move", fn(doc) { ... })` | Cambia el proyecto en un solo paso de deshacer |
| `editor.undo()`, `editor.redo()`, `editor.tidy()` | Lo mismo que en el menú |
| `editor.select(id, {show: true})` | Selecciona un bloque y lo muestra |
| `editor.set_theme(name)`, `editor.set_skin(name)`, `editor.set_lang(name)` | Cambia el aspecto o el idioma |
| `editor.refresh_kit()` | Dibuja todo otra vez después de cambiar el kit |
| `editor.toast(text)`, `editor.dialog(title, element, buttons)` | Mensajes con el estilo del editor |
| `editor.on(event, f)` | Escucha un evento. Devuelve una función que deja de escuchar |
| `editor.destroy()` | Quita el editor de la página |

Los eventos son `change`, `select`, `run`, `finished`, `tell`, `panel`, `sheet`, `theme`, `lang`, `load`, `drag`, `widths` y `view`. Un programa en marcha puede hablar con tu página con `window.cordel_run?.tell(data)`, y tu página lo oye con `editor.on("tell", ...)`. Así sabe el [Jardín del robot](garden.html) que todas las flores están regadas.

## Crear un bloque

Un bloque se describe con una frase:

```velo
let kit = cordel.kit()
kit.group("robot", {label: "Robot", icon: "smart_toy", color: "#0b7285"})
kit.define("robot.jump", {
  group: "robot",
  say: {en: "jump (times) times to the [side]", pt: "pular (times) vezes para a [side]"},
  parts: {
    times: {type: "number", value: 3},
    side: {field: "choice", value: "left", options: [["left", {en: "left", pt: "esquerda"}], ["right", {en: "right", pt: "direita"}]]},
  },
  look: {icon: "bolt"},
  code: "robot.jump(\"$side\", $~times)",
})
let editor = cordel.mount("#app", {kit: kit})
```

| En la frase | En qué se convierte |
|---|---|
| `(nombre)` | Un encaje: un lugar para un valor, donde también se puede escribir |
| `[nombre]` | Un campo: un menú, un color, un interruptor |
| `<nombre>` | Un lugar para más bloques |
| `(item*)` | Una parte que se repite, con botones de más y menos |
| una línea nueva | Una línea nueva en el bloque |

El [Creador de bloques](maker.html) hace todo esto en la pantalla y te da el resultado como datos, VelloScript o JavaScript.

### Clases de bloques

Un bloque es un paso, salvo que digas otra cosa. `gives: "number"` lo hace un valor. `role: "end"` lo hace un último paso, sin nada debajo. `role: "start"` lo hace el comienzo de un cordel, como "cuando empiece el programa".

### Encajes y tipos

`type` dice qué acepta un encaje: `number`, `text`, `bool`, `list`, `map`, `any`, o una lista de ellos. La forma del encaje muestra el tipo. Añade los tuyos con `kit.value_type("place", {color: "#0b7285", form: "pill"})`. Las formas son `pill`, `note`, `cut`, `bracket` y `soft`.

### Campos

| Campo | Ajustes |
|---|---|
| `text`, `long`, `code` | `value` |
| `number`, `slider`, `angle` | `value`, `min`, `max`, `step` |
| `choice` | `options`: una lista de `[valor, palabras]` |
| `name` | Una variable. `suggest` da el primer nombre |
| `switch`, `color`, `date`, `key` | `value` |
| `grid` | Un dibujo pequeño hecho de cuadritos |
| `picture` | Una imagen de una dirección |

Un campo tuyo es una función que devuelve un elemento:

```velo
kit.field("stars", {draw: fn(f) {
  let b = dom.create("button", {type: "button"}, "*".repeat(f.value ?? 1))
  if f.live { b.addEventListener("click", () => f.set((f.value ?? 1) % 5 + 1)) }
  return b
}})
```

### Colores

Una parte de color abre un selector con todos los tonos, la opacidad, colores listos, los cuatro números y el código para escribir. Da un texto como `rgba(229, 72, 77, 1)`: rojo, verde y azul de 0 a 255 y la opacidad de 0 a 1. También se puede escribir `#e5484d`, `#e5484d80`, `hsl(...)` y nombres como `tomato`.

| Parte | Qué es |
|---|---|
| `{field: "color"}` | Un campo `[c]`, solo para elegir |
| `{type: "color"}` | Un encaje `(c)`: elige, o encaja un bloque que da un texto |
| `{field: "color", format: "hex"}` | El mismo selector sin opacidad, y el código recibe `#e5484d` |

### Partes que van y vienen

`clauses` son piezas que la persona puede añadir al bloque, como "si no, si":

```velo
kit.define("robot.try", {
  say: "try to reach (place) <do>",
  parts: {place: {type: "text"}},
  clauses: [{id: "fail", label: "if it fails", say: "if it fails <fail>"}],
  code: {velo: (b, g) => "if robot.reach({g.loose(b, "place")}) {g.block(b, "do")}" + ((b.clauses ?? []).length > 0 ? " else {g.block(b, "fail@0")}" : "")},
})
```

El código de una cláusula usa el nombre de la parte con su lugar: `fail@0` es el `<fail>` de la primera cláusula. Cada cláusula también puede tener:

| Ajuste | Qué hace |
|---|---|
| `many: true` | Se puede añadir más de una vez, como "si no, si" |
| `required: true` | No se puede quitar |
| `parts` | Sus propios encajes y campos, como el `parts` del bloque |

`start_clauses: ["fail"]` dice cuáles trae ya un bloque nuevo.

Con una cláusula simple, el bloque recibe un botón de más. Con más de una, o con `many`, recibe un **engranaje**: una ventana donde la persona añade las partes, las quita y las arrastra para cambiar el orden. Las partes quedan en el orden de la lista, y por eso "si no" es siempre la última. `editor.open_parts(id)` abre esa ventana desde tu programa.

## El código de un bloque

El código más simple es una frase con `$nombres`:

- `$times` es el valor de un encaje, con paréntesis cuando hacen falta.
- `$~times` es el mismo valor sin paréntesis extra, para lugares como el interior de una llamada.
- `$side`, en un campo, es el valor del campo, tal como es.
- `$do` son los bloques de dentro, con llaves alrededor.
- `$rest`, en un bloque que empieza un cordel, es todo lo que cuelga de él.

Un valor también dice con qué fuerza se mantiene unido su código, de 0 a 20, para que los paréntesis aparezcan solo donde hacen falta: `code: ["$a + $b", 12]`. Una llamada como `f(x)` es 18.

Cuando el código necesita un módulo, o código de apoyo antes del programa, usa un mapa:

```velo
code: {velo: {text: "await robot.go($~n)", uses: ["dom"], before: "let robot = Robot()"}}
```

Pon `waits: true` en un bloque cuyo código tiene `await`. Para todo lo demás, el código puede ser una función que recibe el bloque y el generador: `code: {velo: fn(b, g) { ... }}`.

### Del código de vuelta a los bloques

Un bloque que tiene una frase como código también se reconoce cuando el código se convierte en bloques. Escribe `robot.jump("left", 2)` y aparece tu bloque. El código que no tiene bloque propio se convierte en un bloque "código VelloScript", así no se pierde nada.

```blocks
let total = 0
for n in 1..=5 {
  total += n * 2
}
print("The total is {total}")
```

### Otros lenguajes

Los mismos bloques pueden dar código en más de un lenguaje:

```velo
kit.language("arduino", cordel.simple_language({label: "Arduino", file: ".ino", comment: "//"}))
kit.define("led.on", {
  say: "turn the light on",
  code: {velo: "led.on()", arduino: "digitalWrite(13, HIGH);"},
})
print(editor.code("arduino"))
```

Los bloques estándar traen solo código VelloScript. Para otro lenguaje, dales código con `kit.restyle("talk.say", {code: {arduino: "Serial.println($what);"}})`, o empieza con un kit vacío con `cordel.new_kit("mine")`.

## Cambiar el aspecto de los bloques

El aspecto de un bloque viene de su cajón, luego del propio bloque, luego de lo que la persona elige en el panel Apariencia. Cada `look` puede tener:

| Ajuste | Valores |
|---|---|
| `color`, `ink` | Cualquier color de CSS. `ink` es el color de las palabras |
| `icon` | El nombre de un icono, o uno tuyo |
| `skin` | `paper`, `solid`, `outline`, `woodcut`, `glass` |
| `size` | `small`, `normal`, `big` |
| `pattern` | `dots`, `stripes`, `grid`, `waves` |
| `radius` | Lo redondo de las esquinas, de 0 a 40 |
| `image` | Una imagen detrás del bloque |
| `form` | La forma de un bloque de valor |
| `draw` | Una función que dibuja el bloque entero |

Cambia un bloque que ya existe con `kit.restyle`, un cajón entero con `kit.group`, y quita un bloque con `kit.remove`:

```velo
kit.restyle("repeat.times", {look: {icon: "rocket_launch", skin: "solid"}, say: "do this (times) times <do>"})
kit.group("repeat", {color: "#7a3fd0"})
kit.remove("code.step")
```

Con `draw`, un bloque puede ser cualquier cosa que quepa en una página:

```velo
kit.define("music.note", {
  say: "play [pitch]", parts: {pitch: {field: "slider", value: 5, min: 1, max: 10}},
  look: {draw: fn(c) = dom.create("div", {class: "my-note"}, "Play ", c.part("pitch"))},
  code: "music.play($pitch)",
})
```

### Temas e iconos

```velo
cordel.theme("mint", {bg: "#e9fff4", panel: "#ffffff", accent: "#0a7a4b"})
cordel.icon("robot_arm", "M200-120v-80h560v80H200Z")
let editor = cordel.mount("#app", {theme: "mint"})
```

Un tema solo necesita los colores que son distintos de `paper`: `bg`, `dot`, `panel`, `card`, `ink`, `soft`, `line`, `accent`, `paper`, `shade`, y `dark: true` si es oscuro. El resto del editor es HTML y CSS normales, así que tu hoja de estilo puede cambiar cualquier otra cosa. Cambia la fuente con `.cd {--cd-font: "Tu fuente"}`.

## Paquetes

Un paquete es un conjunto de bloques escrito como datos simples. No tiene funciones, así que abrir el paquete de alguien nunca ejecuta su código en tu página.

```js
{
  "name": "Robot",
  "groups": {"robot": {"label": "Robot", "icon": "smart_toy", "color": "#0b7285"}},
  "blocks": [
    {"id": "robot.go", "group": "robot", "say": "move (n) steps", "parts": {"n": {"type": "number", "value": 5}}, "code": "robot.go($~n)"}
  ]
}
```

Cárgalo con `kit.load(pack)`, `mount(..., {packs: [pack]})` o `data-pack="robot.json"`.

## Ejecutar programas con seguridad

Los programas se ejecutan dentro de `runner.html`, en un marco que no alcanza tu página, sus cookies ni sus datos guardados. Mientras un programa se ejecuta, el editor ilumina el bloque, muestra las variables y puede hacerlo más lento, pausarlo o detenerlo. Los bloques marcados con "Pausar aquí al ejecutar" detienen el programa cuando llega a ellos.

Aun así, un programa puede mostrar lo que su autor quiera dentro de su propio marco. Si la gente comparte proyectos en tu sitio, avísales.

## Trabajar sin pantalla

El documento, el generador y el lector funcionan también en la terminal, para corregir ejercicios o convertir archivos:

```velo
use "./cordel/kit" { standard_kit }
use "./cordel/core/to_blocks" { code_to_doc }
use "./cordel/core/generate" { generate }

let kit = standard_kit()
let doc = code_to_doc(kit, "for i in 1..=3 \{ print(i) \}")
print(generate(kit, doc).code)
```

## Teclas

| Tecla | Qué hace |
|---|---|
| `/` | Añade un bloque escribiendo |
| Flechas | Recorren los bloques |
| `Enter` | Edita el bloque |
| `Alt` + flechas | Mueve el bloque arriba, abajo, adentro o afuera |
| `Ctrl` + `F` | Busca bloques |
| `Ctrl` + `D` | Duplica |
| `Ctrl` + `/` | Apaga un bloque sin eliminarlo |
| `N` | Escribe una nota en el bloque |
| `M` | Abre el menú del bloque |
| `?` | Muestra todas las teclas |
