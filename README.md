<p align="center"><img src="docs/logo.svg" width="84" alt=""></p>
<h1 align="center">Cordel</h1>
<p align="center">A block editor that you put on your own website, written entirely in <a href="https://github.com/iagolirapasssos/velo-lang">Velo</a>.</p>
<p align="center"><a href="https://iagolirapasssos.github.io/cordel/studio.html"><b>Try the Studio</b></a> · <a href="https://iagolirapasssos.github.io/cordel/maker.html">Block maker</a> · <a href="https://iagolirapasssos.github.io/cordel/docs.html">Guide</a> · <a href="https://iagolirapasssos.github.io/cordel/garden.html">Example site</a></p>

![Cordel Studio with a guessing game made of blocks, beside its result](docs/studio.png)

Blocks are cards that hang on a string. They become native Velo code that runs beside them, and Velo code becomes blocks again.

## Put it on your page

```html
<div data-cordel style="height: 600px"></div>
<script type="module" src="https://iagolirapasssos.github.io/cordel/cordel.js"></script>
```

In a Velo project, copy the folder `src/cordel` and write:

```velo
use "./cordel/cordel" as cordel

let kit = cordel.kit()
kit.define("robot.jump", {
  group: "robot",
  say: "jump (times) times to the [side]",
  parts: {
    times: {type: "number", value: 3},
    side: {field: "choice", value: "left", options: [["left", "left"], ["right", "right"]]},
  },
  look: {icon: "bolt", color: "#0b7285"},
  code: "robot.jump(\"$side\", $~times)",
})

let editor = cordel.mount("#app", {kit: kit, lang: "pt", theme: "auto"})
editor.on("change", fn(e) { print(editor.code()) })
```

The [guide](https://iagolirapasssos.github.io/cordel/docs.html) explains everything, in English, Portuguese and Spanish.

## What you can do with it

- **Your own blocks.** One sentence describes a block. The [Block maker](https://iagolirapasssos.github.io/cordel/maker.html) builds it on the screen and gives you data, Velo or JavaScript.
- **Your own look.** Five skins, five themes, patterns, sizes, shapes, icons, pictures and fonts, for one block, one kind of block or all of them. A block can also draw itself.
- **Your own rules.** Choose the drawers, limit the number of blocks, add panels, buttons and fields, change what a new project starts with.
- **Code both ways.** The blocks you make are recognized in code too. What has no block stays as code, so any Velo program opens.
- **Other languages.** The same blocks can give code in any language you describe.
- **A faster way to work.** Add blocks by typing, pull one block or the whole string, wrap blocks in a loop, change one block into another, see problems before running, go step by step and watch the variables.
- **Safe programs.** They run in a frame that cannot reach your page.
- **For everyone.** Keyboard, phones, screen readers, high contrast, three languages.

## Work on Cordel

You need [Node.js](https://nodejs.org) 18 or newer and Velo 1.4.7 or newer:

```bash
npm install -g velo-lang
velo run build.velo          # builds the site and cordel.js into dist/
velo run tests/all.velo      # runs the tests
npx serve dist               # opens the site on your computer
```

To test in a real browser too: `npm install --no-save playwright && npx playwright install chromium`, then `velo run tests/all.velo browser`.

| Folder | What is there |
|---|---|
| `src/cordel/core` | Documents, kits, the code generator, the Velo reader, undo |
| `src/cordel/blocks` | The standard blocks, in 14 drawers |
| `src/cordel/langs` | Velo, and a quick way to describe other languages |
| `src/cordel/view` | Everything on the screen |
| `src/site`, `src/*.velo` | The pages of the site |
| `build.velo` | The build, in Velo |
| `docs` | The guide |

Cordel is a new project with its own code and design. It is not a version of Blockly and has no code from it.

## License

[Cordel License 1.0](LICENSE): free to use, change and sell, also in commercial work, keeping the notice. Your websites and blocks are yours. The icons are Google's Material Symbols (see [NOTICE.md](NOTICE.md)).

Made by Francisco Iago Lira Passos. [YouTube](https://www.youtube.com/@prof.iagolira)
