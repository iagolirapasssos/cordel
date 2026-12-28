# Studio guide

In Cordel Studio you make games and stories with blocks. Everything stays in your browser, and nothing is sent to a server.

## Your first game

1. Open the [Studio](studio.html). Tito the armadillo is already on the stage, with a few blocks.
2. Press **Play**. Press **Stop** when you want to change something.
3. Click a drawer on the left, for example **Move**, and drag a block to the canvas. Cards hang one below the other, like on a string.
4. Click the round **+** below the stage and choose somebody from the library. Each actor has its own blocks.
5. Give the project a name at the top. It is saved in this browser while you work.

The button **Examples** has 45 complete games. Open one, play it, and change the numbers to see what happens. It is the fastest way to learn.

## The stage

The middle of the stage is x 0, y 0. In the classic shape, x goes from -240 to 240 and y from -180 to 180.

- Drag an actor on the stage to change its place. Its place, size and direction are in the boxes below.
- Point at a card to **duplicate** or **delete** it, or click it with the right button. Drag a card over another to change the order.
- The round **+** brings an actor, **+ Scene** makes an empty scene, and the button below it brings a picture or one from the library. You can also drop pictures from your computer on the actors or on the scenes.
- Drag the bar below the stage to give more room to the stage or to the actors. Two clicks put it back.
- The eye shows or hides the actor when the game starts.
- **Every scene** says in which scenes the actor appears.
- Click a scene to see the blocks of the stage itself.
- The button with **4:3** changes the shape of the stage: 4:3, 16:9 (television), 9:16 (phone), 4:5 and square. The scenes and the actors go along.
- The three buttons beside it make the stage big, small or minimized, to leave more room for the blocks. Playing brings it back.

## Blocks that start things

A program needs a card with a round top to begin: when the game starts, when a key is pressed, when I am clicked, when a message arrives, when a scene opens, when I start as a copy, or when something becomes true. One actor can have many of them, and they all run at the same time.

- **Messages** let actors talk to each other: one sends, all that listen begin.
- **Copies** are for things that come in many: raindrops, shots, bricks.
- **Variables** can be for everybody or only for one actor, and each one can show on the stage as a label, a big number, a bar or a slider.
- **My blocks** are blocks that you invent, with their own inputs.

## Colors

Click the color of a block to choose another: the square has every shade, one bar has the hues and the other the opacity. There are ready colors, the last ones you used and, in some browsers, a button that takes a color from the screen.

You can also type. The four boxes are red, green, blue (0 to 255) and opacity (0 to 1), and the line below takes a code: `rgba(229, 72, 77, 0.5)`, `#e5484d` or a name like `tomato`.

A color can also come from a block. In **Looks** there are three: a color to keep in a variable, a color mixed from four numbers, and one part of a color.

## The gear: else if and else

The block **if** has a gear. Click it and a window opens with the parts of the block: the buttons below add **else if**, as many as you want, and **else**. Drag a line by its dots, or use the arrows, to change the order in which the conditions are checked. The X takes a part away, and the blocks that were in it stay on the canvas. "Else" is always the last one.

**look at**, which compares a value with several cases, **try** and records have a gear too. It is also in the menu of the block, with the right button.

## Find blocks

`Ctrl` + `F` (`Cmd` + `F` on a Mac) looks for blocks in the work area, not in the page. Write words of the block, a name or a value. `Enter` goes to the next one and `Shift` + `Enter` to the one before. The blocks found in other actors show below: click one to go there.

## Menus: start, pause and end

The drawer **Game and menus** decides how your game starts, waits and ends.

1. Open the tab **Menus** and choose a ready set, or begin with an empty screen. There are 9 looks and 11 kinds of piece: titles, buttons, pictures, sliders, switches, grids of levels and more. Drag the pieces to put them in place.
2. Say when each menu shows: before the game, when it pauses, when it ends, or only when a block opens it.
3. Each button does something by itself (start, go on, begin again, go to another menu, close the app), or calls your blocks with **when [button] is used in the menu**.

The blocks **start the game**, **pause**, **go on**, **end the game** and **close the app** work anywhere, also on an actor that you drew as a button. While the game waits, the actors, the clocks and the song wait too. A page cannot close the tab of a visitor, so on a website **close the app** goes back to the first menu. Apps for computers and Android really close. An iPhone does not let any app close itself.

The example **The knight and the dragon** has a start menu, pause, settings, help and two endings.

## Costumes and scenes

The second tab shows the **Costumes** of the actor, or the **Scenes** when a scene is chosen. At the left there is the list, with four ways to add: **Library**, **Paint**, **Upload** and **Photo** (from the camera). At the right there is the chosen one: change its name, or click on the picture to choose the center of rotation, the point that the actor turns around.

**Edit in the painter** opens the painter, which works point by point:

| Tool | What it does |
|---|---|
| Select (`S`) | Lifts a part of the drawing, so you can move, stretch, turn and copy it. With `Shift` you choose several loose pieces and line them up by the black points |
| Brush, eraser, line, rectangle, ellipse, fill, color picker (`B` `E` `L` `R` `O` `F` `I`) | Paint with any color, thickness and opacity |
| Text (`T`) | Texts with 44 fonts for games, border and shadow. They can be changed even after you close the painter |
| Mask | Hides parts of the drawing without erasing them |
| Contact area (`C`) | The part of the actor that counts as touching: the drawing, a box, a circle or a polygon |
| Image points (`P`) | Points with a name, like the tip of a cannon. The Move drawer has blocks that go to them |

`Ctrl` with the wheel brings the picture closer, and the space bar moves it. The fonts come from the internet the first time you use them.

**Edit the shapes** opens the drawing room, where everything is made of shapes and is never blurry. It has tools to draw by hand, lines, rectangles, circles, triangles, stars and text. Every shape can be moved, turned, stretched and painted again later. You can also put a picture from your computer. The little cross is the point around which the actor turns. Zoom goes up to 1600%: use the slider, `Ctrl` with the wheel or two fingers, and hold the space bar to move the drawing.

## Animations

Many actors of the library come with several drawings: the ones with a number in the corner move when you point at them. The costumes **walk 1**, **walk 2**, **walk 3** are the animation **walk**. The block **play the animation** (drawer **Looks**) shows them one after the other, and it can stay inside a loop. Give your own costumes names like these and they become an animation too.

## Sounds and music

In **Sounds** you can choose from 24 songs and 75 effects, record with the microphone, open a file, or invent an effect or a whole song. In an effect, drag over the wave to choose a part, then cut it or change it: faster, slower, echo, backwards, robot.

A song has a **mixer**: tempo, pitch, the volume and the instrument of each part, and even the notes. The button **Play it in the game** puts the blocks for you. The blocks of music are in the drawer **Sound**:

- **Play the music over and over**, or until the end. One song plays at a time, and the game goes on.
- Stop, pause and go on. Set the volume and the speed, or take the volume down little by little.
- **Beat of the music** says where the song is, for dancing and rhythm games. The example **Dance floor** uses it.

Turn on the extension **Music** to play your own notes, with 16 instruments and 13 drums in time with the beat.

## Extensions

The button at the end of the drawers opens the extensions. Search by name or by what they do, and click one to turn it on or off. If you turn off one that is in use, only its blocks leave: the strings close the gap, and there is a button to undo.

### For games

[[extensions more]]

**2D World** has a room of its own, with the button at the top of its drawer: choose a tile and paint. The map can be much bigger than the stage. Tiles can be ground, water, lava, springs or ladders, and things like coins and keys go over them. Any actor can also be ground: turn on **Barrier** in its box, and the others stop at it.

### 3D

[[extensions deep]]

The four have editors of their own: the world, the characters, the robots and the city. A character made or brought from a `.glb` file becomes an ordinary actor, so every block works with it. The stage can be tall, wide or square in 3D too. The game needs a device that draws in 3D, which is almost any phone or computer.

### Artificial intelligence

[[extensions ai]]

**Artificial intelligence that stays with you.** The AI extensions are written in VelloScript, in the libraries `learn`, `neural`, `vision`, `hearing`, `language` and `agents`, which also come with the VelloScript language. They run inside your browser. No picture, sound or text goes to the internet, and exported games work without it.

To train an AI:

1. Turn on the extension **Train an AI** and open the tab with the same name.
2. Choose pictures, drawings, sounds or texts, and give a name to each thing it must know.
3. Add examples. Ten different ones for each name are a good start. Change the light, the place and the size.
4. Press **Train**, watch the line go up, and try it right there.
5. Press **Use in blocks**.

These are small networks, made to learn in seconds. They know what you showed them and nothing else, so when they get it wrong, show more examples of that case.

The browser asks before it uses the camera or the microphone. They turn off when the game stops.

Five examples use AI: **Spell duel**, **Bip learns to talk**, **The robot finds the way**, **Birds that evolve** and **Bubbles with your hands**.

To play with **Hands**, **Face** or **Outlines**, use a place with light and stay between half a meter and two meters from the camera. **Who is it?** learns with a few pictures or a few words. It is a toy: it makes mistakes, and a picture can fool it.

### Boards and devices

[[extensions board]]

Turn on the extension, use the block **connect** and play. The browser shows the list of ports, and you choose. It works in Chrome, Edge and in the installed Studio, on computers. On Android, only the ones by Bluetooth (BLE).

| Board | What to do once |
|---|---|
| Arduino | In the Arduino IDE, open **File > Examples > Firmata > StandardFirmata** and upload it |
| micro:bit, ESP32, Pico | Put [MicroPython](https://micropython.org/download/) on the board. The game sends the rest by itself |
| LEGO SPIKE | Nothing. Close the LEGO app before |
| LEGO EV3 | Turn on Bluetooth in the EV3 and pair it with the computer |
| Raspberry Pi | Run [cordel-pi.velo](pi/cordel-pi.velo) on it, as below |
| Makey Makey | Nothing |
| HC-05, HC-06 | Pair with the computer, and upload a program of yours that reads the serial port |

Only one program can use a port at a time: close the serial monitor of the Arduino IDE.

**Raspberry Pi.** With [VelloScript](https://iagolirapasssos.github.io/velo-lang/) installed on it, run:

```text
velo run cordel-pi.velo network
```

It shows an address and a code. Put both in the block **connect to the Raspberry**. Without the word `network`, only games on the Raspberry itself connect. A page of the internet can only talk to the same computer: to control the Raspberry from another one, use the installed Studio or an exported game.

**Internet of Things.** Devices and games that listen to the same topic get what is published in it. The public server is open to everybody: choose a topic that nobody would guess, and never send passwords or personal data.

### Internet and data

[[extensions net]]

**AI of the internet** needs a key of your own from OpenAI, Google Gemini, Groq, Anthropic or another service that speaks the same way. The Studio asks for it the first time and keeps it only in this browser. It does not go inside the project, the exported game or the blocks. Whoever plays your game uses their own key. The service charges for the use, so see its prices first.

**Web requests** only reach services that let pages use them (CORS). **Secrets** locks texts for real, but a password written in the blocks can be read by anyone who opens the project.

**Ads** use what is already in the page of CrazyGames or Poki, or the app that shows the game. In the Studio they are pretend ads.

### App Inventor and Kodular

Export the game as a web page, put it in the app and show it in a **WebViewer**. What the game sends arrives in the event **WebViewStringChange**:

| The game sends | The app receives |
|---|---|
| A text | The text |
| An event with data | `{"kind":"event","name":"...","data":...}` |
| Vibrate, notify, open... | `{"kind":"act","act":"...","value":"..."}` |
| A question | `{"kind":"ask","id":1,"name":"...","data":...}` |

The app talks to the game with **WebViewer.RunJavaScript**, or by changing **WebViewString**:

```js
cordelApp("points", 10)
cordelApp.answer(1, "yes")
```

The first wakes up the block **when the app sends the event [points]**. The second answers the question with that number. By **WebViewString**, the same things are `{"name":"points","data":10}` and `{"answer":1,"value":"yes"}`.

### Your own extensions

You can open a pack of blocks made in the [Block maker](maker.html), or write one in VelloScript. The guide [Create extensions](extensions.html) shows how, with a complete example.

## See the code

The panel with `<>` shows the VelloScript program of the actor. Change the code and the blocks follow.

```velo
actor.on_flag(async fn(me) {
  await me.say_for("Hello!", 2)
  for _ in 0..10 {
    me.move(10)
    await me.wait(0.1)
  }
})
```

## Make an app

The button **Make an app** builds the game right in your browser:

| Kind | What you get |
|---|---|
| Web page | One HTML file that opens anywhere |
| Site that installs | A .zip for GitHub Pages or any host. Phones and computers can install it |
| Windows, Linux, Raspberry Pi, Mac | A .zip with the program. Unzip it and open |
| Android | An .apk signed with a key of your own |
| iPhone and iPad | An .ipa that you sign with your Apple account |

- The programs for computers open in a window of the browser that is already there (Edge, Chrome, Chromium or Brave). With another browser, the game opens in a tab.
- They do not have a paid signature, so the system warns the first time. On Windows, choose **More info** and **Run anyway**. On a Mac, open it once and then choose **Open Anyway** in **System Settings > Privacy & Security**.
- **Android:** save your key to a file. A new version of the app is only accepted with the same key. For Google Play you need an .aab, which the Studio does not make.
- **iPhone:** Apple does not let an app be installed without a signature. Sign it with Xcode or Sideloadly, or use **Site that installs**, which needs no signature.

## Keep and share

- Projects stay in **My projects**, in this browser. Cleaning the data of the browser deletes them.
- **Save to a file** makes a `.cordel` file. Send it to somebody, and they open it with **Open from a file**.
- In the menu of an actor you can save only that actor, to use it in another project.

## Install the Studio

The Studio also works without internet, as a program for Windows, Mac, Linux and Raspberry Pi. See [how to install it](install.html).
