# 🖱️ Mouse Recorder & Replayer

Record and replay repetitive tasks with Python. 

## How It Works

- **Record** mouse and keyboard events using [`pynput`](https://pypi.org/project/pynput/) (background listener)
- **Replay** captured actions using [`PyAutoGUI`](https://pyautogui.readthedocs.io/)
- Actions (clicks, coordinates, keystrokes, mouse drags) are saved to a JSON file, then read back to replicate them on demand.
- Uses Python & Tkinter, Python's built-in GUI library.
- **Optional** - Use Thonny for a full GUI experience.

---

## Features

- **Pause/Resume Recording** — Press `F9` to pause recording; press `F9` again to resume.
- **3-Second Startup Delay** — Both the recorder and replayer give you 3 seconds to switch to the target window before recording or replaying begins.
- **F10 to Save** — Press the `F10` at any time during recording to stop and save your JSON file. Easily change 'F10' hotkey.
- **Customizable Speed** — Replay at (default) double speed (or any multiplier) with the `--speed` flag.
- **Safety** Drag mouse to upper right corner any time during playback to immediately stop the player.
- **Editable Output** — JSON files are human-readable; hand-edit them to insert whole words, natural phrases, or adjust timing.
---
# Quick Start: Mouse Recorder & Replayer

### Obtain the Project
```bash
git clone https://github.com/christiankaye/PyAutoGUI-Recorder-Replayer.git
cd Mouse-Recorder-&-Replayer

### Record a Test

```bash / powershell / command prompt
python recorder.py recorded_actions.json
```
Press **F9** to pause and resume recording. (Helpful when switching windows, looking for addresses, etc.)
Perform your actions. Press **F10** when done to save `recorded_actions.json`.

### Replay Your Test

```bash
python replayer.py test_login.json
```
Play back at **2× speed**:

```bash
python replayer.py test_login.json --speed 2
```
---

## Tips & Notes

| Tip | Description |
|-----|-------------|
| 🎯 **Window setup** | After starting the script, quickly switch to the application you want to automate. |
| ✏️ **Edit recordings** | Open the generated `.json` file in any text editor to tweak keystrokes or insert pauses. |
| 🖥️ **Need a GUI?** | Open the scripts in [Thonny](https://thonny.org/) or any Python IDE for a very good graphical run/debug experience. |
|🌍 **Real World Use** |	I use this tool to fill in my vehicle mileage and reimbursement requests online (SAP website).
---
## Credits

Inspired by Yemdi's Step-by-Step PyAutoGUI Tutorial:  
[Automate Mouse Recording and Replay for Repetitive GUI Tasks](https://thethinkdrop.blogspot.com/2026/01/step-by-step-pyautogui-tutorial.html)
