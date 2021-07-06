# Settings

### Exporting Settings

To export your current game settings, press the ```*``` key while ingame. A 'settings.json' file should've downloaded.

### Importing Settings

To import your settings, drag and drop the settings.json file over to the finesse.io window.

### Content of the settings.json file

```
{
  "keybinds": {
    "keyboard": {
      "KEY_DROP": "arrowup",
      "KEY_DOWN": "arrowdown",
      "KEY_LEFT": "arrowleft",
      "KEY_RIGHT": "arrowright",
      "KEY_CLOCK": "x",
      "KEY_COUNTERCLOCK": "z",
      "KEY_HOLD": "c"
    },
    "controller": {
      "KEY_DROP": 12,
      "KEY_DOWN": 13,
      "KEY_LEFT": 14,
      "KEY_RIGHT": 15,
      "KEY_CLOCK": 1,
      "KEY_COUNTERCLOCK": 0,
      "KEY_HOLD": 5
    }
  },
  "handling": {
    "SDR_VALUE": 1,
    "ARR_VALUE": 1,
    "DAS_VALUE": 12
  }
}
```

## Modifying Keyboard binds

To modify the keyboard binds, update the values in the `keybinds.keyboard` section of the `settings.json` file.

Special keys may need a special name, check the table below in case you need to bind any of those keys.
When Copy-Pasting the values, make sure to include the apostrophes.

| Key | setting value |
| --- | --- |
| Left/Right Control | "control" |
| Left/Right Shift | "shift" |
| Space | " " |
| Enter | "enter" |
| Escape | "escape" |
| Backspace | "backspace" |

Sample custom binds:

```
...
    "keyboard": {
      "KEY_DROP": "arrowup",
      "KEY_DOWN": "arrowdown",
      "KEY_LEFT": "arrowleft",
      "KEY_RIGHT": "arrowright",
      "KEY_CLOCK": "g",
      "KEY_COUNTERCLOCK": "f",
      "KEY_HOLD": " "
    }
...
```

## Modyfing Controller binds

To modify the controller binds, update the values in the `keybinds.controller` section of the `settings.json` file.

While most controllers use the same layout, it's possible that the same configuration will not work if you use a different controller. In which case you may need to check for the button-code of the button you pressed.

For this you can visit a website like [this one](https://gamepad-tester.com/) connect your gamepad and press the button you need. Then assign it to the `settings.json`.

The Value you're looking for is the button number, so when assigning your controller bindings it should look like this:

```
...
    "controller": {
      "KEY_DROP": 11,
      "KEY_DOWN": 12,
      "KEY_LEFT": 13,
      "KEY_RIGHT": 14,
      "KEY_CLOCK": 1,
      "KEY_COUNTERCLOCK": 0,
      "KEY_HOLD": 4
    }
...
```


### Modifying Game Settings

You can also modify the following handling options: DAS, ARR and SDR

### DAS

Delayed Auto-Shift: DAS refers to the delay(in number of frames at 60 FPS) before the Auto-Shifting occurs.

### ARR

Auto Repeat Rate: refers to the rate at which shifting automatically occurs.
If the value is -1, the piece will move against the wall immediately after shifting is triggered.
A change in direction will cause this to be reset.

### SDR

Soft-Drop Rate: refers to the rate at which the piece moves down one row.
If the SDR value is set to 0, the piece will move down every frame; if the value is set to -1 it will move instantly to the bottom.

Sample handling settings:

```
...
  "handling": {
    "SDR_VALUE": -1,
    "ARR_VALUE": -1,
    "DAS_VALUE": 6
  }
...
```

With these values, pieces will instantly hit the wall after DAS triggers, and will hit the bottom instantly after pressing down.