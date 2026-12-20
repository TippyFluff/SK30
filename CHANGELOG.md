# SK30 changelog

Every version, newest first. The installers for the newest three are in `installer/`; older installers are removed.

## 1.0.10 (2026-12-20)
- **The app no longer makes the SK30 sleep early over 2.4G.** Its battery checks were making the SK30 fall asleep long before its sleep timer: with a check every minute it slept after about a minute, whatever the timer said. Over the 2.4G receiver the app now reads the battery only when the SK30 connects and right after you change its lighting or sleep timer, never on a timer or when you start typing again. Over the USB cable the battery refresh setting works as before.
- **The sleep timer goes to the keyboard as soon as you pick it**, like the lighting. There's no Send sleep timer button any more. If the SK30 is asleep over 2.4G, your choice is kept and goes to it after your next key press; if it isn't connected, as soon as it connects.
- **Sending the sleep timer changes only the sleep timer.** 1.0.9 rewrote the keyboard's whole settings block and set every setting it didn't know to 0; now everything else goes back exactly as the keyboard had it.
- **Replies are matched to the right part.** When the app had to send part of a command twice, the keyboard's extra answer could be taken as the answer to the next part. Each answer is now matched by its position.

## 1.0.9 (2026-12-19)
- **Works through the 2.4G receiver.** Plug in the receiver with the SK30's switch on 2.4G and the app connects by itself, like on the cable. Over 2.4G you can change the **lighting** (live) and the **sleep timer**, and the battery level shows in the top bar and the taskbar. The **startup picture still needs the cable**: the receiver has no channel for pictures, and the Screen page says so.
- If the SK30 has gone quiet over 2.4G (it stops answering after a while without typing), a lighting change is kept and goes to it after your next key press. If the receiver is plugged in but the SK30 isn't answering yet, the top bar says to press a key on it.
- With the cable and the receiver both plugged in, the app uses the cable.
- Bluetooth still can't change settings (Womier's own driver can't either).

## 1.0.8 (2026-12-18)
- **No Send bar at the bottom of every page.** Lighting already changes on the keyboard as you pick it (and a change made while unplugged goes over when the cable connects), so the bar wasn't needed. The two things that still wait for you each keep their own button: **Send to keyboard** on the Screen page for the startup picture, and **Send sleep timer to keyboard** in Settings, which now shows whether the sleep timer is on the keyboard yet.
- **Technical details** (what the app sent to the keyboard and what it answered) moved to **Settings > About**, with Copy details. It's still in the Send window too.
- **Screen page:** the extra keyboard picture under the editor is gone; the big screen preview stays.
- Home page text updated to match.

## 1.0.7 (2026-12-17)
- **Taskbar battery icon easier to read:** the % uses a blocky pixel font drawn on whole pixels, about twice as tall (10 px instead of about 6 px at 100% scaling) and sharp at every Windows scaling size (16, 20, 24 and 32 px). The tile is a slightly darker blue for more contrast; the level strip along the bottom stays.

## 1.0.6 (2026-12-16)
- **Wireless Connection Setups** now has its own box on the Keys page, under the key details, instead of a link inside the Fn list. The Fn + 1-4 notes scroll to it. It's still in How connecting works too.

## 1.0.5 (2026-12-16)
- New **Wireless Connection Setups** in How connecting works: pairing steps for Bluetooth (Fn + 1/2/3), the 2.4G receiver (Fn + 4) and the USB cable, from the SK30 manual. The Keys page links to it under Connection and from the Fn + 1-4 notes.

## 1.0.4 (2026-12-16)
- New **Keys** page: the SK30 on screen with what each key does on its own and with Fn held, from the SK30 manual: Bluetooth and 2.4G keys, backlight, light bar, screen on/off, factory reset and the knob, plus what the number keys do with Num Lock off. Click a key or a line in the list to see it. It shows the keyboard's built-in jobs only; changing keys comes later.
- The key between Esc and Backspace is shown as the Calculator key.

## 1.0.3 (2026-12-16)
- New **Battery cycles** card in Settings: charge cycles (100% of charge added = 1 cycle), times charged, full charges and battery used, with the date counting started and a Reset button. It's an estimate the app counts from the levels it reads (the keyboard doesn't report cycles); SK30 sees the battery while the cable is plugged in.

## 1.0.2 (2026-12-16)
- New **battery icon** in the taskbar: a blue SK30 tile with the % in white and the level as a green, orange or red strip along the bottom, so it can't be mixed up with PD75M Studio's green ring.

## 1.0.1 (2026-12-15)
- New **Theme** setting: Match Windows, Light or Black. Black is a true-black dark look; Match Windows uses it when Windows is in dark mode. The window and title bar follow the choice.
- **Updates** now has its own card in Settings, with Check for updates and the installed version.

## 1.0.0 (2026-12-15)
- First version, built from PD75M Studio 1.4.2's app shell, with the SK30's own protocol (Womier's web driver, checked on an SK30 with firmware 1.22).
- **Screen:** set the startup picture or GIF (240 × 135, up to the 139 frames the keyboard reports). Crop, zoom, text on top, animation speed, save as GIF.
- **Lighting:** 19 effects plus lights off, colour or rainbow, brightness, speed and direction. Changes go to the keyboard as you make them. On connecting, the app takes the keyboard's current lighting instead of overwriting it.
- **Sleep timer:** never, or 1 to 30 minutes. Read from the keyboard; sent with Send to keyboard, then read back to check.
- **Battery** level and charging, read over the cable, with a tray icon.
- USB cable only. Keys, macros, 2.4G and Bluetooth come later. No firmware, reset or clock commands.
