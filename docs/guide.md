# Guide

Cordel is a block editor that you put on your own website. This guide goes from a two-line page to an editor with your own blocks, look and output language. Every program here is VelloScript; where your page is plain JavaScript, the same calls work with `Cordel` in place of `cordel`.

## Put it on a page

Any HTML page can have an editor. Copy these two lines:

```
<div data-cordel style="height: 600px"></div>
<script type="module" src="https://iagolirapasssos.github.io/cordel/cordel.js"></script>
```

The `div` can say how the editor should be:

| Attribute | What it does |
|---|---|
| `data-lang="pt"` | Language of the blocks: `en`, `pt` or `es` |
| `data-theme="night"` | `paper`, `night`, `woodcut`, `sea`, `contrast` or `auto` |
| `data-skin="solid"` | `paper`, `solid`, `outline`, `woodcut` or `glass` |
| `data-groups="start,talk,repeat"` | Only these drawers |
| `data-side="run,code"` | Panels at the side: `run`, `code`, `look`, `problems`, `history` |
| `data-code="#program"` | Starts with the VelloScript code inside another element |
| `data-pack="robot.json"` | Adds blocks made in the [Block maker](maker.html) |
| `data-shelf="false"` | Hides the shelf. `data-bar="false"` hides the bar |
| `data-readonly` | Shows blocks without letting anyone change them |

To host it yourself, build the project and copy these files to one folder: `cordel.js`, `velo-runtime.mjs`, `runner.html`, `runner.css`, `velo.js`, `velo-libs.json` and `velo-pq.mjs`.

## Use it from a program

In VelloScript, copy the folder `src/cordel` to your project:

```velo
use "./cordel/cordel" as cordel

let editor = cordel.mount("#app", {lang: "pt", theme: "auto"})
editor.on("change", fn(e) { print(editor.code()) })
```

In JavaScript, wait for the event `cordel:ready` and use `Cordel`:

```js
document.addEventListener("cordel:ready", () => {
  const editor = Cordel.mount("#app", { lang: "pt" });
  editor.on("change", () => console.log(editor.code()));
});
```

### Options of mount

| Option | What it does |
|---|---|
| `kit` | The blocks to offer. The default is the standard kit |
| `packs` | A list of packs to add to the kit |
| `lang`, `theme`, `skin` | As in the table above |
| `doc`, `code` | What to open: a saved project, or VelloScript code |
| `groups` | Ids of the drawers to show |
| `side`, `panels` | Panels to show, and panels of your own |
| `shelf`, `bar`, `map`, `zoom` | `false` hides each of them |
| `widths` | How wide each part starts, in pixels: `{rail: 170, drawer: 340, side: 480}`. People can drag the edges |
| `bar_items`, `menu` | Buttons and menu items of your own: `{label, icon, run: fn(editor)}` |
| `block_menu`, `canvas_menu` | More items for the menus of a block and of the canvas |
| `brand` | A name or an element at the start of the bar |
| `readonly` | Nothing can be changed |
| `max_blocks` | The most blocks a program can have |
| `drag` | `"stack"` moves a block and what hangs below it, `"one"` moves a single block |
| `grid` | Threads stop at multiples of this number |
| `undo` | How many steps to remember (200) |
| `starter` | The block that a new project starts with |
| `loose` | `true` also runs blocks that hang from nothing |
| `rtl` | `true` for languages written from right to left |
| `base`, `runner` | Where the files of Cordel are, when they are not beside `cordel.js` |

### What an editor can do

| Call | What it does |
|---|---|
| `editor.code()` | The program as VelloScript. `editor.code("arduino")` uses another language of the kit |
| `editor.save()` | The project, as plain data that fits in JSON |
| `editor.load(project)` | Opens a saved project |
| `editor.load_code(text)` | Turns VelloScript code into blocks |
| `editor.run()`, `editor.stop()`, `editor.step()` | Runs the program in a closed box |
| `editor.run({code: text})` | Runs other code in the same place |
| `editor.change("move", fn(doc) { ... })` | Changes the project in one step of undo |
| `editor.undo()`, `editor.redo()`, `editor.tidy()` | The same as in the menu |
| `editor.select(id, {show: true})` | Selects a block and brings it into view |
| `editor.set_theme(name)`, `editor.set_skin(name)`, `editor.set_lang(name)` | Changes the look or the language |
| `editor.refresh_kit()` | Draws everything again after the kit changed |
| `editor.toast(text)`, `editor.dialog(title, element, buttons)` | Messages in the style of the editor |
| `editor.on(event, f)` | Listens. It gives back a function that stops listening |
| `editor.destroy()` | Takes the editor out of the page |

The events are `change`, `select`, `run`, `finished`, `tell`, `panel`, `sheet`, `theme`, `lang`, `load`, `drag`, `widths` and `view`. A running program can talk to your page with `window.cordel_run?.tell(data)`, and your page hears it with `editor.on("tell", ...)`. That is how the [Robot garden](garden.html) knows that all the flowers were watered.

## Make a block

A block is described by one sentence:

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

| In the sentence | What it becomes |
|---|---|
| `(name)` | A socket: a place for a value, where people can also type |
| `[name]` | A field: a menu, a color, a switch |
| `<name>` | A place for more blocks |
| `(item*)` | A part that repeats, with plus and minus buttons |
| a new line | A new row in the block |

The [Block maker](maker.html) does all of this on the screen and gives you the result as data, VelloScript or JavaScript.

### Kinds of blocks

A block is a step unless you say something else. `gives: "number"` makes it a value. `role: "end"` makes it a last step, with nothing below it. `role: "start"` makes it the start of a string, like "when the program starts".

### Sockets and types

`type` says what a socket accepts: `number`, `text`, `bool`, `list`, `map`, `any`, or a list of them. The shape of the socket shows the type. Add your own with `kit.value_type("place", {color: "#0b7285", form: "pill"})`. The forms are `pill`, `note`, `cut`, `bracket` and `soft`.

### Fields

| Field | Settings |
|---|---|
| `text`, `long`, `code` | `value` |
| `number`, `slider`, `angle` | `value`, `min`, `max`, `step` |
| `choice` | `options`: a list of `[value, words]` |
| `name` | A variable. `suggest` gives the first name |
| `switch`, `color`, `date`, `key` | `value` |
| `grid` | A small picture made of squares |
| `picture` | An image from an address |

A field of your own is one function that gives back an element:

```velo
kit.field("stars", {draw: fn(f) {
  let b = dom.create("button", {type: "button"}, "*".repeat(f.value ?? 1))
  if f.live { b.addEventListener("click", () => f.set((f.value ?? 1) % 5 + 1)) }
  return b
}})
```

### Colors

A color part opens a picker with every shade, the opacity, ready colors, the four numbers and the code to type. It gives a text like `rgba(229, 72, 77, 1)`: red, green and blue from 0 to 255 and the opacity from 0 to 1. `#e5484d`, `#e5484d80`, `hsl(...)` and names like `tomato` can be typed too.

| Part | What it is |
|---|---|
| `{field: "color"}` | A field `[c]`, only to pick |
| `{type: "color"}` | A socket `(c)`: pick, or drop a block that gives a text |
| `{field: "color", format: "hex"}` | The same picker without opacity, and the code gets `#e5484d` |

### Parts that come and go

`clauses` are pieces that people can add to the block, like "else if":

```velo
kit.define("robot.try", {
  say: "try to reach (place) <do>",
  parts: {place: {type: "text"}},
  clauses: [{id: "fail", label: "if it fails", say: "if it fails <fail>"}],
  code: {velo: (b, g) => "if robot.reach({g.loose(b, "place")}) {g.block(b, "do")}" + ((b.clauses ?? []).length > 0 ? " else {g.block(b, "fail@0")}" : "")},
})
```

The code of a clause uses the name of the part with its place: `fail@0` is the `<fail>` of the first clause. Each clause can also have:

| Setting | What it does |
|---|---|
| `many: true` | It can be added more than once, like "else if" |
| `required: true` | It cannot be taken away |
| `parts` | Its own sockets and fields, like the `parts` of the block |

`start_clauses: ["fail"]` says which ones a new block already has.

With one simple clause, the block gets a plus button. With more than one, or with `many`, it gets a **gear**: a window where people add the parts, take them away and drag them to change the order. The parts stay in the order of the list, so "else" is always the last one. `editor.open_parts(id)` opens that window from your program.

## The code of a block

The simplest code is a sentence with `$names`:

- `$times` is the value in a socket, with parentheses when they are needed.
- `$~times` is the same value without extra parentheses, for places like the inside of a call.
- `$side` in a field is the value of the field, as it is.
- `$do` is the blocks inside, with braces around them.
- `$rest`, in a block that starts a string, is everything that hangs below it.

A value also says how strongly its code holds together, from 0 to 20, so parentheses appear only where they must: `code: ["$a + $b", 12]`. A call like `f(x)` is 18.

When the code needs a module, or helper code before the program, use a map:

```velo
code: {velo: {text: "await robot.go($~n)", uses: ["dom"], before: "let robot = Robot()"}}
```

Add `waits: true` to a block whose code has `await`. For anything else, the code can be a function that receives the block and the generator: `code: {velo: fn(b, g) { ... }}`.

### Back from code to blocks

A block with a sentence for its code is also recognized when code is turned into blocks. Type `robot.jump("left", 2)` and your block appears. Code that has no block of its own becomes a "VelloScript code" block, so nothing is lost.

```blocks
let total = 0
for n in 1..=5 {
  total += n * 2
}
print("The total is {total}")
```

### Other languages

The same blocks can give code in more than one language:

```velo
kit.language("arduino", cordel.simple_language({label: "Arduino", file: ".ino", comment: "//"}))
kit.define("led.on", {
  say: "turn the light on",
  code: {velo: "led.on()", arduino: "digitalWrite(13, HIGH);"},
})
print(editor.code("arduino"))
```

The standard blocks bring only VelloScript code. For another language, give them code with `kit.restyle("talk.say", {code: {arduino: "Serial.println($what);"}})`, or start from an empty kit with `cordel.new_kit("mine")`.

## Change how blocks look

The look of a block comes from its drawer, then from the block, then from what people choose in the Look panel. Each `look` can have:

| Setting | Values |
|---|---|
| `color`, `ink` | Any CSS color. `ink` is the color of the words |
| `icon` | The name of an icon, or one of yours |
| `skin` | `paper`, `solid`, `outline`, `woodcut`, `glass` |
| `size` | `small`, `normal`, `big` |
| `pattern` | `dots`, `stripes`, `grid`, `waves` |
| `radius` | Roundness of the corners, from 0 to 40 |
| `image` | A picture behind the block |
| `form` | The shape of a value block |
| `draw` | A function that draws the whole block |

Change a block that already exists with `kit.restyle`, a whole drawer with `kit.group`, and take one away with `kit.remove`:

```velo
kit.restyle("repeat.times", {look: {icon: "rocket_launch", skin: "solid"}, say: "do this (times) times <do>"})
kit.group("repeat", {color: "#7a3fd0"})
kit.remove("code.step")
```

With `draw` a block can be anything you can put on a page:

```velo
kit.define("music.note", {
  say: "play [pitch]", parts: {pitch: {field: "slider", value: 5, min: 1, max: 10}},
  look: {draw: fn(c) = dom.create("div", {class: "my-note"}, "Play ", c.part("pitch"))},
  code: "music.play($pitch)",
})
```

### Themes and icons

```velo
cordel.theme("mint", {bg: "#e9fff4", panel: "#ffffff", accent: "#0a7a4b"})
cordel.icon("robot_arm", "M200-120v-80h560v80H200Z")
let editor = cordel.mount("#app", {theme: "mint"})
```

A theme only needs the colors that are different from `paper`: `bg`, `dot`, `panel`, `card`, `ink`, `soft`, `line`, `accent`, `paper`, `shade`, and `dark: true` for a dark one. The rest of the editor is plain HTML and CSS, so your own style sheet can change anything else. Set the font with `.cd {--cd-font: "Your font"}`.

## Packs

A pack is a set of blocks written as plain data. It has no functions, so opening somebody's pack never runs their code in your page.

```js
{
  "name": "Robot",
  "groups": {"robot": {"label": "Robot", "icon": "smart_toy", "color": "#0b7285"}},
  "blocks": [
    {"id": "robot.go", "group": "robot", "say": "move (n) steps", "parts": {"n": {"type": "number", "value": 5}}, "code": "robot.go($~n)"}
  ]
}
```

Load it with `kit.load(pack)`, `mount(..., {packs: [pack]})` or `data-pack="robot.json"`.

## Running programs safely

Programs run inside `runner.html`, in a frame that cannot reach your page, its cookies or its storage. While a program runs, the editor lights up the block, shows the variables, and can slow it down, pause it or stop it. Blocks marked with "Pause here when running" stop the program when it gets to them.

A program can still show whatever its author wants inside its own frame. If people share projects on your site, tell them so.

## Work without a screen

The document, the generator and the reader work in the terminal too, to check exercises or convert files:

```velo
use "./cordel/kit" { standard_kit }
use "./cordel/core/to_blocks" { code_to_doc }
use "./cordel/core/generate" { generate }

let kit = standard_kit()
let doc = code_to_doc(kit, "for i in 1..=3 \{ print(i) \}")
print(generate(kit, doc).code)
```

## Keys

| Key | What it does |
|---|---|
| `/` | Add a block by typing |
| Arrows | Walk through the blocks |
| `Enter` | Edit the block |
| `Alt` + arrows | Move the block up, down, in or out |
| `Ctrl` + `F` | Find blocks |
| `Ctrl` + `D` | Duplicate |
| `Ctrl` + `/` | Turn a block off without deleting it |
| `N` | Write a note on the block |
| `M` | Open the menu of the block |
| `?` | Show every key |
