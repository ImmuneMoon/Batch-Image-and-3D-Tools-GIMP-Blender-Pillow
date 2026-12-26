# 🖼️ Batch Image and 3D Tools: GIMP, Blender and Pillow

![GIMP 3.2](https://img.shields.io/badge/GIMP-3.2-5C5543?logo=gimp&logoColor=white)
![Blender 5.2 LTS](https://img.shields.io/badge/Blender-5.2%20LTS-E87D0D?logo=blender&logoColor=white)
![Pillow 13](https://img.shields.io/badge/Pillow-13-3776AB?logo=python&logoColor=white)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Batch-Image-and-3D-Tools-GIMP-Blender-Pillow?label=updated)](https://github.com/ImmuneMoon/Batch-Image-and-3D-Tools-GIMP-Blender-Pillow/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Batch-Image-and-3D-Tools-GIMP-Blender-Pillow.pdf)**

## 📖 Overview
**Batch Image and 3D Tools: GIMP, Blender and Pillow** shows you how to run three free tools from scripts, without clicking through their windows, so one command can process a whole folder of files. It covers:
- choosing between Pillow, GIMP and Blender for a job;
- a safe pattern for batch work: always on copies, never on your originals;
- Pillow for resizing, converting formats, building Windows `.ico` icons and reading `.dds` game textures;
- GIMP 3 without its window, with Python-Fu scripts that edit, export and build layered `.xcf` files;
- Blender in the background: running scripts, rendering, and installing add-ons.

A Sources section links to the official GIMP developer documentation, the Blender manual and the Pillow documentation for each step.

## ⚠️ Important Notes
* **Work on copies.** A batch script can damage hundreds of files in seconds. Read from one folder, write to another, and keep a backup of the originals (Section 2).
* **GIMP 3 scripts aren't GIMP 2 scripts.** GIMP 3 changed its Python and Script-Fu interfaces, so older scripts and tutorials need porting (Section 5.4).
* **Make sure GIMP's batch mode quits.** Without `--quit`, `gimp-console` can sit waiting forever (Section 5.3).
* **Blender's argument order matters.** Options run in the order you type them, so set the output before you render (Section 8.2).
* **Only install add-ons and scripts you trust.** They run with full access to your PC.

## 🚀 How to Use
Download the PDF above, or read on below. Start with Sections 1 and 2, then jump to the tool you need: Pillow (Sections 3 and 4), GIMP (Sections 5 to 7) or Blender (Sections 8 to 10).

This guide works alongside these:
* [Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments) - Installing Python and making the virtual environment Pillow lives in.
* [Safer Package Installs with npm and pip](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip) - Checking a package before you install it.
* [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) - Installing Python with winget, and everyday terminal commands.
* [Packaging Windows Apps with PyInstaller and Inno Setup](https://github.com/ImmuneMoon/Packaging-Windows-Apps-PyInstaller-Inno-Setup) - Where the `.ico` files from Section 4.3 get used, and how to ship a Python tool as an `.exe`.
* [Learn 3D Modeling](https://github.com/ImmuneMoon/Learn-3D-Modeling) - Learning Blender by hand: modeling, materials, rendering and exporting.
* [Learn Game Development](https://github.com/ImmuneMoon/Learn-Game-Development#33-blender-and-gimp) - Where Blender and GIMP fit when you make game art.
* [3D Printing: Getting Started](https://github.com/ImmuneMoon/3D-Printing-Getting-Started#10-designing-your-own-models) - Designing your own models to print.

---

<!-- guide:start -->

A step-by-step guide to processing images and 3D files in bulk with Pillow, GIMP and Blender, from scripts you run in a terminal.

Throughout, replace:

| Placeholder | With |
|---|---|
| `<your-folder>` | the folder that holds your files |
| `C:\Tools\image-jobs` | wherever you keep your scripts |
| `<version>` | the version number in your install folder's name, such as `5.2` |

To get a folder's full path, open it in File Explorer, click in the address bar at the top, and press **Ctrl+C** to copy it.

## Contents

1. [Which Tool for Which Job](#1-which-tool-for-which-job)
2. [Work on Copies, Never Originals](#2-work-on-copies-never-originals)
3. [Pillow: Set Up](#3-pillow-set-up)
4. [Pillow: Resize, Convert, Icons and DDS](#4-pillow-resize-convert-icons-and-dds)
5. [GIMP 3: Running Without a Window](#5-gimp-3-running-without-a-window)
6. [GIMP 3: A Python-Fu Script](#6-gimp-3-a-python-fu-script)
7. [GIMP 3: Building a Layered File](#7-gimp-3-building-a-layered-file)
8. [Blender: Running in the Background](#8-blender-running-in-the-background)
9. [Blender: A Minimal Script](#9-blender-a-minimal-script)
10. [Blender: Installing Add-ons](#10-blender-installing-add-ons)
11. [Troubleshooting](#11-troubleshooting)
12. [Sources](#12-sources)

---

## 1. Which Tool for Which Job

| Tool | Use it for | Avoid it for |
|---|---|---|
| **Pillow** (a Python library) | Resizing, cropping, converting between PNG, JPEG, WebP and others, making `.ico` icons, reading `.dds` textures. Starts instantly and handles thousands of files quickly. | Layers, `.xcf` files, and anything you'd normally need GIMP's filters for. |
| **GIMP 3** (`gimp-console`) | Building or editing **layered** files, saving `.xcf`, and jobs you already know how to do by hand in GIMP. | Simple resizes and conversions: GIMP takes several seconds just to start. |
| **Blender** (`blender -b`) | 3D work: rendering models to images, converting 3D formats, and running add-ons that read game or other specialist model formats. | 2D image editing. |

A good rule: **start with Pillow,** and move to GIMP only when you need layers or GIMP's own tools. Use Blender whenever the input is a 3D model.

---

## 2. Work on Copies, Never Originals

Every script in this guide follows the same rules:

1. **Read from one folder, write to a different one.** For example, `<your-folder>\originals` and `<your-folder>\output`.
2. **Never save over an input file.** The output gets its own name or folder, even if you're "only" resizing.
3. **Skip files that are already done,** so a stopped run can carry on where it left off.
4. **Test on two or three files first,** check the results by eye, then run the whole folder.
5. **Keep a backup** of the originals somewhere the script never touches.

This pattern does most of that for you in Python:

```python
from pathlib import Path

SRC = Path(r"<your-folder>\originals")
OUT = Path(r"<your-folder>\output")

if OUT.resolve() == SRC.resolve():
    raise SystemExit("OUT must be a different folder from SRC")
OUT.mkdir(parents=True, exist_ok=True)

for src in sorted(SRC.glob("*.png")):
    dst = OUT / src.name
    if dst.exists():
        print("skip (already done):", src.name)
        continue
    # ... open src, change it, save it to dst ...
```

To delete an output and redo it, delete the file in `OUT` and run the script again.

> **Extra safety on Windows:** mark the originals read-only, so a mistake fails instead of overwriting them. In Command Prompt: `attrib +r "<your-folder>\originals\*"`. Use `attrib -r` to undo it.
>
> To open Command Prompt, press the **Windows key**, type `cmd`, and press **Enter**. `attrib` changes a file's settings: `+r` turns read-only on, `-r` turns it off, and the `*` at the end of the path means every file in that folder.
> - **Went well:** it prints nothing and returns to the prompt.
> - **A line starting `File not found` or `Path not found`** (unsure of the exact wording): the folder path is wrong. Copy it from File Explorer's address bar and try again.
> - **The window** can be closed once it's back at the prompt.

---

## 3. Pillow: Set Up

Pillow lives in a Python virtual environment (venv), a private copy of Python for your scripts. [Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments#5-create-a-virtual-environment) explains venvs in more detail, and its [Section 10](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments#10-a-layout-for-personal-tools) shows a folder layout for tools like these.

1. Open **PowerShell** (press the **Windows key**, type `powershell`, and press **Enter**) and make a folder with a venv:
   ```powershell
   mkdir C:\Tools\image-jobs
   cd C:\Tools\image-jobs
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
   If PowerShell refuses to run `Activate.ps1`, see [Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments#7-activate-a-venv-and-the-powershell-script-error), or use `.\.venv\Scripts\python.exe` in place of `python` below.
   - `mkdir C:\Tools\image-jobs` makes the folder for your scripts.
   - `cd C:\Tools\image-jobs` moves this window into it.
   - `py -m venv .venv` makes the venv in a new `.venv` folder inside it. `py` is the Python launcher that comes with Python for Windows.
   - `.\.venv\Scripts\Activate.ps1` turns the venv on, for this window only.
   - **Went well:** the prompt starts with `(.venv)`, such as `(.venv) PS C:\Tools\image-jobs>`.
   - **`The term 'py' is not recognized`:** Python isn't installed yet. [Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments) shows how to install it.
   - **`An item with the specified name ... already exists`:** the folder is already there. That's fine: run the other three lines.
   - **The window:** keep it open for steps 2 and 3.
2. Install Pillow:
   ```powershell
   python -m pip install --upgrade Pillow
   ```
   `python -m pip` runs pip, Python's package installer, for the venv's own Python. `install --upgrade Pillow` installs Pillow, or updates it if it's already there.
   - **Went well:** the last line starts `Successfully installed` and names `pillow` with its version. If it was already up to date, you see `Requirement already satisfied` instead.
   - **`Could not find a version that satisfies the requirement`:** your Python is older or newer than Pillow supports (see below), or there's no internet connection.
   - **The window:** keep it open.
3. Check it:
   ```powershell
   python -c "import PIL; print(PIL.__version__)"
   ```
   `-c` runs the Python in quotes: it loads Pillow (whose code is named `PIL`) and prints its version.
   - **Went well:** a version number, such as `13.` followed by more digits.
   - **`ModuleNotFoundError: No module named 'PIL'`:** the venv isn't on (no `(.venv)` at the start of the prompt), or step 2 failed. Run the `Activate.ps1` line from step 1, then step 2 again.
   - **The window** can be closed. To come back later, open PowerShell, then run `cd C:\Tools\image-jobs` and `.\.venv\Scripts\Activate.ps1` again.

Pillow 13 supports Python 3.11 to 3.15. On macOS and Linux, use `python3 -m venv .venv` and `source .venv/bin/activate`. The PyPI name is exactly `Pillow`. [Safer Package Installs with npm and pip](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip) shows how to check a package before installing it.

Save each script below in `C:\Tools\image-jobs` and run it with the venv on, for example `python resize.py`.

To save a script: press the **Windows key**, type `notepad`, and press **Enter**. Paste the script, and replace each `<your-folder>` in it with your real folder's path. Then choose **File** ▸ **Save as**, go to `C:\Tools\image-jobs`, set **Save as type** to **All files (\*.\*)**, type the name (such as `resize.py`) in **File name**, and click **Save**.

`python resize.py` runs the script with the venv's Python. Run it in a PowerShell window that's in `C:\Tools\image-jobs` with the venv on (`(.venv)` at the start of the prompt).

---

## 4. Pillow: Resize, Convert, Icons and DDS

### 4.1 Resize a folder

This shrinks every image to fit inside 1024 × 1024 pixels, keeping its shape, and saves the copies to a new folder.

```python
"""resize.py: shrink every image in a folder to fit a box, saving copies."""
from pathlib import Path

from PIL import Image, ImageOps

SRC = Path(r"<your-folder>\originals")
OUT = Path(r"<your-folder>\resized")
BOX = (1024, 1024)
TYPES = {".png", ".jpg", ".jpeg", ".webp", ".bmp", ".tif", ".tiff"}

if OUT.resolve() == SRC.resolve():
    raise SystemExit("OUT must be a different folder from SRC")
OUT.mkdir(parents=True, exist_ok=True)

for src in sorted(SRC.iterdir()):
    if src.suffix.lower() not in TYPES:
        continue
    dst = OUT / src.name
    if dst.exists():
        print("skip (already done):", src.name)
        continue
    with Image.open(src) as im:
        im = ImageOps.exif_transpose(im)
        im.thumbnail(BOX, Image.Resampling.LANCZOS)
        im.save(dst)
    print("saved:", dst.name)
```

- **`thumbnail`** keeps the image's proportions and only ever makes it smaller. Images already inside the box are copied as they are.
- **`ImageOps.exif_transpose`** turns phone photos the right way up. Phones often store photos sideways with a note saying which way to rotate them, and this applies that note.
- **`LANCZOS`** is a high-quality resampling filter, good for shrinking.
- To make every image an **exact** size, use `ImageOps.fit(im, (512, 512))`, which crops to fill, or `ImageOps.pad(im, (512, 512))`, which adds borders.

Run it with `python resize.py` (Section 3).
- **Went well:** a `saved:` line for each image, or `skip (already done):` for ones made on an earlier run, then the prompt comes back. The copies are in the `resized` folder.
- **A `FileNotFoundError` or `OSError` naming one of your folders:** a path in the script is wrong, or still says `<your-folder>`. Fix it in Notepad, save, and run it again.
- **`can't open file` ... `No such file or directory`:** this window isn't in `C:\Tools\image-jobs`, or Notepad saved the script as `resize.py.txt`. Run `cd C:\Tools\image-jobs`, or save it again with **Save as type** set to **All files**.
- **The window** can be closed once the prompt is back, or kept open for the next script.

### 4.2 Convert formats

Pillow picks the format from the file extension you save to. Inside the loop above, replace the `with` block with one of these:

```python
# PNG to JPEG. JPEG has no transparency, so convert to RGB first.
with Image.open(src) as im:
    im.convert("RGB").save(OUT / (src.stem + ".jpg"), quality=90)

# Anything to WebP, lossy at quality 85, or lossless.
with Image.open(src) as im:
    im.save(OUT / (src.stem + ".webp"), quality=85)
    # im.save(OUT / (src.stem + ".webp"), lossless=True)

# Smaller PNGs, with no loss of quality (slower to save).
with Image.open(src) as im:
    im.save(OUT / src.name, optimize=True)
```

Remember to change the `dst` check to the new file name too, so finished files are skipped.

### 4.3 Make a Windows .ico icon

A Windows icon file holds the same picture at several sizes, so it looks sharp everywhere from the taskbar to large desktop icons. Pillow builds all of them from one image:

```python
"""make_icon.py: build a multi-size Windows icon from one square PNG."""
from pathlib import Path
from PIL import Image

SIZES = [(16, 16), (24, 24), (32, 32), (48, 48), (64, 64), (128, 128), (256, 256)]
OUT = Path(r"<your-folder>\output")
OUT.mkdir(parents=True, exist_ok=True)  # make the output folder if it isn't there yet

with Image.open(r"<your-folder>\logo.png") as im:
    im.convert("RGBA").save(OUT / "app.ico", sizes=SIZES)

with Image.open(OUT / "app.ico") as ico:
    print("Sizes inside:", sorted(ico.info["sizes"]))
```

- **`OUT.mkdir(...)`** makes the `output` folder if it doesn't exist yet. `parents=True` makes any missing folders above it too, and `exist_ok=True` means it's fine if the folder is already there.
- **`sizes`** lists the sizes to include. The list above is also Pillow's default, so `sizes` is optional here, but writing it out makes the result clear.
- **Start from a square image of at least 256 × 256.** Pillow skips any size bigger than the original or bigger than 256. Make a non-square image square first with `ImageOps.pad`.
- **Want a hand-drawn 16 × 16?** Small icons can look blurry when shrunk. Pass your own small versions with `append_images=[icon16, icon32]`, and Pillow uses them in place of the shrunk ones, matching them by size.
- The sizes are stored as PNG inside the `.ico` by default. Add `bitmap_format="bmp"` if an old program needs BMP.

Save it as `make_icon.py` and run `python make_icon.py`.
- **Went well:** `Sizes inside:` followed by the list of sizes, from `(16, 16)` up to `(256, 256)`.
- **`FileNotFoundError`:** the script can't find `logo.png`. Check that it's in `<your-folder>` and that its name matches exactly, including `.png`.
- **Fewer sizes than you listed:** the source image is smaller than 256 × 256 (see above).

### 4.4 Read DDS game textures

**DDS** is the texture format DirectX games use. Pillow reads the common kinds: DXT1, DXT3 and DXT5 (also called BC1 to BC3), BC5, ATI1 and ATI2, many DX10 files, and uncompressed ones. This converts a folder of them to PNG:

```python
"""dds_to_png.py: convert every .dds texture in a folder to .png copies."""
from pathlib import Path

from PIL import Image

SRC = Path(r"<your-folder>\textures")
OUT = Path(r"<your-folder>\textures-png")
OUT.mkdir(parents=True, exist_ok=True)

for src in sorted(SRC.glob("*.dds")):
    dst = OUT / (src.stem + ".png")
    if dst.exists():
        continue
    try:
        with Image.open(src) as im:
            print(src.name, im.size, im.mode)
            im.save(dst)
    except Exception as error:
        print("FAILED:", src.name, error)
```

- A texture Pillow can't decode is reported and skipped. GIMP has its own DDS support and may open it instead.
- Pillow can also **write** DDS: uncompressed, or compressed with `im.save("out.dds", pixel_format="DXT5")` (also `DXT1`, `DXT3`, `BC2`, `BC3` and `BC5`, from Pillow 11.2.1).
- Game textures are usually someone else's artwork. Converting them for your own modding or reference is one thing. Redistributing them is another, so check the game's terms.

Save it as `dds_to_png.py` and run `python dds_to_png.py`.
- **Went well:** one line per texture with its name, size and mode, such as `(512, 512) RGBA`, and the PNG copies in `textures-png`. Textures converted on an earlier run are skipped without a line.
- **`FAILED:`** followed by a name and an error: Pillow can't read that texture. The others still convert. Try the failed ones in GIMP.

---

## 5. GIMP 3: Running Without a Window

### 5.1 Find gimp-console

GIMP comes with a second program, **gimp-console**, that runs without any window. On Windows it's in the `bin` folder of your GIMP install, usually `C:\Program Files\GIMP 3\bin`. The file name may include the version, such as `gimp-console-3.exe` or `gimp-console-3.2.exe`, so look first. Open PowerShell (press the **Windows key**, type `powershell`, and press **Enter**) and run:

```powershell
dir "C:\Program Files\GIMP 3\bin\gimp-console*"
```

`dir` lists the files in that folder whose names start with `gimp-console`. The `*` stands for anything after it.
- **Went well:** a list with a **Name** column showing one or more `gimp-console` files ending in `.exe`. Note the full name.
- **`Cannot find path ... because it does not exist`:** GIMP is installed somewhere else, or not installed. GIMP's download page is at gimp.org. If it's installed elsewhere, open its install folder in File Explorer and look in its `bin` folder.
- **The window:** keep it open for the next step.

Then keep its path in a variable for the rest of the PowerShell session, using the name you found:

```powershell
$gimp = 'C:\Program Files\GIMP 3\bin\gimp-console-3.exe'
& $gimp --version
```

The `&` tells PowerShell to run the program whose path is in quotes. On Linux, the command is usually `gimp-console-3` or `gimp-console`, depending on the package.

`$gimp = '...'` keeps the path in a variable for this window only, forgotten when it closes. `--version` asks GIMP for its version.
- **Went well:** a line with GIMP's version number, such as `3.2.` followed by more digits (unsure of the words around it).
- **`is not recognized as the name of a cmdlet`:** the file name in the first line doesn't match what `dir` showed. Fix it and run both lines again.
- **The window:** keep it open for Sections 5 to 7. If you close it, open PowerShell again and run the `$gimp = ...` line before any other GIMP command.

### 5.2 The options you need

| Option | What it does |
|---|---|
| `-i` (`--no-interface`) | Runs without a user interface. gimp-console already does this, but it does no harm. |
| `--batch-interpreter=python-fu-eval` | Treats the batch commands as **Python**. Without it, GIMP 3.2 stops with **No batch interpreter specified** and lists the choices: `python-fu-eval` for Python, or `plug-in-script-fu-eval` for Script-Fu (Scheme). |
| `-b "<code>"` (`--batch`) | The code to run. You can give `-b` more than once. |
| `--quit` | Quits GIMP after running the batch commands. **Always include it.** |
| `-c` (`--console-messages`) | Prints errors and warnings in the terminal instead of trying to show dialog boxes. |

A quick test:

```powershell
& $gimp -i --batch-interpreter=python-fu-eval -b "print(Gimp.version())" --quit
```

This runs GIMP without a window, with Python as the batch language, runs one line of Python that prints GIMP's version, and quits.

`Gimp`, `Gio` and a few other modules are already loaded for batch code. When a batch command works, GIMP prints **batch command executed successfully**. When it fails, GIMP prints **batch command experienced a calling error** (or an execution error) with Python's error message, skips any later `-b` commands, and exits with a non-zero code, so a script that calls GIMP can tell it failed.

GIMP may print a few lines before your output, such as **Welcome to GIMP**, a note that a newer version is out, or warnings about its own plug-ins. They're harmless. The first run can take up to a minute while GIMP registers its plug-ins; later runs start in a few seconds.

- **Went well:** **batch command executed successfully**, then the prompt comes back. The version number may print above it, though `print` output doesn't show on every system (Section 6).
- **No batch interpreter specified:** the `--batch-interpreter=python-fu-eval` part is missing or misspelt.
- **The window:** keep it open.

### 5.3 Run a script file, and make sure GIMP quits

Typing a whole script into `-b` gets messy. Instead, save the script as a file and have `-b` run it:

```powershell
$job = "exec(open(r'C:\Tools\image-jobs\shrink.py', encoding='utf-8').read())"
& $gimp -i -c --batch-interpreter=python-fu-eval -b $job --quit
```

The first line keeps, in `$job`, one line of Python that reads `shrink.py` and runs it. The second runs GIMP with that line, using the options from Section 5.2. Save `shrink.py` first (Section 6).

- **Put the whole job in one script.** Each `-b` command runs on its own, so a variable made in one isn't there in the next.
- **`--quit` is what makes GIMP exit.** Without it, gimp-console finishes the job and then sits waiting, and a batch run that calls it in a loop hangs on the first file. In GIMP 2 you'd add `-b "(gimp-quit 0)"`, but that's Script-Fu, so it doesn't work once the interpreter is Python.

After running it:
- **Went well:** **batch command executed successfully**, then the prompt comes back, and the new files are in the output folder.
- **batch command experienced a calling error** (or an execution error): read the Python error above it. A `FileNotFoundError` naming `shrink.py` means the script isn't saved at that path.
- **The window:** don't close it while GIMP is working, because that stops the job. Once the prompt is back, keep it open for the next run.

For unattended runs, add a time limit too, so a stuck job can't block everything after it:

```powershell
$argLine = '-i -c --batch-interpreter=python-fu-eval -b "' + $job + '" --quit'
$p = Start-Process $gimp -ArgumentList $argLine -NoNewWindow -PassThru
if (-not $p.WaitForExit(30 * 60 * 1000)) { $p.Kill(); 'Stopped after 30 minutes' }
```

- `$argLine` puts all of GIMP's options into one line of text.
- `Start-Process` starts GIMP. `-NoNewWindow` keeps its messages in this window, and `-PassThru` hands back the running program, kept in `$p`.
- `WaitForExit(30 * 60 * 1000)` waits up to 30 minutes (the number is in thousandths of a second). If GIMP hasn't finished by then, `Kill()` stops it and the window prints **Stopped after 30 minutes**.
- **Went well:** GIMP's messages, ending in **batch command executed successfully**, then the prompt, with no **Stopped** line.

If it still gets stuck, open **Task Manager** and end any `gimp-console` processes left behind. To open it, press **Ctrl+Shift+Esc**. On its **Details** page, right-click each `gimp-console` entry and choose **End task**.

### 5.4 GIMP 2 scripts won't work as they are

GIMP 3 changed scripting a lot:

| | GIMP 2.10 | GIMP 3 |
|---|---|---|
| **Python** | Python 2, with `from gimpfu import *` and `pdb.` calls | Python 3, with `from gi.repository import Gimp` and methods on objects, such as `image.scale(...)` |
| **Files** | Paths as plain text | `Gio.File` objects, made with `Gio.File.new_for_path(...)` |
| **Script-Fu** | The original procedure names and arguments | Many procedures renamed or changed, plus a new "v3" way of passing values |
| **Quitting a batch** | `-b "(gimp-quit 0)"` | `--quit` |

Tutorials and scripts written for GIMP 2 won't run in GIMP 3 without changes. The official [GIMP 2.10 to GIMP 3.0 porting guide](https://developer.gimp.org/resource/gimp3-plug-in-porting-guide/) lists what moved where.

---

## 6. GIMP 3: A Python-Fu Script

This script opens every PNG in a folder, scales it to half size, exports a PNG copy and saves an `.xcf` copy. Save it as `C:\Tools\image-jobs\shrink.py` (with Notepad, as in Section 3) and run it as in Section 5.3.

```python
"""shrink.py: run inside GIMP 3 with python-fu-eval. Halves every PNG."""
from pathlib import Path

import gi
gi.require_version("Gimp", "3.0")
from gi.repository import Gimp, Gio

SRC = Path(r"<your-folder>\originals")
OUT = Path(r"<your-folder>\output")
RUN = Gimp.RunMode.NONINTERACTIVE

OUT.mkdir(parents=True, exist_ok=True)
for src in sorted(SRC.glob("*.png")):
    png = OUT / src.name
    xcf = OUT / (src.stem + ".xcf")
    if png.exists() and xcf.exists():
        continue
    image = Gimp.file_load(RUN, Gio.File.new_for_path(str(src)))
    image.scale(image.get_width() // 2, image.get_height() // 2)
    Gimp.file_save(RUN, image, Gio.File.new_for_path(str(png)), None)
    Gimp.file_save(RUN, image, Gio.File.new_for_path(str(xcf)), None)
    image.delete()
    print("done:", src.name)
```

How it works:

- **`Gimp.RunMode.NONINTERACTIVE`** tells GIMP not to show any dialogs. Batch code should always use it.
- **`Gimp.file_load`** opens any format GIMP can read, and returns the image. It takes a `Gio.File`, not a plain path.
- **`image.scale(width, height)`** resizes the whole image with GIMP's default interpolation.
- **`Gimp.file_save`** picks what to do from the file extension: `.xcf` **saves** a GIMP file with all its layers, and any other extension **exports** to that format. The last argument is for export options, which GIMP doesn't use yet, so pass `None`.
- **`image.delete()`** frees the memory. Without it, a long batch keeps every image open until GIMP quits.

`print` output may or may not show in the terminal, depending on your system. The real check is the output folder.

> **Test your code in GIMP first.** Open GIMP normally (press the **Windows key**, type `GIMP`, and press **Enter**), then **Filters** ▸ **Development** ▸ **Python-Fu** ▸ **Python Console**. You can try each line on an open image and see errors straight away.

---

## 7. GIMP 3: Building a Layered File

Pillow can't make layered files, but GIMP can. This script stacks several same-sized PNGs (a map's base, roads and labels, say) into one `.xcf` with a named layer for each, then exports a flattened PNG preview.

```python
"""build_layers.py: run inside GIMP 3. Stacks PNGs into one layered .xcf."""
from pathlib import Path

import gi
gi.require_version("Gimp", "3.0")
from gi.repository import Gimp, Gio

PARTS = Path(r"<your-folder>\parts")
OUT = Path(r"<your-folder>\output")
ORDER = ["base", "roads", "labels"]  # bottom to top, names without .png
RUN = Gimp.RunMode.NONINTERACTIVE


def gfile(path):
    return Gio.File.new_for_path(str(path))


OUT.mkdir(parents=True, exist_ok=True)
image = Gimp.file_load(RUN, gfile(PARTS / f"{ORDER[0]}.png"))
image.get_layers()[0].set_name(ORDER[0])

for name in ORDER[1:]:
    layer = Gimp.file_load_layer(RUN, image, gfile(PARTS / f"{name}.png"))
    layer.set_name(name)
    image.insert_layer(layer, None, 0)  # 0 = top of the stack

Gimp.file_save(RUN, image, gfile(OUT / "map.xcf"), None)

preview = image.duplicate()
preview.merge_visible_layers(Gimp.MergeType.CLIP_TO_IMAGE)
Gimp.file_save(RUN, preview, gfile(OUT / "map-preview.png"), None)
preview.delete()
image.delete()
```

- **`Gimp.file_load_layer`** loads a file as a layer for an existing image, but doesn't add it. **`insert_layer`** adds it.
- **`insert_layer(layer, None, 0)`**: `None` means "not inside a layer group", and `0` puts it at the top of the stack. Since each new layer goes on top, list `ORDER` from bottom to top.
- **The preview** is made from a duplicate, with its visible layers merged, so the `.xcf` keeps all its layers. A PNG can't hold layers.

Save it as `C:\Tools\image-jobs\build_layers.py` and run it as in Section 5.3, with `build_layers.py` in place of `shrink.py` in the `$job` line.
- **Went well:** **batch command executed successfully**, and `map.xcf` and `map-preview.png` appear in the output folder.
- **A calling error that names one of the part files** (unsure of the exact message): a name in `ORDER` doesn't match a `.png` in the `parts` folder.

---

## 8. Blender: Running in the Background

### 8.1 Find blender.exe

Blender's installer usually puts it in `C:\Program Files\Blender Foundation\Blender <version>\`. Steam and Microsoft Store installs live elsewhere. In PowerShell (press the **Windows key**, type `powershell`, and press **Enter**, or use the window from Section 5):

```powershell
$blender = 'C:\Program Files\Blender Foundation\Blender 5.2\blender.exe'
& $blender --version
```

On macOS, the program is inside the app: `/Applications/Blender.app/Contents/MacOS/Blender`. On Linux, it's usually just `blender`.

`$blender = '...'` keeps the path in a variable for this window only. Change `5.2` to your version: open `C:\Program Files\Blender Foundation` in File Explorer to see the folder's name. `--version` asks Blender for its version.
- **Went well:** the first line is `Blender` followed by the version number, then a few lines of build details.
- **`is not recognized as the name of a cmdlet`:** the path is wrong. Check the folder's name, or find where your Steam or Microsoft Store copy is. Blender's installer is at blender.org.
- **The window:** keep it open for Sections 8 to 10. If you close it, run the `$blender = ...` line again in the new window.

### 8.2 The options you need

| Option | What it does |
|---|---|
| `-b` (`--background`) | Runs without a window. Sound is off by default in this mode. |
| `-P <file>` (`--python`) | Runs a Python script file. |
| `--python-expr "<code>"` | Runs Python code given on the command line. |
| `--python-exit-code 1` | Makes Blender exit with code 1 if a script fails. Without it, a failed script still exits with 0, which looks like success. |
| `-o <path>` (`--render-output`) | Where to save renders. `//` at the start means "the folder the .blend file is in", and `#` marks are replaced by the frame number. |
| `-F <format>` (`--render-format`) | The image format, such as `PNG`, `JPEG` or `OPEN_EXR`. |
| `-f <frame>` (`--render-frame`) | Renders one frame and saves it. Also takes lists (`1,5,10`) and ranges (`1..10`). |
| `-a` (`--render-anim`) | Renders every frame from start to end. Use `-s` and `-e` to set the start and end frame. |
| `-E <engine>` (`--engine`) | The render engine, such as `CYCLES`. Run `-E help` to list them. |
| `--addons <names>` | Turns on add-ons for this run only, as a comma-separated list with no spaces. |
| `--factory-startup` | Ignores your saved startup file, for a clean, predictable start. |
| `--` | Ends Blender's options. Anything after it is passed to your script, in `sys.argv`. |

> **Order matters.** Blender runs options in the order you type them. Put the `.blend` file first, then settings like `-o` and `-F`, and `-f` or `-a` **last**. Loading a `.blend` file after `-o` replaces the output path you set, and `-f` before `-o` renders before the path is set. Options must also be separate: `-ba` is an error, not `-b -a`.

### 8.3 Render from the command line

Render frame 1 as a PNG into a `renders` folder next to the `.blend` file:

```powershell
& $blender -b "<your-folder>\scene.blend" -o "//renders/frame_####" -F PNG -f 1
```

That saves `renders\frame_0001.png`. To render frames 1 to 48:

```powershell
& $blender -b "<your-folder>\scene.blend" -o "//renders/frame_####" -s 1 -e 48 -a
```

To render with Cycles on an NVIDIA GPU, add Cycles' own options after `--` at the very end:

```powershell
$scene = '<your-folder>\scene.blend'
& $blender -b $scene -E CYCLES -o "//renders/cycles_####" -f 1 -- --cycles-device OPTIX
```

Always give `-o`. Without it, Blender saves to the output path stored in the `.blend` file, which in a new file is `/tmp\`. On Windows that means `C:\tmp`, not the folder your file is in. The format also comes from the file (PNG unless someone changed it), so add `-F PNG` before `-f` if you're not sure. The device can be `CPU`, `CUDA`, `OPTIX`, `HIP`, `ONEAPI` or `METAL`, and adding `+CPU` (such as `CUDA+CPU`) uses both. Rendering never changes the `.blend` file itself.

`$scene = '...'` keeps the `.blend` file's path in a variable, for this window only. After each render command:
- **Went well:** Blender prints its progress, a line starting `Saved:` with each image's path, then a line saying Blender quit, and the prompt comes back (unsure of the exact lines).
- **An error saying the `.blend` file can't be found or read:** the path after `-b` is wrong, or still says `<your-folder>`.
- **The window:** keep it open until the prompt comes back. Closing it stops the render.

### 8.4 Run Python

A one-line check:

```powershell
& $blender -b --python-expr "import bpy; print(bpy.app.version_string)"
```

`--python-expr` runs the Python in quotes. `import bpy` loads Blender's own Python module, and the rest prints Blender's version. **Went well:** the version number, such as `5.2.` followed by more, among Blender's own start-up lines.

This runs a script on a file and passes the script its own arguments after `--`. Run it from the folder that holds the script, or give `-P` the script's full path:

```powershell
cd C:\Tools\image-jobs
$scene = '<your-folder>\model.blend'
$out = '<your-folder>\renders'
& $blender -b $scene --python-exit-code 1 -P render_cameras.py -- $out
```

- `cd C:\Tools\image-jobs` moves this window into the scripts folder, so `-P render_cameras.py` finds the script. Save `render_cameras.py` there first (Section 9).
- `$scene` and `$out` keep the `.blend` file's path and the folder for the renders. `$out` comes after `--`, so it's passed to the script.
- **Went well:** a `rendered:` line for each camera, with its name, then the prompt. The renders folder holds one PNG per camera, named after it.
- **This scene has no cameras:** add a camera to the scene in Blender and save it, or use another `.blend` file.
- **The window:** keep it open until the prompt comes back. Closing it stops the render.

---

## 9. Blender: A Minimal Script

This script renders the open `.blend` file once from **every camera** in the scene, saving one PNG per camera. Save it as `C:\Tools\image-jobs\render_cameras.py` and run it as in Section 8.4.

```python
"""render_cameras.py: render the scene once from each camera, as PNGs."""
import sys
from pathlib import Path

import bpy

out_dir = Path(sys.argv[sys.argv.index("--") + 1])
out_dir.mkdir(parents=True, exist_ok=True)

scene = bpy.context.scene
scene.render.image_settings.file_format = "PNG"
scene.render.resolution_x = 1024
scene.render.resolution_y = 1024

cameras = [obj for obj in scene.objects if obj.type == "CAMERA"]
if not cameras:
    raise SystemExit("This scene has no cameras")

for cam in cameras:
    scene.camera = cam
    scene.render.filepath = str(out_dir / f"{cam.name}.png")
    bpy.ops.render.render(write_still=True)
    print("rendered:", cam.name)
```

- **`sys.argv[sys.argv.index("--") + 1]`** reads the first argument after `--`, which Blender leaves alone for your script.
- **`bpy.ops.render.render(write_still=True)`** renders one image and saves it to `scene.render.filepath`.
- The changes to the resolution and format apply only to this run. The script never saves the `.blend`, so your file stays as it was.

To bring a model into Blender and keep the result, import it into an empty scene and save a **new** `.blend`, never over an existing one:

```python
"""import_obj.py: run with -- <model.obj> <new.blend>"""
import sys
from pathlib import Path

import bpy

src, dst = (Path(a) for a in sys.argv[sys.argv.index("--") + 1:][:2])
if dst.exists():
    raise SystemExit(f"{dst} already exists; choose a new name")

bpy.ops.wm.read_homefile(use_empty=True)
bpy.ops.wm.obj_import(filepath=str(src))
bpy.ops.wm.save_as_mainfile(filepath=str(dst))
```

Run it like this. It refuses to run if the new `.blend` already exists:

```powershell
$model = '<your-folder>\model.obj'
$new = '<your-folder>\model.blend'
& $blender -b --python-exit-code 1 -P import_obj.py -- $model $new
```

Save `import_obj.py` in `C:\Tools\image-jobs` first, and run this in a window that's in that folder (`cd C:\Tools\image-jobs`). `$model` and `$new` keep the model's path and the new `.blend` file's path. Both come after `--`, so they're passed to the script.
- **Went well:** the prompt comes back with no Python error, and the new `.blend` file is there. Open it in Blender to check the model.
- **`... already exists; choose a new name`:** run the `$new` line with a new name, then the last line again.
- **The window** can be closed once the prompt is back.

`read_homefile(use_empty=True)` starts from an empty scene, without the default cube, camera and light. Other formats have their own import operators, and add-ons can add more (Section 10).

---

## 10. Blender: Installing Add-ons

Since Blender 4.2, there are two kinds of add-on.

### 10.1 Extensions

An **extension** is a `.zip` with a `blender_manifest.toml` file inside. Most add-ons on the Blender Extensions site are extensions. To install one from a file, without opening Blender:

1. List your repositories, and note the ID of a local (user) one:
   ```powershell
   & $blender -c extension repo-list
   ```
   `-c extension repo-list` lists the places Blender keeps extensions, each with an ID.
   - **Went well:** a list of repositories with their IDs. The local one for your own files is usually `user_default` (unsure of the list's exact layout).
   - **The window:** keep it open for step 2.
2. Install the `.zip` into it, and turn it on with `-e`:
   ```powershell
   & $blender -c extension install-file -r <repo-id> -e "<your-folder>\addon.zip"
   ```
   Replace `<repo-id>` with the ID from step 1. `install-file` installs the add-on from a `.zip`, `-r` picks the repository, and `-e` turns it on.
   - **Went well:** the prompt comes back with no error (unsure of the exact lines it prints), and the add-on is listed in Blender under **Edit** ▸ **Preferences** ▸ **Add-ons**.
   - **The window** can be closed once the prompt is back.

`-c` (`--command`) runs Blender's command-line tools, and implies background mode. In Blender itself (press the **Windows key**, type `Blender`, and press **Enter**), the same thing is **Edit** ▸ **Preferences** ▸ **Get Extensions**, then **Install from Disk** in the drop-down menu at the top right.

### 10.2 Legacy add-ons

Older add-ons are a single `.py` file or a `.zip` **without** a manifest. Install them from **Edit** ▸ **Preferences** ▸ **Add-ons** ▸ **Install from Disk**, or with a script:

```python
"""install_addon.py: install and enable a legacy add-on, then save prefs."""
import bpy

bpy.ops.preferences.addon_install(filepath=r"<your-folder>\my_addon.zip")
bpy.ops.preferences.addon_enable(module="my_addon")
bpy.ops.wm.save_userpref()
```

```powershell
& $blender -b --python-exit-code 1 -P install_addon.py
```

Save `install_addon.py` in `C:\Tools\image-jobs`, change the `.zip` path and `my_addon` to your add-on's, and run the command in a window that's in that folder. `save_userpref()` saves Blender's preferences, so the add-on stays on.
- **Went well:** the prompt comes back with no `Traceback` or `Error` lines.
- **Error lines starting `Traceback`:** read the last line. Often the `.zip` path or the `module` name is wrong.
- **The window** can be closed once the prompt is back.

`module` is the add-on's folder or file name, without `.py` or `.zip`. In Blender, open **Edit** ▸ **Preferences** ▸ **Add-ons** afterwards to check it's listed and ticked.

### 10.3 Turning an add-on on for one run

To use an installed add-on in a background job without changing your preferences, use `--addons`:

```powershell
& $blender -b --addons my_addon $scene -P render_cameras.py -- $out
```

This uses `$scene` and `$out` from Section 8.4, so in a new window run those lines (and the `$blender` line) first. The output and the window are as in Section 8.4.

The add-on is on for that run only, and your saved preferences don't change. For a legacy add-on, the name is its folder or file name, as in Section 10.2. For an **extension**, it's `bl_ext.<repo-id>.<id>`, where `<id>` is the `id` in its `blender_manifest.toml`, such as `bl_ext.user_default.my_extension`.

> **Add-ons are code.** An add-on runs Python with the same access to your files as you have. Install add-ons only from the Blender Extensions site or developers you trust.

---

## 11. Troubleshooting

| What you see | Why | What to do |
|---|---|---|
| **gimp-console never finishes**, and the batch hangs | GIMP waits after the batch commands unless told to quit | Add `--quit` (Section 5.3). For unattended runs, use the time limit and end leftover `gimp-console` processes in Task Manager |
| **batch command experienced a calling error** (or an execution error) | The Python code raised an error | Read the Python error printed below it. Try the code in the Python Console (Section 6) |
| **No batch interpreter specified** | `--batch-interpreter=python-fu-eval` is missing | Add `--batch-interpreter=python-fu-eval` (Section 5.2) |
| **`gimpfu`**, **`pdb`** or **`No module named`** errors | The script was written for GIMP 2 | Port it to the GIMP 3 API (Section 5.4) |
| A **type error** from `Gimp.file_load` or `Gimp.file_save` | A plain path was passed instead of a file object | Wrap the path: `Gio.File.new_for_path(str(path))` |
| A variable is **not defined** in a later `-b` | Each `-b` command runs on its own | Put the whole job in one script file |
| The exported PNG has **no layers** | PNG, JPEG and WebP are flat formats | Save as `.xcf` to keep layers (Sections 6 and 7) |
| Blender **ignores `-o`** and saves somewhere else | The options were in the wrong order | Put the `.blend` first and `-f` or `-a` last (Section 8.2) |
| Renders turn up in **`C:\tmp`** | No `-o` was given, so Blender used the file's own output path | Add `-o "//renders/frame_####"` (Section 8.3) |
| **`-ba` is an unknown argument** | Blender options must be separate | Write `-b -a` |
| A script failed, but the **exit code is 0** | Blender doesn't fail on script errors by default | Add `--python-exit-code 1` |
| **This scene has no cameras**, or a black or empty render | No active camera, or nothing in view | Add or pick a camera in Blender, or check the model loaded |
| Cycles renders **only on the CPU** | No GPU device was set for this run | Add `-- --cycles-device OPTIX` (or `CUDA`, `HIP`, and so on) at the end |
| An **add-on isn't available** in a background job | It's installed but not enabled, or not installed | Enable it with `--addons`, or install it (Section 10) |
| Pillow: **cannot write mode RGBA as JPEG** | JPEG can't store transparency | Use `im.convert("RGB")` before saving |
| Pillow: **cannot identify image file** for a `.dds` | It uses a compression Pillow can't read, or isn't really DDS | Try opening it in GIMP, which has its own DDS support |
| The `.ico` is **missing the large sizes** | The source image is smaller than those sizes | Start from a square image of 256 × 256 or bigger |
| Photos come out **sideways** | The rotation is stored as a note in the photo | Use `ImageOps.exif_transpose` (Section 4.1) |
| Originals were **overwritten** | The output folder was the same as the input | Restore from your backup, and add the folder check from Section 2 |

---

## 12. Sources

**GIMP 3**
- [`gimp-console-3` manual page (command-line options)](https://man.archlinux.org/man/gimp-console-3.2.1.en.txt)
- [Script-Fu tools (batch mode with `gimp-console`)](https://developer.gimp.org/resource/script-fu/scriptfu-tools/)
- [How to write a Python plug-in](https://developer.gimp.org/resource/writing-a-plug-in/tutorial-python/)
- [GIMP 2.10 to GIMP 3.0 porting guide](https://developer.gimp.org/resource/gimp3-plug-in-porting-guide/)
- [`Gimp.file_load`](https://developer.gimp.org/api/3.0/libgimp/func.file_load.html), [`Gimp.file_save`](https://developer.gimp.org/api/3.0/libgimp/func.file_save.html) and [`Gimp.file_load_layer`](https://developer.gimp.org/api/3.0/libgimp/func.file_load_layer.html)
- [`Image.scale`](https://developer.gimp.org/api/3.0/libgimp/method.Image.scale.html), [`Image.insert_layer`](https://developer.gimp.org/api/3.0/libgimp/method.Image.insert_layer.html), [`Image.merge_visible_layers`](https://developer.gimp.org/api/3.0/libgimp/method.Image.merge_visible_layers.html) and [`Image.delete`](https://developer.gimp.org/api/3.0/libgimp/method.Image.delete.html)
- [`python-fu-eval` source (`python-eval.py`)](https://gitlab.gnome.org/GNOME/gimp/-/blob/master/plug-ins/python/python-eval.py)
- [GIMP manual: the Python-Fu submenu and console](https://docs.gimp.org/en/gimp-filters-python-fu.html)

**Blender**
- [Command line arguments](https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html)
- [Rendering from the command line](https://docs.blender.org/manual/en/latest/advanced/command_line/render.html)
- [Launching from the command line on Windows](https://docs.blender.org/manual/en/latest/advanced/command_line/launch/windows.html)
- [Extensions command line arguments](https://docs.blender.org/manual/en/latest/advanced/command_line/extension_arguments.html)
- [Add-ons preferences (Install from Disk)](https://docs.blender.org/manual/en/latest/editors/preferences/addons.html)
- [Python API: `bpy.ops.wm`](https://docs.blender.org/api/current/bpy.ops.wm.html), [`bpy.ops.render`](https://docs.blender.org/api/current/bpy.ops.render.html) and [`bpy.ops.preferences`](https://docs.blender.org/api/current/bpy.ops.preferences.html)

**Pillow**
- [Installation](https://pillow.readthedocs.io/en/stable/installation/basic-installation.html) and [Python support](https://pillow.readthedocs.io/en/stable/installation/python-support.html)
- [Image file formats (ICO, DDS, JPEG, PNG, WebP)](https://pillow.readthedocs.io/en/stable/handbook/image-file-formats.html)
- [`Image` module (`thumbnail`, `save`, `Resampling`)](https://pillow.readthedocs.io/en/stable/reference/Image.html)
- [`ImageOps` module (`exif_transpose`, `fit`, `pad`)](https://pillow.readthedocs.io/en/stable/reference/ImageOps.html)

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
