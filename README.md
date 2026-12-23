# Now Playing Bar

A small floating bar for Windows 10 and 11 that shows the album art, title and artist of the song you're playing, with playback buttons and an equalizer.

It works with players that show up in the Windows media controls, such as Spotify and most web browsers.

## Install

### Option 1: Download the app

If this repository has an EXE under **Releases**, download `NowPlaying.exe`, put it in a folder such as `Documents\NowPlaying`, and double-click it. You don't need Python.

Windows may warn you because the app isn't signed. Only continue if you downloaded it from this repository and you trust it.

### Option 2: Run the Python script

1. Install [Python](https://www.python.org/downloads/windows/) 3.9 or newer. If the installer offers **Add python.exe to PATH**, tick it.
2. On this page, click **Code**, then **Download ZIP**, and extract the ZIP.
3. Open the extracted folder, click the address bar, type `cmd` and press Enter.
4. Install what the app needs (only once):

   ```
   py -m pip install -r requirements.txt
   ```

5. Start it:

   ```
   py now_playing_bar.py
   ```

Keep that terminal window open while you use the bar.

## How to use it

Play some music, and the bar appears near the top of your screen.

| To do this | Do this |
| --- | --- |
| Play, pause or change track | Click the buttons on the bar |
| Move the bar | Drag it with the left mouse button |
| Open settings | Right-click the bar |
| Close the app | Right-click, then **Quit bar** |

## Settings

- **Theme and size:** includes Aero (Windows 7 style glass), Album Scroll (drifting album art) and several plain colors.
- **Opacity:** separate sliders for the background and for the text, art and buttons.
- **Show or hide:** album art, artist name, playback buttons and equalizer.
- **Lock position:** stops accidental dragging.
- **Saved positions:** five spots you can rename. Move the bar, click **Save**, and click **Load** to return to it.
- **Custom theme:** click **Import file...** to use a picture, GIF or video (silent) as the background, and **Text color...** to choose the text color.
- **Equalizer colors:** pick a left and right color, and the bars blend between them.

## Good to know

- **The bar is missing from screenshots:** this is expected while **Aero blur** is on. Turn it off to show the bar in screenshots and screen sharing.
- **The equalizer reacts to all PC sound**, not just music. It listens to your default speakers or headphones, not your microphone, and records nothing.
- **The equalizer stays flat:** check that sound is going to your Windows default output device, then wait a few seconds.
- **Nothing playing:** some players don't report to Windows. Check whether your song appears in the Windows volume or media controls.
- **Your settings** are saved in `now_playing_settings.json`, next to the app.

## Start with Windows (EXE only)

Press **Win + R**, type `shell:startup`, press Enter, and put a shortcut to `NowPlaying.exe` in the folder that opens.

## Build the EXE yourself

From the folder containing the script:

```
py -m pip install -r requirements.txt pyinstaller
py -m PyInstaller --onefile --noconsole --collect-all winrt --collect-all pyaudiowpatch --name NowPlaying now_playing_bar.py
```

The app is created at `dist\NowPlaying.exe`.
