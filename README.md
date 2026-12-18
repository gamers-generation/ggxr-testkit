# GGXR Test Kit

A display and XR-glasses test kit for Windows by Gamers' Generation: test patterns, motion and timing tests, HDR and audio checks, made for testing monitors, handhelds and XR glasses.

## Download

Get the latest version from [Releases](../../releases). No install is needed: each download runs from the folder you put it in and keeps its settings, reports and media in a `data` folder next to the exe. To remove it, delete the folder.

- **Lite exe** (`GGXR-Test-Kit-Lite-<version>.exe`, about 110 MB): one file, double-click to run. It has no media inside and offers the media pack download on first start.
- **Lite zip** (`GGXR-Test-Kit-Lite-<version>.zip`, about 150 MB): the same app as a folder; it starts faster than the single exe. Unzip and run `GGXR Test Kit.exe`.
- **Full zip** (`GGXR-Test-Kit-<version>.zip`, about 1.2 GB): the app with the media pack inside, for PCs that should not download anything.

Lite and Full run the same tests. The media pack (test videos, HDR patterns, music) is about 1.1 GB and comes from [gamers-generation/ggxr-media](https://github.com/gamers-generation/ggxr-media/releases). Lite downloads it only when you click Download now. You can also say Later, which keeps the pattern and motion tests working, or point it at a folder with the pack.

**Installer (optional):** `GGXR-Test-Kit-Setup-<version>.exe` installs the app like any Windows program, for automatic updates. Installed copies keep their data in your user profile and can update themselves when "Check for app updates" is on.

The exe files aren't code-signed yet, so Windows SmartScreen may warn on first run: click "More info", then "Run anyway".

## Licence

The app's code is licensed under the GPL-3.0. The source code, including the Android app, is at [gamers-generation/ggxr-testkit-source](https://github.com/gamers-generation/ggxr-testkit-source). The GGXR name, the GG logo and the crown are reserved by Gamers' Generation and are not covered by that licence. The test media in the packs carry their own licences, listed in each pack's `LICENSES.json`.

Some patterns flash. Tests that flash faster than 3 times a second are behind a photosensitivity warning.
