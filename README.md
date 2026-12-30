# HPDL: Handheld & Portable Display Lab

*Called GGXR Test Kit up to version 0.2.0. Same app, same page: existing installs update normally.*

Free display tests for monitors, gaming handhelds and XR glasses, on Windows and Android. It checks pixels, uniformity, colour, HDR, sharpness, motion, frame timing, field of view, touch and sound.

**[Download the latest version](../../releases/latest)** · [Install](#install) · [How to use it](#how-to-use-it) · [Source code](https://github.com/gamers-generation/ggxr-testkit-source)

![The Windows app's home screen, with the test list on the left and the Quick check button](images/windows-home.png)

## About this app

This app was created with the help of Claude Code for the display tests, comparisons and reviews on my YouTube channel, [Gamers' Generation](https://www.youtube.com/@gamers-generation). It is free and will remain free.

Any support, such as suggestions or donations, is graciously welcome:

- **Suggestions and bug reports:** [open an issue](../../issues).
- **Donations:** [Patreon](https://www.patreon.com/gamersgeneration) or a [YouTube channel membership](https://www.youtube.com/channel/UCG8MUJLalli2OqdWkHO5H9w/join).

## Screenshots

| Motion clarity settings | Sharpness chart |
|---|---|
| ![Motion clarity page with speed and background settings](images/windows-motion.png) | ![Sharpness chart with line pairs, text, greys and colours](images/test-chart.png) |
| **Geometry test** | **Android app** |
| ![Geometry grid with circles and overscan borders](images/test-geometry.png) | ![Android app showing the list of tests](images/android-tests.png) |

## Platforms

| Platform | Status |
|---|---|
| Windows 10 and 11 | Available |
| Android 8.0 or newer (phones, tablets and handhelds) | Available |
| Linux | Planned, no date yet |

## Install

All files are on the [latest release](../../releases/latest) page.

### Windows

Pick one:

| File | Best for |
|---|---|
| `HPDL-Lite-<version>.exe` (about 110 MB) | Trying it out. One file, nothing to install. |
| `HPDL-Lite-<version>.zip` (about 150 MB) | The same app as a folder. It starts faster. |
| `HPDL-<version>.zip` (about 1.2 GB) | PCs without internet. The test videos and music are included. |
| `HPDL-Setup-<version>.exe` (about 120 MB) | Installing it like a normal program, with automatic updates. |

1. Download the file. If it's a zip, right-click it and choose **Extract All**.
2. Open the Lite or Setup exe, or `HPDL.exe` in the extracted folder.
3. If Windows shows a blue "Windows protected your PC" box, click **More info**, then **Run anyway**. The next section explains why.
4. The Lite and Setup versions offer to download the test videos and music (about 1.1 GB). Choose **Later** to skip it; the pattern and motion tests work without it.

The Lite and Full versions keep everything in a `data` folder next to the app. To remove them, delete the folder.

### Why Windows shows a warning

The app isn't code-signed. A signing certificate is a recurring cost that this free project can't cover right now, so Windows lists the publisher as unknown. The [full source code](https://github.com/gamers-generation/ggxr-testkit-source) is public if you'd like to check it or build it yourself. Please only download the app from this page.

### Android

1. On your device, download `HPDL-<version>.apk`.
2. Open it. If Android asks, allow your browser or file manager to install unknown apps.
3. Tap **Install**. To update later, install the newer APK over the old one; your settings stay.
4. The app comes with a few test clips. To get the full set (about 1.1 GB), open the **Media** tab and choose **Download** under Public media pack.

To find out about new versions, use **Check for updates** under **More**. The app can also check each time it starts, if you turn that on.

The app isn't on Google Play. The release notes list the APK's checksum and signing certificate if you want to verify it.

## How to use it

1. Connect the screen or glasses you want to test.
2. On Windows, choose that screen under **Target** at the top. On Android, tests move to USB-C glasses or a monitor when one is connected.
3. Start with **Quick check** on Windows, a guided check of about 3 minutes, or pick any test from the list.
4. On Windows, press **Open test**. On Android, tap the test.
5. To leave a test, press **Esc**, or **Back** on Android.

A few things that help:

- **Swap displays** moves the running test to the other screen. The Windows shortcut is Ctrl+Shift+S.
- **Simple or Advanced:** the app starts in Simple. For more settings and filming tools, switch to Advanced at the top of **Menu** on Windows or the **More** tab on Android.
- **My media** lets you add your own videos and music to the players. Your files stay on your device.

### Controller

| Button | In a test | While a video or song plays |
|---|---|---|
| A | Tap or start | Play or pause |
| B / X | Next / previous pattern | Next / previous item |
| Y | Back | Back |
| Left or right stick | | Left and right: 1 second. Up and down: 10 seconds. |
| Select (View, - or Create) | Swap displays | Swap displays |
| Select + Start | Close | Close |

In menus, **A** selects and **B** goes back. You can change the buttons under **Controller**, in **Menu** on Windows or the **More** tab on Android.

The first time you use a controller, the app asks you to press A so it can tell Xbox and Nintendo layouts apart.

> **Photosensitivity:** some patterns flash. Tests that flash faster than 3 times a second show a warning first.

## Licence

The code is licensed under the GPL-3.0, and the source, including the Android app, is at [gamers-generation/ggxr-testkit-source](https://github.com/gamers-generation/ggxr-testkit-source). The HPDL and GGXR names, the GG logo and the crown are reserved by Gamers' Generation and aren't covered by that licence. The [test media](https://github.com/gamers-generation/ggxr-media/releases) has its own licences, listed in each pack's `LICENSES.json`.
