<div align="center">

# Demotive

**Scripted, polished demo videos of desktop applications from an automated Python walkthrough.**

![Platform](https://img.shields.io/badge/Platform-Windows-black)
![Language](https://img.shields.io/badge/Python-3.10%2B-black)
![License](https://img.shields.io/badge/License-MIT-black)

<img src="docs/example.gif" alt="Demotive demo walkthrough" width="800">

</div>

## What it does

- **Automated window recording:** Plays your scripted walkthrough and captures the application window without moving your physical mouse or keyboard.
- **Cinematic camera control:** Zooms smoothly onto active widgets with eased pans during key interactions.
- **Synthetic cursor overlays:** Renders animated pointer movement, click ripples, and file drag interactions directly onto the video.
- **Dynamic pacing and captions:** Displays numbered step captions and accelerates through waiting steps with fast-forward indicators.
- **Dual format export:** Produces full high-definition 1080p MP4 videos alongside lightweight GIF previews for project documentation.

## Quick start

```bash
git clone https://github.com/IamOumarIbrahim/Demotive.git
cd Demotive
pip install -r requirements.txt
```

## Usage

Define your application walkthrough using the director commands and render the take into a video.

```python
from demotive import Director
from myapp import App

app = App()

def script(d):
    yield from d.caption("Search for items")
    yield from d.focus(app.search, zoom=1.5)
    yield from d.move(app.search)
    yield from d.click()
    yield from d.type(app.search, "query")

    yield from d.caption("Run processing")
    yield from d.focus(None)
    yield from d.move(app.go_button)
    yield from d.click(app.go_button.invoke)
    yield from d.speed(4)
    yield from d.until(lambda: app.done)
    yield from d.speed(1)
    yield from d.wait(2)

Director(app, "takes/first").run(script)
```

Compose the recorded frames into an MP4 video and GIF preview:

```bash
python -m demotive.compose takes/first demo.mp4 --gif demo.gif \
    --logo M --title "My App" --subtitle "Automated desktop walkthrough" \
    --outro-title "Get started" --outro-line "pip install myapp"
```

The director provides generator commands to control the virtual camera, cursor movement, and application interaction.

| Step Command | Action | Default |
|---|---|---|
| `d.move(target, dur)` | Glide the cursor to a widget or coordinate | `dur=0.7` |
| `d.click(action)` | Render a click ripple and trigger the action callback | `action=None` |
| `d.type(entry, text, cps)` | Type text into an input field character by character | `cps=11` |
| `d.drag_slider(slider, to)` | Drag a slider handle to a target position | n/a |
| `d.scroll(canvas, to)` | Smoothly scroll a canvas from top (0) to bottom (1) | n/a |
| `d.drag_file(path, onto, on_drop)` | Drag a file thumbnail onto a target element | n/a |
| `d.caption(text)` | Display or hide a numbered caption at the bottom | `None` |
| `d.focus(widget, zoom)` | Zoom the virtual camera onto a widget | `zoom=1.45` |
| `d.speed(factor)` | Change playback rate for long tasks | `factor=1` |
| `d.wait(seconds)` | Pause execution for a specified duration | n/a |

<details>
<summary>More options and configuration</summary>

### Compose CLI options

The composition pipeline accepts command-line flags to customize branding, animation fonts, and preview output.

| Option Flag | Description | Default |
|---|---|---|
| `--gif` | File path for the output GIF preview | n/a |
| `--gif-width` | Pixel width of the generated GIF / px | `880` |
| `--gif-fps` | Frame rate for the generated GIF / fps | `10` |
| `--title` | Intro card title text | `""` |
| `--subtitle` | Intro card subtitle text | `""` |
| `--logo` | Single letter shown in the intro logo badge | `""` |
| `--outro-title` | Title text for the closing card | `""` |
| `--outro-subtitle` | Subtitle text for the closing card | `""` |
| `--outro-line` | Repeatable code line on the closing card | `[]` |
| `--accent` | Hexadecimal accent color for captions and badges | `#e60023` |
| `--fonts` | Directory path containing TrueType font assets | `C:/Windows/Fonts/` |

### Technical notes

- **Supported frameworks:** Works with Tkinter and CustomTkinter user interfaces out of the box. Other graphical frameworks require a custom director runner.
- **Operating system:** Windows is the primary platform, utilizing standard Segoe UI fonts and native window capture.
- **Clean takes:** Point your application at a temporary test directory during the recording to keep private data off screen.

</details>

## License

Released under the [MIT License](LICENSE).
