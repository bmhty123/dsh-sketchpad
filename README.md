# dsh-sketchpad

English | [中文](README.zh.md)

A drawing board for [DeepSeek Harness](https://github.com/deepseek-ai/dsh). Handwrite a formula, sketch a diagram or type a label, then attach the picture to your message.

<img src="docs/images/float.png" alt="The floating sketchpad with a handwritten integral" width="100%">

## Features

- **Entry points** — the composer's `+` menu (**Sketchpad**, also `/sketchpad`), the pencil button right next to `+`, and the right-sidebar tab.
- **Floating board** — 1600×1000 landscape. `Esc`, the `×`, a backdrop click or a double-click closes it; closing only closes, the drawing is attached when you press **Done**.
- **Fullscreen** — the toolbar button (or `F`) expands the floating board to the whole window, and the sidebar board has the same button: it opens the floating board fullscreen, so you get the landscape board from anywhere. The choice is remembered for the next time.
- **Sidebar board** — a portrait 1000×1333 right-sidebar tab with its own strokes and attachment.
- **Only explicit saves** — nothing is encoded while drawing; the PNG is made only when you press **Done**.
- **Cropped export** — cut to the ink bounding box plus 26 px; small sketches are upscaled up to 2.5× (about 900 px on the long side).
- **Tools** — pen, line, arrow, and a stroke deleter: tap a stroke or drag across several to remove them whole; widths 4 / 7 / 12 px; black, red and blue; `Shift` snaps to 0°/45°/90°.
- **Text labels** — Choose a colour, press `T` or select **T** in the toolbar, then click the board to type a line. Press `Enter` or click outside the field to confirm, or press `Esc` to cancel. You can delete, undo or redo a whole label.
- **Move and resize** — With `T` active, click a label to select it. Drag inside the box to move it or drag the bottom-right handle to scale it proportionally. Click empty space or press `Esc` to deselect. Each drag is one undo step.
- **Undo (40 steps), redo, two-finger tap undo** — `Ctrl/Cmd+Z`, `Ctrl/Cmd+Shift+Z`, the toolbar buttons, or tap the board with two fingers; clearing and deleting are undoable too.
- **Chinese and English** — UI copy follows the host language (`<html lang>`).
- **Touchscreen guards** — while the pen is down touch is ignored; contacts far larger than your finger (learned per device, 55 px floor) are treated as a palm; a touch must travel 5 px before it inks. A resting hand leaves no dots, and a finger still draws.
- **Shortcuts** — `B` `L` `A` `T` `E`, `1` `2` `3`, `[` `]`, `Ctrl/Cmd+Z`, `Ctrl/Cmd+Shift+Z`, `F`, `Enter`, `Esc`.

## Install

DSH 0.2.1-rc.2 or newer.

```sh
dsh plugin --profile web add dsh-sketchpad
```

Restart `dsh web` (or refresh after a live install).

## Usage

1. Open **Sketchpad** from the composer's `+` menu (or `/sketchpad`, or the **画板** sidebar tab).
2. Draw or press `T` to add text.
3. Press **Done** to attach the drawing (closing the board only closes it).
4. Send.

Floating **Done** freezes the drawing, clears the board and closes the window. The sidebar's **Done** keeps the tab open for the next one.

<img src="docs/images/sidebar.png" alt="The sidebar board with a hand-drawn directed graph" width="380">

<img src="docs/images/attachment.png" alt="A sketch attached to the composer" width="100%">

## Permissions and data

No network requests and no message access. The plugin uses the host's draft-attachment API, the session-scoped input state, the sidebar tab API, and `localStorage` for the pen colour and width only. Drawings stay in page memory; the PNG is created in the browser.

## Limits

Labels occupy a single line. Long labels shrink to fit the board. To change the wording of a confirmed label, undo or delete it and type it again.

No pressure sensitivity, and palm rejection is heuristic — pen priority, a per-device finger-size baseline, and a drag threshold — so a palm that reports a finger-sized contact can still slip through. The two boards are independent, sizes are fixed, and a page refresh clears the boards.

## Development

See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md). License: [MIT](LICENSE).
