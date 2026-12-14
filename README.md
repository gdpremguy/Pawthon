# Pawthon 🐾

Pawthon is a standalone, indentation-based language with furry fandom–inspired
built-ins. Its lexer, parser, and interpreter are written in Go. The native
executable reads and executes `.paw` files directly. You don't need Python,
Go, or an IDE to run the prebuilt executable.

New to coding? Follow the [step-by-step Pawthon guide](PAWTHON_GUIDE.md) to
write your first program.

## Write Pawthon in VS Code

1. Open the Extensions sidebar. From its **…** menu, pick **Install from
   VSIX…** and select `pawthon-0.5.0.vsix` (Windows x64).
2. Open `examples/furry_con.paw` or create your own `.paw` file. VS Code recognizes
   the language and gives you syntax highlighting, themed completions and
   hovers, auto-indentation, and syntax errors as you type.
3. Click the **▶** button in the top right of the editor, or choose
   **Pawthon: Run Current File** from the Command Palette.

To debug, set a breakpoint in a `.paw` file and choose **Pawthon: Debug Current
File** from the Command Palette. Pawthon's own debugger supports breakpoints,
stepping, and local variables. It writes to the **Debug Console**. Use the
normal Run button if you want to type directly into a terminal.

The extension uses its bundled executable by default. Set **Pawthon:
Runtime Path** if you want to use a separately built executable.

## Run from a terminal

From this folder, run the example, check a file without executing it, or open
the interactive prompt:

```powershell
.\bin\pawthon.exe examples/furry_con.paw
.\bin\pawthon.exe --check examples/furry_con.paw
.\bin\pawthon.exe
```

Any arguments after the filename are available to your script in `sys.argv`.

## Create and test a project

From this folder, create a starter project, run it, and check it:

```powershell
.\bin\pawthon.exe --init my_project
.\bin\pawthon.exe my_project/main.paw
.\bin\pawthon.exe --check my_project
.\bin\pawthon.exe --test my_project
```

The starter includes a runnable `main.paw`, a separate `greetings.paw` module,
and `test_greetings.paw`. Project creation refuses to overwrite existing starter
files.

`--check` accepts a single file or a folder. It reports syntax errors without
executing the files. `--test` accepts one test file or discovers `test_*.paw`
files in a folder. Write tests as plain `test_` functions with `assert`. A failing check or test
returns a nonzero exit code. Pass the project root for tests that import
modules from elsewhere in the project.

Try `.\bin\pawthon.exe --test .` to run the included furry con example's
tests from this folder.

### Project tools in VS Code

- Use **Pawthon: New Project**, **Pawthon: Check Project**, and
  **Pawthon: Run Project Tests** from the Command Palette. Project checks
  also report syntax errors in unopened files in the **Problems** panel.
- Use the **Outline** panel to browse functions and classes. Press **F12**
  on a top-level name to jump to its declaration, including direct
  `from ... import ...` imports from local `.paw` files.
- Type `def`, `for`, `main`, or `test` and select the snippet to insert a
  template. Completions also include names declared at the top level of your file.
- Set **Pawthon: Program Args** to pass command-line arguments when running
  or debugging. In `settings.json`, use an array such as
  `"pawthon.programArgs": ["--name", "Mochi the fox"]`.

## A first program

```python
def greet(fursona):
    return f"Welcome to the con, {fursona}!"

for fursona in ["Mochi", "Pixel"]:
    fursona |> greet |> awoo
```

The `|>` operator passes a value into the next function. It also works
with calls: `fursona |> greet("Saturday")` means
`greet(fursona, "Saturday")`. Pipes run from left to right.

## Themed vocabulary

| Pawthon | Also available as | What it does |
| --- | --- | --- |
| `awoo()` | `print()` | Writes text to the terminal. |
| `somefur(values)` | `any(values)` | Checks whether at least one value is truthy. |
| `everyfur(values)` | `all(values)` | Checks whether all values are truthy. |

The spelling comes from fandom usage: [WikiFur's *awoo* entry](https://en.wikifur.com/wiki/Awoo)
and Wiktionary's [*somefur*](https://en.wiktionary.org/wiki/somefur) and
[*everyfur*](https://en.wiktionary.org/wiki/everyfur) entries. Their use as
functions is specific to Pawthon. The demo uses fursonas and a furry convention,
both described in [Furscience's fandom overview](https://furscience.com/whats-a-furry/).

## Language and compatibility

- Pawthon supports functions with default and named arguments, simple classes
  with methods, `if`/`elif`/`else`, `for` and `while` loops, `assert`, list and
  dictionary values, tuples, and formatted strings. See the
  [guide](PAWTHON_GUIDE.md) for examples.
- Import another `.paw` file by name: `furry_con.paw` imports `rsvp_line`
  from `roster.paw`. Packages can use `__init__.paw`. Built-in modules
  include `gui` (drawing and input), `game` (collision, movement, and saves),
  `sys` (`argv`), and `math` (`pi`, `e`, `sqrt`, `floor`, `ceil`, `sin`, and `cos`).
- The initial themed spellings such as `pose`, `yip()`, and `sniff()` are
  still accepted. Existing code that used Python libraries or syntax
  outside Pawthon's language (such as `async`, comprehensions,
  decorators, `try`/`except`, `unittest`, and `pip` packages) needs changes
  to run on the standalone runtime.

## Graphics

Open [`examples/graphics.paw`](examples/graphics.paw) and click **Run** in
VS Code, or run `.\bin\pawthon.exe examples/graphics.paw`. The built-in
`gui` module opens a native window on Windows. See the
[graphics lesson](PAWTHON_GUIDE.md#10-draw-in-a-window) for the drawing API
and how to export the same drawing as an SVG. Run
[`examples/styled_graphics.paw`](examples/styled_graphics.paw) to see
fonts and colors loaded from a [`.pawstyle` file](examples/graphics.pawstyle).

## Interactive apps and games

Run [Paw Quest](examples/paw_quest.paw) for a starter game, or
[Moonlight Trail](examples/moonlight_trail/main.paw) for a scrolling game
with sprite animation, menus, branching dialogue, and sound. Use
**Pawthon: New Game** in VS Code or `.\bin\pawthon.exe --init-game my_game`
to create your own copy. The [games guide](PAWTHON_GAMES.md) covers the
editor controls and game systems. Use **Pawthon: Export Game for Windows**
on your entry file to share a standalone executable with its assets bundled.

## Build from source

Use Go 1.23 or newer. Build on Windows from this folder:

```powershell
go build -o bin/pawthon.exe .
go test ./...
npx @vscode/vsce package --target win32-x64 --no-dependencies --allow-missing-repository --skip-license --no-rewrite-relative-links
```

On Linux or macOS, build with `go build -o bin/pawthon .` and run
`./bin/pawthon`. Use `code --extensionDevelopmentPath .` to open the
extension in a development window with your local build.
