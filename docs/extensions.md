# Create extensions

An extension is a new drawer of blocks for the [Studio](studio.html). It travels inside your project, works in the games that you export, and turns into VelloScript code and back like the blocks that come with the Studio.

There are two ways to make one:

| Way | When to choose it |
|---|---|
| [Block maker](maker.html) | A few blocks, made on the screen, that put together what the Studio already does |
| Files in VelloScript | Blocks that need code of their own: drawings, rules, something that happens all the time |

Both give the same thing: a small `.json` file, called a pack.

## The shortest extension

Open the [Block maker](maker.html), press **New block** and fill in:

| Field | What to write |
|---|---|
| The sentence | `jump (high) steps and come back` |
| What it is | A step |
| Part `high` | Accepts number, starts with 60 |
| The VelloScript code | `await hop(me, $~high)` |
| Code that must come before | The function below |

```velo
async fn hop(me, high) {
  let floor_ = me.y
  me.y = floor_ + high
  await me.wait(0.3)
  me.y = floor_
}
```

Press **Download**. In the Studio, open the extensions, go to **Made by you** and choose the file. The block is there.

The test area of the Block maker has no stage. Blocks that use `me` only work after you take them to the Studio.

## A complete example: the weather

The extension **Weather** makes rain, snow and leaves fall over the scene, with wind. It has one block of each kind:

| Block | What it shows how to do |
|---|---|
| weather: [rain] with strength (60) | A step, with a menu and a number |
| wind (80) | A step that changes a value |
| is the weather [rain]? | A yes or no |
| strength of the weather | A number |
| with [snow] during (3) seconds | A block with more blocks inside, which waits |
| when the weather becomes [rain] | A block that starts a string |

To see it work, open the extensions in the Studio and press **Try the complete example**.

The files are in [examples/weather](https://github.com/iagolirapasssos/cordel/tree/main/examples/weather): [weather.velo](extensions/weather.velo) is the part that works in the game, [make.velo](extensions/make.velo) describes the blocks, and [weather.json](extensions/weather.json) is the pack that comes out.

### 1. The part that works in the game

This is ordinary VelloScript. A class keeps the drops, moves them and draws them:

[[file examples/weather/weather.velo]]

The important line is `game.extra("weather", () => Weather(game))`. It gives the object to the game under a name. The first actor that asks for it creates it, and the others receive the same one. From then on the game itself calls these functions, if they exist:

| Function | When it is called |
|---|---|
| `step(dt)` | Before each picture. `dt` is the time that passed, in seconds. It stops when the game is paused |
| `back(c, scale, cam)` | Before the actors are drawn: it stays behind them and follows the camera |
| `front(c, scale, cam)` | After the actors: it stays in front of them and follows the camera |
| `screen(c, scale)` | After everything, without following the camera: good for rain, panels and scores |

The game saves battery: it only draws again when something changed. When your drawing moves, write `game.dirty = true` in `step`.

`c` is the [2D canvas of the browser](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D). The point 0, 0 is the middle of the stage. In the canvas, `y` grows downwards. In the blocks, it grows upwards.

### 2. The blocks

Each block is one sentence, its parts and the code that it writes:

[[file examples/weather/make.velo]]

| In the sentence | What it becomes |
|---|---|
| `(name)` | A place for a value, where people can also type |
| `[name]` | A menu, a color, a switch, a text |
| `<name>` | A place for more blocks |

| In the code | What goes there |
|---|---|
| `$name` | The part. A value goes with parentheses when it needs them |
| `$~name` | The same, without parentheses: use it when the value stands alone, as between commas |
| `$do` | The blocks inside `<do>`, with the braces |
| `$rest` | In a block that starts a string, everything that hangs below it |

The code can have three things more: `before` is what must come before the program, `uses` are the VelloScript modules that it needs, and `text` is the code of the block. The `before` goes in only once, even with twenty blocks that ask for it.

The guide for developers explains [every kind of part and look](docs.html#en-make-a-block).

### 3. Make the pack and open it

With [VelloScript](https://iagolirapasssos.github.io/velo-lang/) installed, inside the folder of Cordel:

```text
velo run examples/weather/make.velo
```

In the Studio, open the extensions and choose the file in **Made by you**. Changed something? Make it again and open it again: a pack with the same `name` takes the place of the old one.

You can also write the `.json` by hand. VelloScript only makes it easier to join the files.

## Blocks that start a string

Use this form, and the block also comes back from the code:

```velo
{id: "weather.when", role: "start", say: "when the weather becomes [kind]",
  code: {velo: {text: "actor.on(\"weather:$kind\", async fn(me) $rest)"}}}
```

When it happens, tell the game:

```velo
game.tell(nil, "weather:rain")
```

The first value is who must know: `nil` is every actor. Put the name of your extension before the colon, so it does not mix with other extensions.

## Things that take time

A block that waits starts with `await`, and its function is `async`. Inside a loop, call `await me.tick()` in each round. It gives the turn to the other actors and lets the red button stop your code. A loop without it freezes the game.

| Call | What it does |
|---|---|
| `await me.wait(secs)` | Waits without stopping the others |
| `await me.tick()` | The end of one round of a loop |
| `me.now()` | The time of the game, in seconds. It stands still while the game is paused |

## What your code can use

| Name | What it is |
|---|---|
| `me.x`, `me.y`, `me.dir`, `me.size` | The place, the direction and the size of the actor, to read and to change |
| `me.say(text)`, `me.wear(costume)`, `me.play(sound)` | What the blocks do. Open the code of any program to see the others |
| `me.touching("edge")`, `me.key("space")` | Questions about the stage and the keys |
| `me.data.lives`, `game.data.score` | The variables of the actor, and those of everyone |
| `me.keep(name, value)`, `me.kept(name)` | Values for the next time somebody plays |
| `game.w`, `game.h` | The size of the stage: 480 and 360, or another one if the project is 16:9, 9:16 or 4:5 |
| `game.mouse` | `x`, `y` and `down` |
| `game.actors` | Everyone on the stage, copies included |
| `game.tell(nil, "name:what")` | Wakes up the blocks that start a string |

The code runs inside the closed box of the game. It cannot read the project of the Studio, other pages, passwords or files.

## Before you share it

1. Write the sentences in the languages that you know: `say: {en: "...", pt: "...", es: "..."}`. The same goes for menus, for the drawer and for `tip`.
2. Test on the four shapes of the stage. Use `game.w` and `game.h` instead of fixed numbers.
3. Press the flag twice in a row, pause, and stop in the middle. Everything has to start again clean.
4. Open the code of the actor, change something and go back to the blocks. They must be the same.
5. Export a game and play it.

Send the `.json` to whoever you want. Whoever opens a project that uses your extension does not need the file, because it goes inside the project. If somebody takes the extension away, only its blocks leave: the strings close the gap and there is a button to undo.

Only open packs from people you trust: a pack is a program, and it runs when the game runs.

## An extension that comes with the Studio

To send an extension to the project itself, instead of a pack you write it with the others in `src/stage`. The files `kit_flat.velo` (blocks) and `flat/` (the part of the game) are a good model.

1. The blocks, in a file `kit_something.velo`, with the helpers of `kit_tools.velo`: `at` opens the drawer, `go` makes a step, `get` a value and `when` a start. The three languages go in the same text, separated by `|`.
2. In `kit.velo`, one line in `EXTENSIONS` with the name, the icon and the color, and the call of your blocks at the end.
3. The part of the game, in a class made by `game.extra`. In `me.velo`, one name in `TALKS` gives you `me.something`.
4. For blocks that start a string, one line in the list of events of your file, joined in `reader.velo`.
5. `velo run tests/all.velo` checks that every block comes back from its code.
