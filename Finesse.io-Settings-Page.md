# Settings

### Exporting Settings

To export your current game settings, press the ```*``` key while ingame. A 'settings.json' file will be downloaded.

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
      "KEY_CLOCK": "keyx",
      "KEY_COUNTERCLOCK": "keyz",
      "KEY_HOLD": "keyc"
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

To check what is the key code for your specific key, open the game window and press 'F1' this will enable inputs to be shown on screen.

There are a couple of keys which cannot be bound because they're used for toggling game settings and these are:

| Key | Code | Use |
|---|---|---|
| / | numpaddivide | Cycle between Game Modes |
| * | numpadmultiply | Export Settings |
| - | numpadsubtract | Toggle showing the ghost piece |
| + | numpadadd | Toggle "master" mode |
| F1 | f1 | Toggle input display |
| F2 | f2 | Toggle "Retry on Finesse Fault" |
| F5 | f5 | Refresh page |
| F12 | f12 | Open the developer console |

Sample custom binds:

```
...
    "keyboard": {
      "KEY_DROP": "arrowup",
      "KEY_DOWN": "arrowdown",
      "KEY_LEFT": "arrowleft",
      "KEY_RIGHT": "arrowright",
      "KEY_CLOCK": "keyg",
      "KEY_COUNTERCLOCK": "keyf",
      "KEY_HOLD": "space"
    }
...
```

## Modyfing Controller binds

To modify the controller binds, update the values in the `keybinds.controller` section of the `settings.json` file.

While most controllers use the same layout, it's possible that the same configuration will not work if you use a different controller. In which case you may need to check for the button-code of the button you pressed.

In order to check the value you should assign to a specific binding, open the game window then press 'F1', this will enable inputs to be shown on screen. 
Now press the button you want to bind, and write the value in the settings.json file. Your controller bindings it should look like this (depending on your controller, these values may be different):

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