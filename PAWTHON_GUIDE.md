# Learn to code in Pawthon 🐾

This guide starts from a blank file. You'll build a furry convention RSVP prompt,
then learn to reuse code with loops, functions, and imports.

## 1. Write and run your first program

In VS Code, create a file called `my_furry_con.paw` and type:

```python
awoo("Hello, everyfur! :3")
```

Save the file and click **▶** in the top right of the editor. The terminal
should print `Hello, everyfur! :3`. `awoo()` prints whatever you put inside the
parentheses. Quotes tell Pawthon that the words inside are text.

On Windows, you can also run the file from the Pawthon folder with
`.\bin\pawthon.exe my_furry_con.paw`.

## 2. Store values and ask for input

Replace your first program with this:

```python
fursona = input("What's your fursona's name? ")
event = "Saturday furry con"
awoo(f"Hi, {fursona}! You're invited to the {event}.")
```

Click in the terminal, type a name, and press Enter. `input()` waits for you
to type and returns your answer as text. The `=` stores a value under a
name, such as `event`. Put `f` before a quoted string to insert values
using `{}`. If you enter `Mochi`, the last line prints:

```text
Hi, Mochi! You're invited to the Saturday furry con.
```

## 3. Make a decision

Add these lines to the bottom of your program:

```python
rsvp = input("Can you make it? (yes/no) ").strip().lower()

if rsvp == "yes":
    awoo("You're on the list!")
else:
    awoo("Maybe next time!")
```

`if` checks a condition. If it's true, the indented lines below it run.
`else` runs when the condition is false. Put a colon after each header
and indent its body by four spaces. `==` compares values; `=` assigns one.
`.strip().lower()` removes surrounding whitespace and lowercases the answer,
so typing ` YES ` works too.

If you need a second condition, put an `elif` block between `if` and
`else`. For example, `elif rsvp == "maybe":` checks for `maybe` only
if the first condition failed.

## 4. Repeat work with a loop

Save this as a separate file called `guest_list.paw`:

```python
guests = ["Mochi", "Pixel", "Biscuit"]

for fursona in guests:
    awoo(f"Guest: {fursona}")

awoo("That's the whole guest list.")
```

Square brackets make a **list**, an ordered collection of values. `for`
runs its indented body once per item, storing the current item in
`fursona`. The last `awoo` is outside the loop, so it runs only once.

## 5. Make a function you can reuse

Replace the contents of `guest_list.paw` with this:

```python
def rsvp_line(fursona, confirmed):
    status = "confirmed" if confirmed else "waiting for RSVP"
    return f"{fursona}: {status}"

awoo(rsvp_line("Mochi", True))
awoo(rsvp_line("Pixel", False))
```

`def` defines a function. The names in parentheses are **parameters**:
they receive the values you pass when you call the function. `return`
gives a result back to the caller. Here, `rsvp_line()` builds the message
and `awoo()` prints it. `True` and `False` are **booleans**, useful for
tracking yes-or-no values.

## 6. Split your program into files

Move the `rsvp_line` function into `roster.paw` in the same folder as
`guest_list.paw`. Make `guest_list.paw` look like this:

```python
from roster import rsvp_line

awoo(rsvp_line("Mochi", True))
awoo(rsvp_line("Pixel", False))
```

Run `guest_list.paw` again. `from roster import rsvp_line` brings in the
function from `roster.paw`. Leave the `.paw` ending out of the import.
The [furry con demo](examples/furry_con.paw) uses the same pattern.

## 7. Check several RSVPs at once

```python
confirmed = [True, False, True]

awoo(somefur(confirmed))   # True: at least one RSVP is confirmed
awoo(everyfur(confirmed))  # False: at least one RSVP is missing
```

## 8. Write a test

Next to `roster.paw`, create `test_roster.paw`:

```python
from roster import rsvp_line


def test_confirmed_guest():
    assert rsvp_line("Mochi", True) == "Mochi: confirmed"
```

`assert` checks that a result matches what you expect. In VS Code, open
the folder containing the files and choose **Pawthon: Run Project Tests**
from the Command Palette. From the terminal, you can run
`.\bin\pawthon.exe --test test_roster.paw` from the Pawthon folder.
Try changing the expected string and running the
test again to see what a failure looks like.

## 9. Use a pipeline

A pipeline sends a value through one or more functions, from left to right:

```python
def clean(text):
    return text.strip()

"   Mochi   " |> clean |> awoo
```

This prints `Mochi`, just like `awoo(clean("   Mochi   "))`. When a step
already has arguments, Pawthon puts the piped value first:
`"Mochi" |> rsvp_line(True)` calls `rsvp_line("Mochi", True)`.

## 10. Draw in a window

Create a `hello_gui.paw` file and run it on Windows:

```python
from gui import window

screen = window("Hello, Pawthon!", 420, 220)
screen.background("#242038")
screen.text(24, 24, "Hello, everyfur!", "#ffffff", 30)
screen.circle(340, 140, 36, "#ff9fcf")
screen.show()
```

The first two coordinates are `x` and `y`, in pixels from the top left.
Colors use `#RRGGBB`. Draw in the order you want the shapes layered.

| Call | What it does |
| --- | --- |
| `window(title, width, height)` | Creates a canvas with the given title and size. |
| `screen.background(color)` | Sets the background color. |
| `screen.rect(x, y, width, height, color)` | Draws a filled rectangle from its top-left corner. |
| `screen.circle(x, y, radius, color)` | Draws a filled circle centered at `x`, `y`. |
| `screen.line(x1, y1, x2, y2, color)` | Draws a line between two points. |
| `screen.text(x, y, message, color, size)` | Draws text. Omit `size` to use 18 pixels. |
| `screen.show()` | Opens the window on Windows and waits for you to close it. |
| `screen.save("picture.svg")` | Saves an SVG you can open in a browser on any platform. |

See the [graphics demo](examples/graphics.paw) for all the shapes together.

## 11. Style your GUI in a separate file

Create `theme.pawstyle` next to your `.paw` file:

```css
window { background: #242038; }
text { color: #ffffff; font-family: "Segoe UI"; font-size: 18px; }
text.heading { font-size: 32px; font-weight: bold; }
```

Load it and pick a named style:

```python
from gui import window

screen = window("A styled Pawthon window")
screen.style("theme.pawstyle")
screen.text(24, 24, "Hello, everyfur!", style="heading")
screen.text(24, 72, "This uses the default text style.")
screen.show()
```

| Selector | Properties |
| --- | --- |
| `window` | `background` |
| `text` | `color`, `font-family`, `font-size`, `font-weight` |
| `rect`, `circle` | `fill` |
| `line` | `stroke`, `stroke-width` |

A selector like `text.heading` extends `text` for items that pass
`style="heading"`. A color or size supplied in Pawthon code still
overrides the stylesheet. Styles apply when the drawing is shown or saved.
Edit the style file and rerun your program to see the changes. VS Code
highlights `.pawstyle` files; the runtime can also load the same format
from a `.ps` file if you prefer that extension.

To bundle your own font, put a local `.ttf` or `.otf` file in your project
and declare it in the stylesheet:

```css
@font-face {
    font-family: "Your Font Family";
    src: "fonts/your-font.ttf";
}
text { font-family: "Your Font Family"; }
```

Replace the family name with the font's actual family name. A relative
`src` is resolved next to the stylesheet. Pawthon loads it just for your
app on Windows and embeds it if you export the drawing as SVG. For a
bold font file, add `font-weight: bold;` to its `@font-face` rule.

Ready to make the window interactive? The [Pawthon games guide](PAWTHON_GAMES.md)
starts with a moving character and shows how to add buttons, sprites, and sound.

## When your code doesn't run

- **Red underline:** Hover over it in VS Code to read the syntax error.
  If you wrote a `def`, `if`, or `for` block, check the colon and
  indentation first.
- **`NameError`:** Check the spelling and capitalization of the name.
  `outfit` and `Outfit` are different names.
- **Unexpected output:** Click beside a line number to set a breakpoint,
  then run **Pawthon: Debug Current File** from the Command Palette. You
  can inspect variables when the program pauses.

**Try it yourself:** Ask for a fursona name and an RSVP. Convert the RSVP
to a boolean using `rsvp == "yes"`, pass it and the name to `rsvp_line()`,
and print the result.

See the [README vocabulary table](README.md#themed-vocabulary) for the
themed built-ins.
