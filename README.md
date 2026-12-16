# SK30

Windows app for the Womier SK30 keyboard: the screen's startup picture or GIF, lighting, the sleep timer and the battery level, over the USB cable.

It's a separate app from PD75M Studio (own install folder, app ID and updates) and talks to the SK30 with the same commands as Womier's own web driver.

The app updates itself from this page: Settings, Updates, or the Update button in its sidebar.
The installer is stored in `installer/<version>/` in parts, because GitHub refuses files over 100 MB. `latest.json` names the newest version.
Every installer is signed with the "SK30 (TippyFluff)" key (thumbprint E56DAE43B5213D7B1AAC05A427BB2BF4D1630E25); the app only installs updates signed with it.
Only the newest version and the two before it are kept here. Every version is listed in `CHANGELOG.md`.
