# IBT Converter

IBT Converter is a tool that watches your iRacing telemetry folder and converts every new `.ibt` file into MoTeC i2
files (`.ld` + `.ldx`) as soon as iRacing has finished writing it.

![IBT Converter](Images/IBT_Converter_UI.png)

## Download

Download the latest release [here](https://github.com/GTrs-Toche/IBT-Converter/releases/latest) (Windows 64-bit, no installation needed).

## Features

- Converts to MoTeC, CSV or both
- UTF-8 compatible (since iRacing 2027 Season 1)
- ISO-8859-1 compatible
- Degree conversion (since iRacing 2027 Season 1)
- Lap and In Lap times (32-bit float) are rounded to the millisecond for MoTeC (not truncated)
- Out Lap time is calculated from the telemetry (as iRacing does not record an official time for it)
- Keeps iRacing's original sample rates in MoTeC (60 Hz and 360 Hz)
- Preserves the original order of iRacing's car setup data
- Metric or Imperial units
- iRacing time (UTC) or local time
- Manual scan, at an interval, or off
- Auto Enable Telemetry (no keybind needed)
- Drop Zone to drag and drop `.ibt` files manually
- Light or dark mode for the interface
- Starts with Windows and minimized in the tray
- Check for Updates (once at launch, can be turned off)

## Notes

- Only tested on road tracks (not tested on ovals).
- IBT Converter is not digitally signed (code signing certificates are costly for a free tool), so the first time you
  run it, Windows may show a "Windows protected your PC" warning (Microsoft Defender SmartScreen). Click
  **More info**, then **Run anyway**. This only happens once.
- IBT Converter creates its settings file in `%APPDATA%\IBT Converter\IBT_Converter_Settings.json`.
- IBT Converter **never deletes, moves or replaces** your telemetry files.
- iRacing's 2027 Season 1 build writes its session data in UTF-8. IBT Converter reads both the new and the older
  files; you do not need to change `irsdkUTF8SessionString` in iRacing's `app.ini`.
- This project is highly inspired by Patrick Moore's [Mu](https://github.com/patrickmoore/Mu), which is no longer
  developed.

## Requirements

- Windows 10 (version 1903 or later) or Windows 11, 64-bit

## Terms of use

IBT Converter is free for personal use. You may not sell, redistribute or modify it. It is provided as is, without
warranty of any kind. Use it at your own risk.


IBT Converter is a personal project, not affiliated with or endorsed by iRacing.com Motorsport Simulations or
MoTeC Pty Ltd. iRacing and MoTeC are trademarks of their respective owners.
