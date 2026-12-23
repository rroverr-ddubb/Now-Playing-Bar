# Now Playing Bar

A small floating bar for Windows 10/11 that shows the album art, title and artist of the current song.

## Features

- Previous, play/pause and next buttons
- Drag it anywhere, with five renamable saved positions
- Themes, including Windows 7 style Aero and a scrolling album art background
- Custom picture, GIF or video backgrounds with your choice of text color
- Separate background and text opacity

Right-click the bar to open settings.

## Run from source

Needs Python 3.9 or newer.

```
py -m pip install -r requirements.txt
py now_playing_bar.py
```

## Build an EXE

```
py -m pip install pyinstaller
py -m PyInstaller --onefile --noconsole --collect-all winrt --name NowPlaying now_playing_bar.py
```

The EXE is created in the `dist` folder.

## Notes

- Works with players that appear in the Windows media controls.
- Settings are saved in `now_playing_settings.json` next to the script or EXE.
- While Aero blur is on, the bar is hidden from screenshots and screen sharing.
