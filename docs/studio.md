# Studio guide

In Cordel Studio you make games and stories with blocks. Everything stays in your browser, and nothing is sent to a server.

## Your first game

1. Open the [Studio](studio.html). Tito the armadillo is already on the stage, with a few blocks.
2. Press **Play**. Press **Stop** when you want to change something.
3. Click a drawer on the left, for example **Move**, and drag a block to the canvas. Cards hang one below the other, like on a string.
4. Click **Add an actor** and choose somebody from the library. Each actor has its own blocks.
5. Give the project a name at the top. It is saved in this browser while you work.

The button **Examples** has 37 complete games. Open one, play it, and change the numbers to see what happens. It is the fastest way to learn.

## The stage

The middle of the stage is x 0, y 0. In the classic shape, x goes from -240 to 240 and y from -180 to 180. In the menu you can choose a wide, a phone or a square stage.

- Drag an actor on the stage to change its place. Its place, size and direction are in the boxes below.
- The eye shows or hides the actor when the game starts.
- **Every scene** says in which scenes the actor appears.
- Click a scene to see the blocks of the stage itself.

## Blocks that start things

A program needs a card with a round top to begin: when the game starts, when a key is pressed, when I am clicked, when a message arrives, when a scene opens, when I start as a copy, or when something becomes true. One actor can have many of them, and they all run at the same time.

- **Messages** let actors talk to each other: one sends, all that listen begin.
- **Copies** are for things that come in many: raindrops, shots, bricks.
- **Variables** can be for everybody or only for one actor, and each one can show on the stage as a label, a big number, a bar or a slider.
- **My blocks** are blocks that you invent, with their own inputs.

## Drawings

Each actor has costumes, and each scene is a drawing. In **Drawings** there are tools to draw by hand, lines, rectangles, circles, triangles, stars and text. Every shape can be moved, turned, stretched and painted again later. You can also put a picture from your computer. The little cross is the point around which the actor turns.

## Sounds and music

In **Sounds** you can choose from the library, record with the microphone, open a file or invent an effect. Drag over the wave to choose a part, then cut it or change it: faster, slower, echo, backwards, robot.

Turn on the extension **Music** to play 16 instruments and 13 drums in time with the beat.

## Extensions

The button at the end of the drawers turns extensions on and off:

| Extension | What it gives |
|---|---|
| Pen | Actors draw a line where they go and stamp copies of themselves |
| Music | Notes, drums and whole tunes |
| Gravity | Fall, jump, solid ground, walls and bouncing |
| Camera | Worlds bigger than the screen, zoom and shaking |
| Voice and phone | Speaks out loud, listens to how loud the room is, vibrates |
| Memory | Keeps records for the next time somebody plays |
| Learn from examples | A small classifier: show examples and ask what something is like |

You can also load a pack of blocks made in the [Block maker](maker.html).

## See the code

The panel with `<>` shows the Velo program of the actor. Change the code and the blocks follow.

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
