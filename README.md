# Bellfall

A marble run that plays music, floating in your own room. Made for PICO's spatial platform with the PICO Spatial SDK.

**[Download bellfall-1.0.apk](https://github.com/Xizilion/bellfall/releases/download/v1.0/bellfall-1.0.apk)** (31 MB)

## Install

You need the official PICO emulator (tested on 6.3.1) or a device running the PICO Spatial platform. Bellfall has only been tested in the emulator so far.

```
adb install bellfall-1.0.apk
adb shell am start -n com.bellfall.app/.platform.LaunchActivity
```

In the emulator, use eye and hand mode: point with the mouse to look, click to pinch, and click and drag to carry. Press **?** in any room for help.

The app needs no account and works offline.

## Check the file

SHA-256: `6ebb64cc8ac3b2e22b3077db7d43ec63ddb3b5a4861b5054f4954662b27cccac`

## About

Entry for Build with AI - PICO Space Program. Built by directing one AI coding agent: Claude Code, running Claude Opus 5.6.

This repository only holds the installable app. The source code is not published here.

Melodies: Frère Jacques, Au clair de la lune and Twinkle, Twinkle (traditional), Ode to Joy (Beethoven). All sounds were made for this app.
