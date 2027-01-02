<p align="center"><img src="docs/logo.svg" width="84" alt=""></p>
<h1 align="center">Cordel</h1>
<p align="center">A block editor that you put on your own website, written entirely in <a href="https://github.com/iagolirapasssos/velo-lang">VelloScript</a>.</p>
<p align="center"><a href="https://iagolirapasssos.github.io/cordel/studio.html"><b>Make a game in the Studio</b></a> · <a href="https://iagolirapasssos.github.io/cordel/install.html">Install it</a> · <a href="https://iagolirapasssos.github.io/cordel/programs.html">Studio for programs</a> · <a href="https://iagolirapasssos.github.io/cordel/maker.html">Block maker</a> · <a href="https://iagolirapasssos.github.io/cordel/docs.html">Guide</a> · <a href="https://iagolirapasssos.github.io/cordel/garden.html">Example site</a></p>

![Cordel Studio with a platform game: blocks on the left, the stage on the right](docs/studio-games.png)

Blocks are cards that hang on a string. They become native VelloScript code that runs beside them, and VelloScript code becomes blocks again.

VelloScript is the new name of Velo. The command is still `velo`, and programs end in `.velo` or `.vello`: projects, games and extensions made before keep working.

## Cordel Studio: games and stories

[The Studio](https://iagolirapasssos.github.io/cordel/studio.html) is a place to make games with blocks, and it is also written only in VelloScript: the stage, the drawing room, the sound room and every sound in the library.

- **A stage with actors and scenes.** Collisions by the painted points, copies of actors, messages, layers, transitions between scenes, 30 steps per second.
- **68 complete games** to open and change: a knight against a dragon, a climbing frog, a dance floor, platform, maze, snake, race, tic-tac-toe that thinks, a story with choices, a beat machine, ten games in 3D, games played with your hands and face, five with artificial intelligence that learns and more, in three languages.
- **Drawings that never blur.** Eleven tools, 125 ready actors with more than 500 drawings, 31 scenes, or your own pictures. Characters walk, jump, fly and attack, and one block plays the animation.
- **Songs and sounds.** 24 original songs that repeat without a gap, a mixer for each one, a button that invents new songs, and 75 effects. All of it is made with math when the game opens, so a song is as small as a paragraph. Record your own too.
- **A stage of any shape**: 4:3, 16:9, 9:16, 4:5 or square, always in view, big, small or minimized.
- **Menus** that you draw: 9 looks, 11 kinds of piece and ready sets, with blocks to start, pause, go on and close the game.
- **Artificial intelligence without internet**: a training room for pictures, drawings, sounds and texts, a camera that sees movement, sounds, gestures, a bot that talks, characters that learn by playing and brains that evolve. It is all VelloScript, in six libraries that also come with the language ([offline-ai](https://github.com/iagolirapasssos/velo-lang/tree/main/libs/offline-ai)).
- **45 extensions with more than 800 blocks**, all written in VelloScript:
  - for games: 2D maps, vehicles, actors that find the way, 2D robots, charts, gravity, camera, voice;
  - in 3D: worlds of blocks, characters, robots and an open city, each with its editor;
  - of the camera: hands, face, outlines and who is it;
  - boards and devices: Arduino, micro:bit, ESP32, LEGO SPIKE and EV3, Raspberry Pi, Makey Makey, Bluetooth and Internet of Things (MQTT);
  - internet and data: AI services with your own key, web requests, JSON, tables, encryption, App Inventor, sites and ads.
- **Your own extensions**: make them in the Block maker or in VelloScript. The [guide](https://iagolirapasssos.github.io/cordel/extensions.html) has a [complete example](examples/weather). An extension leaves without breaking the program that used it.
- **A gear in the block "if"** adds "else if" and "else", takes them away and changes their order. Your own blocks can have it too.
- **`Ctrl` + `F` finds blocks**, in this actor and in the others.
- **Real code.** Each actor is a VelloScript program, and changing the code changes the blocks.
- **Your game as an app**, built in the browser, without a server: a web page, a site that installs, Windows, Mac, Linux, Raspberry Pi, Android (.apk) and iPhone (.ipa, which you sign with your Apple account).

It also [installs on Windows, Mac, Linux and Raspberry Pi](https://iagolirapasssos.github.io/cordel/install.html) and works without internet. The [Studio guide](https://iagolirapasssos.github.io/cordel/studio-guide.html) shows how to use everything.

Projects stay in your browser. Save them to a file to keep them or to send them to someone.

## Put it on your page

```html
<div data-cordel style="height: 600px"></div>
<script type="module" src="https://iagolirapasssos.github.io/cordel/cordel.js"></script>
```

In a VelloScript project, copy the folder `src/cordel` and write:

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

- **Your own blocks.** One sentence describes a block. The [Block maker](https://iagolirapasssos.github.io/cordel/maker.html) builds it on the screen and gives you data, VelloScript or JavaScript.
- **Your own look.** Five skins, five themes, patterns, sizes, shapes, icons, pictures and fonts, for one block, one kind of block or all of them. A block can also draw itself.
- **Your own rules.** Choose the drawers, limit the number of blocks, add panels, buttons and fields, change what a new project starts with.
- **Code both ways.** The blocks you make are recognized in code too. What has no block stays as code, so any VelloScript program opens.
- **Other languages.** The same blocks can give code in any language you describe.
- **A faster way to work.** Add blocks by typing, pull one block or the whole string, wrap blocks in a loop, change one block into another, see problems before running, go step by step and watch the variables.
- **Safe programs.** They run in a frame that cannot reach your page.
- **For everyone.** Keyboard, phones, screen readers, high contrast, three languages.

## Work on Cordel

You need [Node.js](https://nodejs.org) 20 or newer and VelloScript 1.13.0 or newer:

```bash
npm install -g velo-lang
velo run build.velo          # builds the site and cordel.js into dist/
velo run tests/all.velo      # runs the tests
npx serve dist               # opens the site on your computer
```

To test in a real browser too: `npm install --no-save playwright && npx playwright install chromium`, then `velo run tests/all.velo browser`.

| Folder | What is there |
|---|---|
| `src/cordel/core` | Documents, kits, the code generator, the VelloScript reader, undo |
| `src/cordel/blocks` | The standard blocks, in 14 drawers |
| `src/cordel/langs` | VelloScript, and a quick way to describe other languages |
| `src/cordel/view` | Everything on the screen |
| `src/stage` | The stage where games run, and its blocks |
| `src/ai` | The six libraries of artificial intelligence, the same ones that come with VelloScript |
| `src/studio` | The Studio: actors, drawings, sounds, games, and `export` for the apps |
| `src/site`, `src/*.velo` | The pages of the site |
| `apps` | The empty programs that the Studio fills with a game, and the Studio for computers |
| `build.velo` | The build, in VelloScript |
| `docs` | The guides |

### How a game becomes an app without a server

GitHub Actions builds, once, an empty program for each system ([players.yml](.github/workflows/players.yml)), with `velo build --exe` for computers and VelloScript's `capacitor` library for phones. The site keeps them. In your browser, the Studio puts the game, the name, the icon and the signature inside a copy of that program. Nothing is compiled on your computer and nothing leaves it.

Cordel is a new project with its own code and design. It is not a version of Blockly and has no code from it.

## License

[Cordel License 1.0](LICENSE): free to use, change and sell, also in commercial work, keeping the notice. Your websites and blocks are yours. The icons are Google's Material Symbols (see [NOTICE.md](NOTICE.md)).

Made by Francisco Iago Lira Passos. [YouTube](https://www.youtube.com/@prof.iagolira)
