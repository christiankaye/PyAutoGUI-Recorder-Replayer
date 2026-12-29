# 🖱️ Mouse Recorder & Replayer

A simple tool that records what you do with your mouse and keyboard, then plays it back for you — so you don't have to repeat the same clicks and typing over and over.

## What Can It Do?

Think of it like recording a video of your actions — except instead of video, it saves your clicks, typing, and mouse drags. Then, whenever you want, it repeats those exact steps for you.

**Example:** If you fill out the same web form every day, record yourself doing it once. From then on, one command replays the whole thing.

## How It Works (Plain English)

1. **Recording** — While the recorder runs, every click, keystroke, and drag is saved to a small file (JSON format) on your computer.
2. **Replaying** — The replayer opens that file and performs the same clicks and keystrokes in the same order.

Under the hood, it uses two free Python libraries:

- [`pynput`](https://pypi.org/project/pynput/) — listens to your mouse and keyboard while recording
- [`PyAutoGUI`](https://pyautogui.readthedocs.io/) — moves the mouse and types for you during replay

The scripts run in a terminal window. On Windows, that's **PowerShell** or **Command Prompt**. If you prefer clicking a Run button instead of typing commands, open the scripts in [Thonny](https://thonny.org/), a beginner-friendly Python editor.

## Safety Features Built In

Nobody wants a runaway robot moving their mouse. That's why:

- **Emergency stop:** During playback, move your mouse into the **top-left corner** of the screen. The replay stops instantly. (You can also slam it into any screen corner.)
- **3-second head start:** Both recording and replay wait 3 seconds after you press Enter, giving you time to switch to the window you're working in.

## Keyboard Shortcuts (During Recording)

| Key | What it does |
|-----|--------------|
| `F9` | Pause recording — useful when switching windows or getting organized. Press `F9` again to resume. |
| `F10` | Stop recording and save your file. (You can change this key in the script if you like.) |

## Getting Started

### Step 1: Install the Tool

First, make sure Python is installed ([python.org](https://www.python.org/downloads/)). Then install the two libraries the tool needs:

```bash
pip install pynput pyautogui
```

Next, get the tool. Either clone it with Git:

```bash
git clone https://github.com/christiankaye/PyAutoGUI-Recorder-Replayer.git
cd PyAutoGUI-Recorder-Replayer
```

Or download it as a ZIP, unzip it, and open the folder in PowerShell or Command Prompt (right-click inside the folder and choose "Open in Terminal").

### Step 2: Record Your First Task

Run:

```bash
python recorder.py recorded_actions.json
```

Then:

1. Switch to the window where you want to start recording. (You have 3 seconds.)
2. Do your task normally — click, type, drag, whatever you need done.
3. Press `F9` anytime you need to pause (e.g., to look something up), and `F9` again to continue.
4. Press `F10` when finished. Your actions are saved as `recorded_actions.json`.

### Step 3: Replay Your Task

Whenever you want to repeat those steps, run:

```bash
python replayer.py recorded_actions.json
```

Within 3 seconds, switch to the target window, and watch the tool go to work — repeating exactly what you recorded.

**Want it faster?** Play back at double speed:

```bash
python replayer.py recorded_actions.json --speed 2
```

(Change `2` to any number you like — `1` is normal speed.)

## Tips for Beginners

| Tip | Why it matters |
|-----|----------------|
| 🎯 **Switch windows fast** | Everything you do during recording gets captured — including accidental clicks. Switch to your target window right away. |
| ✏️ **Fix recordings by hand** | Open the `.json` file in any text editor. You can slow down the timing, fix typos, or add pauses. |
| 🖥️ **Don't like terminals?** | Open the scripts in [Thonny](https://thonny.org/) and click Run instead. |
| 🌍 **Real-world example** | The author uses this to fill out vehicle mileage and reimbursement forms on a company website (SAP). |

## Credits

Inspired by Yemdi's tutorial: [Automate Mouse Recording and Replay for Repetitive GUI Tasks](https://thethinkdrop.blogspot.com/2026/01/step-by-step-pyautogui-tutorial.html)
