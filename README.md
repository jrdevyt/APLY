# APLY

APLY is a small programming language for building simple Windows desktop apps.

- **UI**: built in a normal `.html` file (buttons, inputs, sliders, switches, lists, etc.)
- **Logic**: written in a `.aply` file (commands, events, variables, built-in functions)
- **Build**: compiled into a real Windows `.exe` with the included compiler script (`aplyc.py`) and the Windows C# compiler (`csc.exe`)

No WebView2 required. The generated app uses the native Windows WebBrowser host.

---

## Table of Contents

- [What you get](#what-you-get)
- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [How it works](#how-it-works)
- [UI Builder (visual)](#ui-builder-visual)
- [Build / Run](#build--run)
- [APLY Language](#aply-language)
  - [Basics](#basics)
  - [Commands](#commands)
  - [Events](#events)
  - [Variables and Types](#variables-and-types)
  - [Operators](#operators)
  - [Control Flow](#control-flow)
- [UI Binding (HTML)](#ui-binding-html)
- [Built-in Functions Reference](#built-in-functions-reference)
- [Examples](#examples)
  - [1) Hello name (input + button + notify)](#1-hello-name-input--button--notify)
  - [2) Counter](#2-counter)
  - [3) Slider + live value](#3-slider--live-value)
  - [4) Switch / Dark mode style toggle](#4-switch--dark-mode-style-toggle)
  - [5) Notes list + save to file](#5-notes-list--save-to-file)
  - [6) Confirm before exit](#6-confirm-before-exit)
  - [7) Clock with timer](#7-clock-with-timer)
  - [8) Open file / save file dialogs](#8-open-file--save-file-dialogs)
  - [9) Clipboard and system info](#9-clipboard-and-system-info)
- [Full Demo Project](#full-demo-project)
- [Troubleshooting](#troubleshooting)
- [CLI Reference](#cli-reference)

---

## What you get

This repo contains a **single generator file** in the main folder:

- `aply_init.py` - creates a complete starter project (includes compiler, build script, UI builder, templates)

The generated project is self-contained and includes:

- `aply.project` - project config
- `app.aply` - app logic
- `ui.html` - UI
- `ui-builder.html` - visual UI builder (open in browser)
- `aplyc.py` - compiler
- `build.bat` - double-click build script
- `assets/` - assets folder
- `README.txt` - quick project help

---

## Requirements

- Windows 10/11
- Python 3 (for generator and compiler script)
- .NET Framework C# compiler (`csc.exe`) available on Windows

`build.bat` tries to find Python automatically (`py -3`, `py`, `python`, or common install paths).

---

## Quick Start

### 1. Generate a project

```bash
python aply_init.py MyApp
```

This creates a folder like:

```text
MyApp/
  aply.project
  app.aply
  ui.html
  ui-builder.html
  aplyc.py
  build.bat
  assets/
  README.txt
```

### 2. Create your UI

Option A: Open `ui-builder.html` in your browser, add elements, set IDs/commands, export `ui.html`.

Option B: Edit `ui.html` manually (normal HTML/CSS).

### 3. Write commands

Edit `app.aply` and define commands used by your UI.

### 4. Build

Double-click `build.bat` inside the project folder.

Or use terminal:

```bash
python aplyc.py build aply.project
```

Output:

```text
dist/MyApp.exe
```

---

## Project Structure

```text
MyApp/
  aply.project      # app name, window settings, entry/ui files
  app.aply          # commands and app logic
  ui.html           # user interface (HTML/CSS)
  ui-builder.html   # visual UI builder
  aplyc.py          # compiler (APLY + HTML -> Windows .exe)
  build.bat         # one-click build
  assets/           # images/icons/sounds (optional)
```

---

## How it works

1. You design the UI in `ui.html` (normal HTML).
2. You add APLY attributes like `aply-click="save"` to elements.
3. You implement `command save { ... }` in `app.aply`.
4. The compiler reads both files and generates a native Windows `.exe`.

The runtime exposes UI/system functions (notifications, dialogs, files, timers, clipboard, window control, etc.) to your APLY commands.

---

## UI Builder (visual)

Open `ui-builder.html` in your browser.

You can:
- add buttons, text inputs, textareas, sliders, switches, selects, lists, progress bars, output boxes
- set element IDs
- set command names (`aply-click`, `aply-change`, `aply-enter`)
- preview the UI
- export/download `ui.html`

Then save the exported file as your project's `ui.html`.

---

## Build / Run

Inside a generated project:

```bat
build.bat
```

or:

```bash
python aplyc.py build aply.project
python aplyc.py run aply.project
python aplyc.py check aply.project
```

- `build` creates the `.exe`
- `run` builds and starts the app
- `check` validates project files and warns about missing command bindings

---

## APLY Language

### Basics

- One statement per line
- Comments: `// comment` and `/* block comment */`
- Strings: `"hello"`
- Numbers: `10`, `3.14`, `-5`
- Booleans: `true`, `false`
- Empty value: `none`
- Blocks use `{ ... }`

Example:

```aply
// variables
set name = "APLY"
set count = 1
set enabled = true
```

### Commands

Commands are named blocks. They can be called from UI attributes or from other commands.

```aply
command hello {
  notify("Hello", "Hello world!", "info")
}
```

Command with parameters:

```aply
command greet(person) {
  ui.set("output", "Hello, " + person)
}

command runGreet {
  call greet("Alex")
}
```

Return value:

```aply
command add(a, b) {
  return a + b
}

command showSum {
  set result = call add(2, 3)
  ui.set("output", "Result: " + to_text(result))
}
```

### Events

Built-in events:

```aply
on start {
  ui.set("status", "Ready.")
}

on exit {
  log("App closed")
}

on window.close {
  set ok = dialog.confirm("Exit", "Close the app?")
  if ok == false {
    app.cancel_close()
  }
}
```

### Variables and Types

Supported value types:
- Text (`"hello"`)
- Number (`42`, `3.14`)
- Bool (`true`, `false`)
- List (`["a", "b"]`)
- Object (`{name: "Alex", age: 20}`)
- `none`

Examples:

```aply
set name = "Alex"
set age = 20
set items = ["one", "two"]
push(items, "three")

set user = {name: "Alex", score: 10}
set n = user.name
user.score = user.score + 1
```

### Operators

- Math: `+ - * / %`
- Compare: `== != > < >= <=`
- Logic: `and or not`
- String concatenation also uses `+`

Examples:

```aply
set a = 5 + 3
set b = 10 % 3
set ok = (a > 5) and (b == 1)
set msg = "Count: " + to_text(a)
```

### Control Flow

#### If / else

```aply
if age >= 18 {
  ui.set("status", "Adult")
} else {
  ui.set("status", "Minor")
}
```

#### Repeat

```aply
repeat 3 {
  log("Hello")
}

repeat i from 1 to 5 {
  log("i = " + to_text(i))
}
```

#### While

```aply
set n = 0
while n < 3 {
  n = n + 1
}
```

#### Each (list loop)

```aply
set names = ["A", "B", "C"]
each name in names {
  log(name)
}
```

#### stop / skip

```aply
repeat i from 1 to 10 {
  if i == 8 { stop }
  if i % 2 == 0 { skip }
  log(i)
}
```

---

## UI Binding (HTML)

APLY uses normal HTML elements with `id` and optional `aply-*` attributes.

### Bind attributes

| Attribute | Trigger | Typical elements |
|---|---|---|
| `aply-click="commandName"` | click | button, link, div |
| `aply-change="commandName"` | value changed | input, select, textarea, checkbox, slider |
| `aply-enter="commandName"` | Enter key | input, textarea |
| `aply-submit="commandName"` | form submit | form |

### Read/write UI values

- `ui.get("id")` reads value/text
- `ui.set("id", value)` sets value/text

Examples:

```html
<input id="nameInput" type="text" aplay-enter="sayHello">
<button aplay-click="sayHello">Say hello</button>
<p id="output"></p>
```

```aply
command sayHello {
  set name = ui.get("nameInput")
  ui.set("output", "Hello, " + name)
}
```

### Supported UI elements (normal HTML)

You can use standard HTML/CSS, for example:
- Buttons (`<button>`)
- Text inputs (`<input type="text">`)
- Number inputs (`<input type="number">`)
- Sliders (`<input type="range">`)
- Switches/checkboxes (`<input type="checkbox">`)
- Select (`<select>`)
- Textarea (`<textarea>`)
- Lists (`<ul>`, `<ol>`)
- Progress (`<progress>`)
- Images (`<img>`)
- Any layout with `div`, `span`, etc.

---

## Built-in Functions Reference

### UI (`ui.*`)

| Function | Description | Example |
|---|---|---|
| `ui.get(id)` | Get input value / element text | `set name = ui.get("nameInput")` |
| `ui.set(id, value)` | Set input value / element text | `ui.set("output", "Hi")` |
| `ui.show(id)` | Show element | `ui.show("box")` |
| `ui.hide(id)` | Hide element | `ui.hide("box")` |
| `ui.toggle(id)` | Toggle visibility | `ui.toggle("box")` |
| `ui.add_class(id, className)` | Add CSS class | `ui.add_class("card", "active")` |
| `ui.remove_class(id, className)` | Remove CSS class | `ui.remove_class("card", "active")` |
| `ui.set_attr(id, attr, value)` | Set HTML attribute | `ui.set_attr("img1", "src", "a.png")` |
| `ui.clear(id)` | Clear element content | `ui.clear("list")` |
| `ui.append(id, html)` | Append HTML | `ui.append("list", "<li>Item</li>")` |
| `ui.focus(id)` | Focus element | `ui.focus("nameInput")` |

### Notifications / System

| Function | Description | Example |
|---|---|---|
| `notify(title, text, type)` | Show Windows notification (`info`, `success`, `warning`, `error`) | `notify("Saved", "File saved", "success")` |
| `system.tray(title, text)` | Tray balloon notification | `system.tray("App", "Running")` |
| `system.beep()` | Play system beep | `system.beep()` |
| `system.clipboard.set(text)` | Copy text to clipboard | `system.clipboard.set("hello")` |
| `system.clipboard.get()` | Read clipboard text | `set t = system.clipboard.get()` |

### Dialogs (`dialog.*`)

| Function | Description | Example |
|---|---|---|
| `dialog.info(title, text)` | Info dialog | `dialog.info("Info", "Done")` |
| `dialog.confirm(title, text)` | Yes/No dialog (`true/false`) | `set ok = dialog.confirm("Exit", "Sure?")` |
| `dialog.input(title, text)` | Input dialog (text or `none`) | `set name = dialog.input("Name", "Your name?")` |
| `dialog.open_file(filter)` | Open file picker | `set p = dialog.open_file("Text (*.txt)|*.txt")` |
| `dialog.save_file(filter)` | Save file picker | `set p = dialog.save_file("Text (*.txt)|*.txt")` |
| `dialog.pick_folder()` | Folder picker | `set dir = dialog.pick_folder()` |

### Window / App

| Function | Description | Example |
|---|---|---|
| `window.set_title(text)` | Set window title | `window.set_title("My App")` |
| `window.minimize()` | Minimize window | `window.minimize()` |
| `window.maximize()` | Maximize window | `window.maximize()` |
| `window.restore()` | Restore window | `window.restore()` |
| `window.center()` | Center window | `window.center()` |
| `window.set_size(w, h)` | Resize window | `window.set_size(900, 600)` |
| `app.exit()` | Exit app | `app.exit()` |
| `app.cancel_close()` | Cancel close (use in `on window.close`) | `app.cancel_close()` |
| `app.restart()` | Restart app | `app.restart()` |
| `app.version()` | Get app version | `set v = app.version()` |

### Files / Folders

| Function | Description | Example |
|---|---|---|
| `file.read(path)` | Read text file | `set t = file.read("notes.txt")` |
| `file.write(path, text)` | Write text file | `file.write("notes.txt", "Hello")` |
| `file.append(path, text)` | Append text | `file.append("log.txt", "Line\n")` |
| `file.exists(path)` | File exists? | `if file.exists("a.txt") { ... }` |
| `file.delete(path)` | Delete file | `file.delete("old.txt")` |
| `file.copy(from, to)` | Copy file | `file.copy("a.txt", "b.txt")` |
| `file.list(folder)` | List files in folder | `set files = file.list("assets")` |
| `folder.exists(path)` | Folder exists? | `folder.exists("data")` |
| `folder.create(path)` | Create folder | `folder.create("data")` |
| `folder.delete(path)` | Delete folder | `folder.delete("temp")` |

### Text

| Function | Description | Example |
|---|---|---|
| `text.lower(s)` | Lowercase | `text.lower("HELLO")` |
| `text.upper(s)` | Uppercase | `text.upper("hello")` |
| `text.trim(s)` | Trim spaces | `text.trim("  hi  ")` |
| `text.replace(s, old, new)` | Replace text | `text.replace("a-b", "-", ":")` |
| `text.contains(s, part)` | Contains? | `text.contains("hello", "ell")` |
| `text.starts(s, part)` | Starts with? | `text.starts("hello", "he")` |
| `text.split(s, sep)` | Split to list | `text.split("a,b,c", ",")` |
| `text.join(list, sep)` | Join list to text | `text.join(items, ", ")` |
| `len(value)` | Length of text/list/object | `len("hello")` |

### Math

| Function | Description | Example |
|---|---|---|
| `math.round(x)` | Round | `math.round(3.6)` |
| `math.floor(x)` | Floor | `math.floor(3.9)` |
| `math.ceil(x)` | Ceil | `math.ceil(3.1)` |
| `math.abs(x)` | Absolute | `math.abs(-5)` |
| `math.min(a,b)` | Min | `math.min(2, 9)` |
| `math.max(a,b)` | Max | `math.max(2, 9)` |
| `math.random(min,max)` | Random integer | `math.random(1, 100)` |

### Time / Timers

| Function | Description | Example |
|---|---|---|
| `time.now(format)` | Current time string | `time.now("HH:mm:ss")` |
| `time.date(format)` | Current date string | `time.date("DD.MM.YYYY")` |
| `time.sleep(ms)` | Sleep (milliseconds) | `time.sleep(500)` |
| `timer.every(id, ms, commandName)` | Run command repeatedly | `timer.every("t1", 1000, "tick")` |
| `timer.after(id, ms, commandName)` | Run command once after delay | `timer.after("t2", 2000, "later")` |
| `timer.stop(id)` | Stop timer | `timer.stop("t1")` |

> Timer command names should be passed as strings (e.g. `"tick"`).

### Misc

| Function | Description | Example |
|---|---|---|
| `log(text)` | Debug log | `log("value=" + to_text(x))` |
| `open.url(url)` | Open URL in default browser | `open.url("https://example.com")` |
| `open.file(path)` | Open file with default app | `open.file("notes.txt")` |
| `env.get(name)` | Read environment variable | `set user = env.get("USERNAME")` |
| `run(cmd)` | Run shell command and return output | `set out = run("echo hi")` |
| `to_text(value)` | Convert to text | `to_text(42)` |
| `to_number(value)` | Convert to number | `to_number("3.14")` |

---

## Examples

These examples are small and can be used to test that the language works.

### 1) Hello name (input + button + notify)

**`ui.html`**

```html
<div class="group">
  <label class="label" for="nameInput">Name</label>
  <input id="nameInput" type="text" placeholder="Enter your name" aplay-enter="sayHello">
  <button aplay-click="sayHello">Say hello</button>
</div>
<p id="output">Output...</p>
```

**`app.aply`**

```aply
command sayHello {
  set name = ui.get("nameInput")
  name = text.trim(name)

  if name == "" {
    notify("Missing name", "Please enter a name first.", "warning")
    ui.focus("nameInput")
  } else {
    ui.set("output", "Hello, " + name + "!")
    notify("Hello", "Welcome, " + name, "info")
  }
}
```

---

### 2) Counter

**`ui.html`**

```html
<button aplay-click="minusOne">-1</button>
<span id="counterValue">0</span>
<button aplay-click="plusOne">+1</button>
<button aplay-click="resetCounter">Reset</button>
```

**`app.aply`**

```aply
set counter = 0

command plusOne {
  counter = counter + 1
  ui.set("counterValue", to_text(counter))
}

command minusOne {
  counter = counter - 1
  ui.set("counterValue", to_text(counter))
}

command resetCounter {
  counter = 0
  ui.set("counterValue", "0")
}
```

---

### 3) Slider + live value

**`ui.html`**

```html
<label for="volume">Volume</label>
<input id="volume" type="range" min="0" max="100" value="50" aplay-change="onVolume">
<span id="volumeLabel">50</span>
<progress id="volumeBar" value="50" max="100"></progress>
```

**`app.aply`**

```aply
command onVolume {
  set v = ui.get("volume")
  ui.set("volumeLabel", to_text(v))
  ui.set_attr("volumeBar", "value", to_text(v))
}
```

---

### 4) Switch / class toggle

**`ui.html`**

```html
<body id="appBody">
  <label>
    <input id="darkMode" type="checkbox" aplay-change="toggleDarkMode">
    Dark mode
  </label>
</body>
```

**`app.aply`**

```aply
command toggleDarkMode {
  set enabled = ui.get("darkMode")

  if enabled == true {
    ui.add_class("appBody", "dark")
    ui.set("status", "Dark mode enabled")
  } else {
    ui.remove_class("appBody", "dark")
    ui.set("status", "Dark mode disabled")
  }
}
```

(Define a `.dark` class in your HTML/CSS.)

---

### 5) Notes list + save to file

**`ui.html`**

```html
<input id="noteInput" type="text" placeholder="Write a note..." aplay-enter="addNote">
<button aplay-click="addNote">Add</button>
<button aplay-click="saveNotes">Save to file</button>
<button aplay-click="clearNotes">Clear</button>

<p id="noteCount">0 notes</p>
<ul id="noteList"></ul>
```

**`app.aply`**

```aply
set notes = []

command addNote {
  set note = ui.get("noteInput")
  note = text.trim(note)

  if note == "" {
    notify("Empty note", "Please type a note first.", "warning")
    return
  }

  push(notes, note)
  ui.append("noteList", "<li>" + note + "</li>")
  ui.set("noteInput", "")
  ui.set("noteCount", to_text(len(notes)) + " notes")
}

command saveNotes {
  if len(notes) == 0 {
    notify("Nothing to save", "The notes list is empty.", "warning")
    return
  }

  set path = dialog.save_file("Text file (*.txt)|*.txt")
  if path == none {
    return
  }

  set content = text.join(notes, "\n")
  file.write(path, content)
  notify("Saved", "Notes saved successfully.", "success")
}

command clearNotes {
  set ok = dialog.confirm("Clear notes", "Delete all notes?")
  if ok == true {
    notes = []
    ui.clear("noteList")
    ui.set("noteCount", "0 notes")
  }
}
```

---

### 6) Confirm before exit

**`app.aply`**

```aply
on window.close {
  set ok = dialog.confirm("Exit", "Do you really want to close this app?")
  if ok == false {
    app.cancel_close()
  }
}
```

---

### 7) Clock with timer

**`ui.html`**

```html
<p id="clock">--:--:--</p>
<button aplay-click="startClock">Start</button>
<button aplay-click="stopClock">Stop</button>
```

**`app.aply`**

```aply
command tickClock {
  ui.set("clock", time.now("HH:mm:ss"))
}

command startClock {
  timer.every("clockTimer", 1000, "tickClock")
  ui.set("status", "Clock started")
}

command stopClock {
  timer.stop("clockTimer")
  ui.set("status", "Clock stopped")
}

on start {
  call startClock
}
```

---

### 8) Open / save text file

**`app.aply`**

```aply
command openTextFile {
  set path = dialog.open_file("Text (*.txt)|*.txt|All files (*.*)|*.*")
  if path == none {
    return
  }

  set content = file.read(path)
  ui.set("editor", content)
  ui.set("status", "Opened: " + path)
}

command saveTextFile {
  set path = dialog.save_file("Text (*.txt)|*.txt|All files (*.*)|*.*")
  if path == none {
    return
  }

  set content = ui.get("editor")
  file.write(path, content)
  notify("Saved", "File saved.", "success")
  ui.set("status", "Saved: " + path)
}
```

---

### 9) Clipboard and system info

**`app.aply`**

```aply
command copyOutput {
  set textValue = ui.get("output")
  system.clipboard.set(textValue)
  notify("Copied", "Text copied to clipboard.", "info")
}

command showSystemInfo {
  set user = env.get("USERNAME")
  set ver = app.version()
  dialog.info("System info", "User: " + user + "\nApp version: " + ver)
}
```

---

## Full Demo Project

The `example/` folder is a generated starter project (self-contained). You can build it directly:

```bash
cd example
build.bat
```

Or:

```bash
python aplyc.py build example/aply.project
```

This produces a real Windows executable in `example/dist/`.

---

## Troubleshooting

### `python` is not recognized
- Install Python 3 from https://www.python.org/downloads/
- Enable **Add Python to PATH** during installation
- Or use the Windows `py` launcher
- The included `build.bat` also tries common Python install locations

### Build fails with `csc.exe not found`
- APLY uses the Windows .NET Framework C# compiler (`csc.exe`)
- On most Windows systems it is already available
- If missing, enable/install .NET Framework 4.x

### `Unknown command: xyz`
- The command name in HTML (`aply-click="xyz"`) does not match a `command xyz { ... }` in `.aply`
- Check spelling and case

### `Element not found` / UI not updating
- Make sure the element `id` in HTML matches the ID used in `ui.get(...)` / `ui.set(...)`
- `ui.get/set` works on elements by ID

### Timer command not running
- Pass the command name as a string:

```aply
timer.every("clockTimer", 1000, "tickClock")
```

---

## CLI Reference

```bash
python aply_init.py MyApp                # create a new project
python aplyc.py build MyApp/aply.project  # build .exe
python aplyc.py run MyApp/aply.project    # build and run
python aplyc.py check MyApp/aply.project  # check project
```

`build.bat` (inside generated project): double-click to build.

---

## License

Choose a license for your repository (for example MIT) if you plan to publish it on GitHub.
