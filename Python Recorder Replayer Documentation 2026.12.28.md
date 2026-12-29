# Python Recorder and Replayer

*Updated 2026-12-28*

`recorder.py` records your mouse and keyboard into a JSON file. `replayer.py` plays that file back. Run either script in Thonny to open its window.

Install once:

```
pip install pynput pyautogui
```

## Recording (recorder.py)

1. Choose where to save (default: `recorded_actions.json`), then click **Start**.
2. Recording begins after a 3-second countdown.
3. Press **F9** to pause or resume. Press **F10**, or click **Stop**, to stop and save.

Clicks on the recorder window are not recorded.

## Replaying (replayer.py)

1. Click **Browse** and choose a JSON file.
2. Click **Play**. Replay begins after a 3-second countdown.
3. Click **Stop** to end early.

> **Emergency stop:** move the mouse to the top-left corner of the screen.

| Setting  | What it does                                                        | Default |
|----------|---------------------------------------------------------------------|---------|
| Speed    | Speeds up `wait` actions and typing intervals. 2 = twice as fast.   | 1.5     |
| Interval | Seconds between actions.                                            | 0.02    |

Command line (optional):

```
python replayer.py my_actions.json --speed 1.5 --interval 0.02
```

## The action file

The file is a list of actions, one per line. Steps run from top to bottom.

```json
[
    {"type": "click", "x": 412, "y": 305, "button": "left"},
    {"type": "type", "text": "Hello World"},
    {"type": "hotkey", "keys": ["ctrl", "s"]}
]
```

| Action        | Example                                                                         | Notes |
|---------------|---------------------------------------------------------------------------------|-------|
| `click`       | `{"type": "click", "x": 412, "y": 305, "button": "left"}`                       | `button`: `left`, `right`, or `middle` |
| `drag`        | `{"type": "drag", "x1": 10, "y1": 10, "x2": 300, "y2": 300, "button": "left"}`  | Drags from (x1, y1) to (x2, y2) |
| `type`        | `{"type": "type", "text": "Hello World"}`                                       | Optional `"interval"`: seconds between characters, e.g. `0.05` |
| `hotkey`      | `{"type": "hotkey", "keys": ["ctrl", "c"]}`                                     | Presses the keys in order, then releases them. One key works too: `["enter"]` |
| `wait`        | `{"type": "wait", "seconds": 2}`                                                | |
| `comment`     | `{"type": "comment", "text": "Log in"}`                                         | Does nothing. Use it to label steps. |
| `key_press`   | `{"type": "key_press", "key": "shift"}`                                         | Holds one key down |
| `key_release` | `{"type": "key_release", "key": "shift"}`                                       | Lets go of one key |

The recorder saves `key_press` and `key_release` only when a key is held during a click or drag, such as Shift+click.

### Common key names

`ctrl` `shift` `alt` `win` `enter` `tab` `space` `backspace` `delete` `esc`
`up` `down` `left` `right` `home` `end` `pageup` `pagedown` `f1` … `f12`

Letters, numbers, and symbols are written as themselves: `"a"`, `"1"`, `"-"`. See the [full list of key names](https://pyautogui.readthedocs.io/en/latest/keyboard.html#keyboard-keys).

## Editing tips

- Every line except the last action ends with a comma.
- To fix a typo, edit the `text` of a `type` action.
- To slow down one step, add `{"type": "wait", "seconds": 1}` before it.
- Coordinates are screen pixels. Recordings replay correctly only with the same screen resolution and window positions as when recorded.
- If the file has a mistake, the replayer names the action or the line and column.
- Older recordings (with `time` values or `Key.shift` style names) still play.
