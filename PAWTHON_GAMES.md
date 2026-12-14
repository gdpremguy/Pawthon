# Make games with Pawthon

Run [Paw Quest](examples/paw_quest.paw) to see a playable example. Type a
fursona name, click **Start game**, and move with **WASD** or the arrow keys.
Collect 12 pawprints before time runs out and dodge the moths. **P** pauses
or resumes the game; **Esc** closes it.

To make your own copy, choose **Pawthon: New Game** in VS Code or run this
from the Pawthon folder:

```powershell
.\bin\pawthon.exe --init-game my_game
.\bin\pawthon.exe my_game/main.paw
```

The starter creates `main.paw` and `paw_quest.pawstyle`. You can change the
rules in the `.paw` file and the palette and fonts in the stylesheet.
Interactive windows and sound currently run on Windows.

For a larger example, open [Moonlight Trail](examples/moonlight_trail/main.paw).
Its menu has editable controls, its map scrolls as you walk, and talking to
Juniper gives you a choice. Its sprite sheet, sound files, and stylesheet
live in the same folder so you can also try exporting it.

## Your first game loop

Save this as `move.paw` and run it with the **▶** button:

```python
from gui import window
from game import clamp

screen = window("Move the fox", 440, 220)
screen.background("#221932")
fox = {"x": 220}

def update(dt):
    if screen.key_down("left"):
        fox["x"] -= 180 * dt
    if screen.key_down("right"):
        fox["x"] += 180 * dt
    fox["x"] = clamp(fox["x"], 20, screen.width - 20)
    if screen.key_pressed("escape"):
        screen.quit()

def draw():
    screen.circle(fox["x"], 125, 18, "#ff9b54")
    screen.text(20, 20, "Move with the arrow keys.", "#ffffff")

screen.run(update, draw)
```

`screen.run(update, draw, fps)` calls `update(dt)` and then `draw()` each
frame. `dt` is elapsed time in seconds, capped at 0.1 after a stall.
Multiply it by a speed in pixels per second so movement follows time
rather than frame count. The default target is 60 FPS.
Pawthon rebuilds the drawing each frame, so draw every
object you want visible in `draw()`. Keep changing state in `update()`.
Use `screen.run(None, draw)` for a screen that only needs drawing and
buttons. `screen.show()` still works for static drawings.

Use a dictionary or a class instance for shared state. The sample moves
`fox["x"]`; Paw Quest puts its state and callbacks in a `PawQuest` class.

## Input and buttons

| Method | What it gives you |
| --- | --- |
| `screen.key_down(key)` | Whether a key is held. |
| `screen.key_pressed(key)` / `key_released(key)` | Whether the key changed state this frame. Holding a key does not repeat `key_pressed`. |
| `screen.mouse_x()` / `mouse_y()` | Pointer position in window pixels. |
| `screen.mouse_inside()` | Whether the pointer is over the drawing area. |
| `screen.mouse_down(button)` / `mouse_pressed(button)` / `mouse_released(button)` | Pointer button state. Use `"left"`, `"right"`, or `"middle"`; the default is `"left"`. |
| `screen.mouse_wheel()` | Scroll change this frame; positive means up. |
| `screen.text_input()` | Printable text typed this frame, including Unicode. Use `key_pressed("backspace")` to handle deletion yourself. |
| `screen.quit()` | Close the current interactive window. |

Supported key names include letters, digits, `left`, `right`, `up`, `down`,
`space`, `enter`, `escape`, `shift`, `ctrl`, `alt`, `tab`, `backspace`, and
`f1`–`f12`. Use `key_pressed()` for actions like pausing or jumping, and
`key_down()` for continuous movement.

To make a button, call `screen.button(x, y, width, height, label, action)`
inside `draw()`. Pass the function itself, without `()`. Pawthon calls it
when the user presses the left mouse button over it. If buttons overlap,
the one on the highest draw layer receives the click. On the same layer,
the last one drawn receives it.

```python
from gui import window

screen = window("Buttons", 320, 180)
state = {"count": 0}

def collect():
    state["count"] += 1

def draw():
    screen.text(24, 24, f"Pawprints: {state['count']}", "#242038")
    screen.button(24, 78, 150, 44, "Collect", collect)

screen.run(None, draw)
```

Use `.pawstyle` selectors `rect.button`, `rect.button-hover`, and
`text.button` to customize buttons. Load styles with local fonts before
calling `run()`.

## Sprites and sound

Put your assets next to the script or in a folder beside it. Load images
once before the game loop. Then draw them in each frame:

```python
from gui import image

sheet = image("art/fox.png")
idle = sheet.crop(0, 0, 32, 32)
walk = sheet.crop(32, 0, 32, 32)

def draw():
    screen.image(idle, 40, 70, 64, 64)
```

This example expects a PNG at least 64×32. Images support PNG with
transparency, JPEG, and the first frame of a GIF. Read `sheet.width` or
`sheet.height` to get the original size. Omit the last two arguments to
`screen.image()` to draw at that image's original size. To animate a
sprite, keep the cropped frames in a list and choose one based on the
time accumulated from `dt`.

You can also draw a filled triangle with
`screen.triangle(x1, y1, x2, y2, x3, y3, color)`. Paw Quest draws its fox
out of triangles and circles, so it runs without artwork files.

`from gui import play_sound` gives you `play_sound("audio/collect.wav")`.
Call it when something happens, such as collecting an item. Sound effects
can overlap. Use `play_music("audio/theme.wav", 0.35)` from `gui` for a
separate looping music track. Both play functions accept an optional volume
from `0` to `1`. `stop_sound()` stops effects; `stop_music()` stops music.
Use mono or stereo PCM WAV files with 8- or 16-bit samples. Image, sound,
and stylesheet paths are relative to the `.paw` file that loads them.

## Collisions and saved scores

Import these from `game`:

| Function | What it does |
| --- | --- |
| `overlap(x, y, w, h, other_x, other_y, other_w, other_h)` | Checks whether two rectangles overlap. Touching edges alone does not count. |
| `clamp(value, low, high)` | Keeps a value within a range. |
| `distance(x1, y1, x2, y2)` | Returns the distance between two points. |
| `random_int(low, high)` | Picks an integer including both endpoints. |
| `save_json(path, value)` | Saves numbers, text, booleans, lists, or string-keyed dictionaries. |
| `load_json(path, fallback)` | Loads a save, or returns the optional fallback when the file is missing. |

For example, `load_json("scores.json", {"best": 0})` makes a default
scoreboard on the first run. At the end of a round, call
`save_json("scores.json", scores)` once. Save paths are relative to the
working directory. Use `assert` and `--test` for game rules that don't
need a window, such as collisions or scoring.

## Animation and draw order

Make an animation once, then pass elapsed time to it when drawing:

```python
from game import animation

right = animation([idle, walk], 0.12)
left = animation([idle.flip_x(), walk.flip_x()], 0.12)

# Inside draw:
screen.layer(-1)
screen.rect(0, 0, screen.width, screen.height, "#241c38")
screen.layer(0)
screen.image(left.frame(elapsed), player_x, player_y, 64, 64)
screen.layer(10)
screen.text(16, 16, "Pawprints: 3", "#ffffff")
```

Advance `elapsed` by `dt` in your update callback. Pass `False` as the
third argument to `animation()` to play once and hold the last frame.
`right.duration` gives its duration in seconds. Layers draw from lowest
to highest; items on the same layer draw in call order. Layer and camera
settings reset at the start of each draw callback.

## Tilemaps and a camera

```python
from game import tilemap

room = tilemap(["######", "#....#", "#.##.#", "#....#", "######"], 32)
room.tile("#", "#6e548e", True)
```

Each character represents one tile, and the second argument is the tile
size in pixels. `#` starts out solid; other symbols start out empty.
`room.tile(symbol, color_or_image, solid)` can use a hex color, an image, or
`None` for an invisible tile. `room.width` and `room.height` are in world
pixels. `room.collides(x, y, width, height)` checks solid tiles and the
map edges. Move a character along each axis separately so it can slide
along a wall.

Call `screen.camera(left, top)` before `screen.tiles(room)` and world
drawings. The camera changes what the player sees; it doesn't move the
map or affect collisions. Call `screen.camera(0, 0)` before drawing
screen-space HUD text. Buttons and layout rows always use screen coordinates.

## Scenes and dialogue

Use a scene manager for a menu, a level, or a conversation. A scene
receives the same `update(dt)` and `draw()` callbacks as a window:

```python
from game import scenes

route = scenes()
route.add("menu", None, draw_menu)
route.add("level", update_level, draw_level)
screen.run(route.update, route.draw)
```

Call `route.go("level")` from a Start button or another callback;
`route.current` tells you which scene is active.

Dialogue pages are a dictionary. A page can include `speaker`, `text`, and
an optional `portrait` image. Use `next` for a single continuation or
`choices` for a list of `[label, next_page]` pairs:

```python
from game import dialogue

chat = dialogue({
    "hello": {
        "speaker": "Juniper",
        "text": "Want to follow the lantern trail?",
        "choices": [["Let's go", "trail"], ["Maybe later", None]],
    },
    "trail": {"speaker": "Juniper", "text": "This way!"},
}, "hello")
```

Call `screen.dialogue(chat, x, y, width, height)` in your draw callback
for the panel and clickable choices. A page with no destination ends the
conversation when the player continues. Read `chat.current` or `chat.done`
to react to a choice. `chat.reset()` starts it over.

## Text fields, sliders, checkboxes, and lists

Create a column inside `draw()`. Each `row(height)` gives you a new
control area at the next vertical position:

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

Keep the returned values in your own state. Give each stateful control a
unique ID across the current screen. List boxes return a zero-based
selection (`-1` means none) and support scrolling. Click or press **Tab**
to focus a control, and **Shift+Tab** to go backward. Buttons and checkboxes
respond to **Enter** or **Space**; sliders and lists respond to arrow keys.
For explicit placement, `screen.region(x, y, width, height)` gives you
the same controls without a column.

## Export a game people can run

With your entry `.paw` file open in VS Code, run **Pawthon: Export Game
for Windows**. Or run this from the Pawthon folder:

```powershell
.\bin\pawthon.exe --export examples/moonlight_trail/main.paw "Moonlight Trail.exe"
```

Share the resulting `.exe`. It bundles the Pawthon runtime and your game
files so players on Windows x64 can run it without Pawthon or VS Code.
The export starts at the entry file's directory and includes `.paw`,
`.pawstyle`, `.ps`, PNG, JPEG, GIF, WAV, TTF, OTF, JSON, and TXT files
from that folder and its subfolders. Put the entry file at the root of
your game and keep its assets inside that folder. Export refuses to
overwrite an existing executable. User progress saved with `save_json`
stays separate from the executable. To read a bundled data file, use
`load_json(asset_path("data/levels.json"))` with `asset_path` imported
from `game`.
