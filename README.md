# Pawthon 🐾

Pawthon is a standalone programming language for making 2D games and
interactive apps, with a little furry fandom flavor. Write `.paw` files in
an indentation-based syntax, style your UI in `.pawstyle` files, and share
your finished game as a Windows executable.

The interpreter is written in Go. The prebuilt Windows runtime and VS Code
extension need no Python installation or extra packages.

## Get started

| I want to… | What to use |
| --- | --- |
| **Make games in VS Code** | Download `pawthon-0.5.0.vsix`. In VS Code, choose **Extensions → … → Install from VSIX…** and select it. The extension includes the Windows x64 runtime. |
| **Use the terminal** | Download `pawthon.exe` and run `.\pawthon.exe --help` in PowerShell. |

Once the extension is installed, open the Command Palette and choose
**Pawthon: New Game**. Pick a folder, open the generated `main.paw`, and click
**▶**.

## Your first window

Save this as `hello.paw` and run it:

```python
from gui import window

screen = window("Hello, Pawthon!", 360, 180)
screen.background("#242038")
screen.text(24, 24, "Hello, everyfur!", "#ffffff", 24)
screen.show()
```

`gui` is built into Pawthon. You don't have to install a GUI toolkit or
download a separate module to use `from gui import window`.

## What you can build

- **Games:** keyboard and mouse input, sprite-sheet animation, draw layers,
  scrolling tilemaps, collisions, scenes, and branching dialogue with portraits.
- **Interfaces:** buttons, text inputs, sliders, checkboxes, and scrollable lists.
  Style them with `.pawstyle` files and use installed or local fonts.
- **Audio and saves:** mix WAV sound effects over looping music and save
  scores or settings as JSON.
- **Editor tools:** syntax highlighting, autocomplete, Go to Definition,
  breakpoints, project checks, and a test runner.

### Themed vocabulary

| Pawthon | What it does |
| --- | --- |
| `awoo(value)` | Prints a value, like `print(value)`. |
| `somefur(values)` | Checks whether at least one value is truthy, like `any(values)`. |
| `everyfur(values)` | Checks whether every value is truthy, like `all(values)`. |
| `value \|> function` | Passes a value into the next function in a pipeline. |

Pawthon supports local `.paw` imports and built-in modules such as `gui`,
`game`, `math`, and `sys`. It does not load Python packages such as Tkinter.

## Make your first game

Create `collect.paw` and paste in the code below. Move the orange circle with
the arrow keys, collect five pink tokens, and press **R** to play again.
Press **Esc** to close the window. Everything is drawn in code, so you don't
need to download images or other files.

```python
from gui import window
from game import clamp
from game import overlap
from game import random_int

screen = window("Pawprint Hunt", 440, 300)
screen.background("#242038")
player = {"x": 220, "y": 150, "score": 0}
token = {"x": 100, "y": 130}

def move_token():
    if player["x"] < screen.width / 2:
        token["x"] = random_int(240, 410)
    else:
        token["x"] = random_int(30, 200)
    token["y"] = random_int(70, 270)

def update(dt):
    if screen.key_pressed("escape"):
        screen.quit()
    if player["score"] == 5:
        if screen.key_pressed("r"):
            player["score"] = 0
            move_token()
        return

    speed = 180 * dt
    if screen.key_down("left"):
        player["x"] -= speed
    if screen.key_down("right"):
        player["x"] += speed
    if screen.key_down("up"):
        player["y"] -= speed
    if screen.key_down("down"):
        player["y"] += speed

    player["x"] = clamp(player["x"], 16, screen.width - 16)
    player["y"] = clamp(player["y"], 55, screen.height - 16)

    if overlap(player["x"] - 16, player["y"] - 16, 32, 32,
               token["x"] - 9, token["y"] - 9, 18, 18):
        player["score"] += 1
        move_token()

def draw():
    score = player["score"]
    screen.text(16, 16, f"Pawprints: {score}/5", "#ffffff", 24)
    screen.circle(player["x"], player["y"], 16, "#ff9b54")
    if score == 5:
        screen.text(16, 55, "You win! Press R to play again.", "#ffb9db")
    else:
        screen.circle(token["x"], token["y"], 9, "#ff9fcf")

screen.run(update, draw)
```

Run it with **▶** in VS Code or `.\pawthon.exe collect.paw` in PowerShell.
`player` and `token` are dictionaries that hold values between frames.
Each frame, Pawthon calls `update(dt)` to change those values and `draw()`
to display them. `dt` is elapsed time in seconds, capped at 0.1 seconds
after a stall. Multiplying by `dt` makes `180` mean pixels per second
instead of pixels per frame.

`screen.run(update, draw, fps)` targets 60 frames per second by default.
Draw everything you want to see each frame. Use `screen.run(None, draw)`
if you only need drawing and buttons.

## Input and buttons

| Method | What it gives you |
| --- | --- |
| `screen.key_down(key)` | Whether a key is held. Use it for continuous movement. |
| `screen.key_pressed(key)` / `screen.key_released(key)` | Whether a key changed state this frame. Use it for jump, pause, or restart. |
| `screen.mouse_x()` / `screen.mouse_y()` | Pointer position in window pixels. |
| `screen.mouse_inside()` | Whether the pointer is over the drawing area. |
| `screen.mouse_down(button)`, `screen.mouse_pressed(button)`, `screen.mouse_released(button)` | Pointer button state. Pass `"left"`, `"right"`, or `"middle"`; the default is `"left"`. |
| `screen.mouse_wheel()` | Scroll change this frame; positive means up. |
| `screen.text_input()` | Printable text typed this frame, including Unicode. |
| `screen.quit()` | Closes the interactive window. |

Key names include letters, digits, the four arrow keys (`"left"`, `"right"`,
`"up"`, `"down"`), `"space"`, `"enter"`, `"escape"`, `"shift"`, `"ctrl"`,
`"alt"`, `"tab"`, `"backspace"`, and `"f1"`–`"f12"`.

Draw a button with `screen.button(x, y, width, height, label, action)`.
Pass the callback as `action`, without `()`. Pawthon calls it when the
player presses the left mouse button over the button. If buttons overlap,
the highest draw layer gets the click; within one layer the last drawn
button gets it.

## Sprites, animation, and layers

Put image files next to your `.paw` file or in a subfolder. Load them once,
before starting the game loop. This snippet expects a sprite sheet at
`art/player.png` with two 32×32 frames side by side:

```python
from gui import image
from game import animation

sheet = image("art/player.png")
idle = sheet.crop(0, 0, 32, 32)
step = sheet.crop(32, 0, 32, 32)
walk_right = animation([idle, step], 0.12)
walk_left = animation([idle.flip_x(), step.flip_x()], 0.12)

# Inside draw(), using elapsed time you track in update():
screen.layer(1)
screen.image(walk_right.frame(elapsed), player["x"], player["y"], 64, 64)
```

Images support PNG with transparency, JPEG, and the first frame of a GIF.
Read `.width` and `.height` for an image's original dimensions. Omit the
width and height in `screen.image()` to draw at that size. An animation
loops by default; pass `False` as the third argument to hold its last
frame after one playthrough. `.duration` gives its duration in seconds.

Lower layers draw first, and equal layers draw in call order. Use a high
layer for score text or menus. The layer and camera both reset at the start
of `draw()`.

## Tilemaps, collisions, and a camera

```python
from game import tilemap

room = tilemap(["######", "#....#", "#.##.#", "#....#", "######"], 32)
room.tile("#", "#6e548e", True)
```

Each character is one tile. The second argument to `tilemap()` is the tile
size in pixels. `#` is solid by default; other characters start empty.
Use `room.tile(symbol, color_or_image, solid)` to give a tile a color, an
image, or `None` for an invisible tile. `room.width` and `room.height` are
in world pixels.

Before moving, call `room.collides(x, y, width, height)` with the
character's proposed hitbox. It checks walls and map edges. Test horizontal
and vertical movement separately to let characters slide along walls.
For objects outside a tilemap, `overlap(x1, y1, w1, h1, x2, y2, w2, h2)`
checks two rectangular hitboxes. Touching edges alone do not count.

In `draw()`, set `screen.camera(left, top)` before calling
`screen.tiles(room)` or drawing world objects. This changes what you see
without moving the world. Call `screen.camera(0, 0)` before drawing fixed
score text. Buttons and layout controls already use screen coordinates.

## Menus and dialogue

A scene groups a screen's logic and drawing. Register your callbacks with
`route.add(name, update, draw)` and switch with `route.go(name)`:

```python
from game import scenes

route = scenes()
route.add("menu", None, draw_menu)
route.add("level", update_level, draw_level)
screen.run(route.update, route.draw)
```

Here `draw_menu`, `update_level`, and `draw_level` are functions you define.
The first scene added is active immediately. For example, a Start button
can call a function that runs `route.go("level")`. Read `route.current` to
see the active scene.

Dialogue uses named pages. Each page can have `speaker`, `text`, an
optional `portrait` image, and either a `next` page or `choices`:

```python
from game import dialogue

chat = dialogue({
    "hello": {
        "speaker": "Juniper",
        "text": "Want to go exploring?",
        "choices": [["Let's go", "trail"], ["Maybe later", None]],
    },
    "trail": {"speaker": "Juniper", "text": "Follow me!"},
}, "hello")
```

Call `screen.dialogue(chat, x, y, width, height)` inside `draw()` to show
the conversation and its choice buttons. `None` ends a branch.
Read `chat.current` or `chat.done` to react, and call `chat.reset()` to
start the conversation over.

## Text fields, sliders, and styles

Create a column inside `draw()`. Each `row(height)` gives you the next
control area. Keep the returned values in your own dictionary:

```python
def draw_options():
    ui = screen.column(24, 24, 280)
    ui.row(24).label("Player name")
    options["name"] = ui.row(36).text_field("name", options["name"])
    options["music"] = ui.row(36).checkbox("music", options["music"], "Music")
    options["volume"] = ui.row(32).slider("volume", options["volume"], 0, 1)
    options["color"] = ui.row(72).list_box("color", ["Pink", "Blue", "Lilac"], options["color"])
    ui.row(42).button("Back", open_menu)
```

Give each control a unique ID on the current screen. List boxes return a
zero-based selection (`-1` means none). Use **Tab** and **Shift+Tab** to
move focus, **Enter** or **Space** to activate buttons and checkboxes, and
the arrow keys to adjust sliders and lists. `screen.region(x, y, width,
height)` puts the same controls at an explicit position.

Put your colors and fonts in `theme.pawstyle`:

```css
window { background: #242038; }
text { color: #ffffff; font-family: "Segoe UI"; font-size: 18px; }
text.heading { font-size: 28px; font-weight: bold; }
rect.button { fill: #6a4c93; }
rect.button-hover { fill: #825bb1; }
```

Load it with `screen.style("theme.pawstyle")` before calling `run()`.
Use `screen.text(20, 20, "Options", style="heading")` to select a named
style. To load a local `.ttf` or `.otf`, add an `@font-face` rule with
`font-family: "Actual Font Family";` and `src: "fonts/file.ttf";`.

## Audio and saved progress

Import `play_sound`, `play_music`, `stop_sound`, and `stop_music` from
`gui`. Use `play_sound("audio/collect.wav")` when the player collects
something and `play_music("audio/theme.wav", 0.35)` to loop a music track.
Effects can overlap the music and each other. Optional volume is between
`0` and `1`. Use 8- or 16-bit mono or stereo PCM WAV files.

Images, audio, and styles load relative to the script that calls them.
Save files use the working directory:

```python
from game import load_json
from game import save_json

scores = load_json("scores.json", {"best": 0})
scores["best"] = 5
save_json("scores.json", scores)
```

`load_json` returns the fallback only if the file is missing. JSON saves
support numbers, text, booleans, lists, and string-keyed dictionaries.

## Share a game

Open the game's entry `.paw` file and choose **Pawthon: Export Game for
Windows** from the VS Code Command Palette. From the terminal:

```powershell
.\pawthon.exe --export my_game/main.paw MyGame.exe
```

The export bundles the runtime and assets from the entry file's folder
and its subfolders: `.paw`, `.pawstyle`, `.ps`, PNG, JPEG, GIF, WAV, TTF,
OTF, JSON, and TXT files. Keep your entry file at the root of your project
and your assets inside it. Use `load_json(asset_path("data/level.json"))`
with `asset_path` imported from `game` to read bundled JSON. Saved player
progress stays separate from the `.exe`.

Share `MyGame.exe` with players; they can launch it on Windows x64 without
Pawthon or VS Code. Export won't overwrite an existing executable.

## Build from source

You need Go 1.23 or newer to build the interpreter. From the repository root:

```powershell
go build -o bin/pawthon.exe .
go test ./...
```

For development in VS Code, run `code --extensionDevelopmentPath .`. To
build the Windows x64 extension package, install Node.js and run:

```powershell
npx @vscode/vsce package --target win32-x64 --no-dependencies --allow-missing-repository --skip-license --no-rewrite-relative-links
```

On Linux or macOS, build the command-line interpreter with
`go build -o bin/pawthon .`. Interactive windows, WAV playback, and game
export currently use the Windows build.
