# Pedal Librarian — test version

Pedal Librarian manages the presets of your MIDI pedals like a plugin: a photo of each pedal, the list of its presets
with their names and your notes, and one click to recall a preset on the pedal.

**[⬇ Download the latest version (zip)](https://github.com/JayLeelou/pedal-librarian-test/releases/latest/download/Pedal-Librarian.zip)**

All versions: [Releases](https://github.com/JayLeelou/pedal-librarian-test/releases).

## What you need

- macOS 14 (Sonoma) or later, on an Apple Silicon or Intel Mac.
- No pedal required: with no MIDI interface connected, the app sends nothing. You can explore everything safely.

## Install

1. Download the zip and double-click it to unzip.
2. Drag **Pedal Librarian** into your Applications folder.

## First launch (once)

This is a test version: it isn't signed by Apple, so macOS blocks it the first time. That's expected.

1. Double-click Pedal Librarian. macOS says it can't open it: click **Done** (or **OK**).
2. Open **System Settings › Privacy & Security**.
3. Scroll down to "Pedal Librarian was blocked…" and click **Open Anyway**. Confirm with your password.

On macOS 14 (Sonoma), right-clicking the app › **Open** › **Open** also works.

Plan B: open Terminal, paste this line and press Return.

```
xattr -dr com.apple.quarantine "/Applications/Pedal Librarian.app"
```

## The guided tour

On first launch, a two-minute tour walks you through the app, step by step. A few example presets are added to the
MOOD MKII so there's something to look at. To see it again: **Help › Guided tour**.
Keyboard: → or Return to go forward, ← to go back, Esc to close.

## If you have MIDI pedals

In the left column, choose the **Output** (your MIDI interface) and the pedal's **Channel**. "Find my pedal", in the
Output menu, makes it blink so you can check the wiring. The **MIDI log** (button at the top right) shows every message
sent. Writing to a slot on the pedal always asks for confirmation.

## Your data

Everything stays on your Mac, in `~/Library/Application Support/PedalLibrarian`. To start over, quit the app and delete
that folder.

## Give feedback

Open an [issue](https://github.com/JayLeelou/pedal-librarian-test/issues/new) or reply to whoever sent you the link,
even in rough notes:

- What was unclear, on first launch and during the tour?
- What did you try to do without success?
- A bug? Tell us what you were doing, and attach a screenshot (⇧⌘4).
- Would you use it with your pedals? For what?

## Good to know

This repository only holds the app to test, not its source code. The pedal photos belong to their manufacturers
(Chase Bliss, Hologram Electronics, Old Blood Noise Endeavors) and are only there to recognize the pedals in the app.
Test version: please don't redistribute it.
