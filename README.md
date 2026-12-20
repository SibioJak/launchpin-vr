# LaunchPin VR

# ⬇️ [DOWNLOAD LAUNCHPIN VR 2.1.1](https://github.com/SibioJak/launchpin-vr/releases/download/v2.1.1/LaunchPin.VR.Setup.2.1.1.exe)

One file, `LaunchPin VR Setup 2.1.1`. Run it and you're installing.
Older versions and release notes are on the
[releases page](https://github.com/SibioJak/launchpin-vr/releases).

**New here?** The illustrated
[Getting Started guide](https://claude.ai/artifact/AHdd3uE9Ab2fECjA8w2H4F)
walks you through the first run.

A VR front end for Visual Pinball X. Your whole table library sits on a
wall that surrounds you. Point at a table, pick it, and you're playing in
VR. Exit the table and you're back in the room. No headset off, no
desktop in between.

LaunchPin VR doesn't replace Visual Pinball; it drives it.

## What it does

- **Browse in VR**: your tables as cards on a curved wall, with filters,
  A–Z letters, favourites and recents. Gamepad, laser or mouse.
- **One-press launch** into VPX VR, with a loading screen while the table
  starts and a clean hand-back to the room when you quit.
- **Tournament Room**: World of Virtual Pinball challenges and PINemHi
  weeklies in one place: standings, your scores, the league. Live
  tournament tables get a glowing frame on the wall.
- **Score-safety check**: if a table didn't save its high scores (usually
  a table-script problem), LaunchPin tells you when you get back, so you
  don't chase a score that can't count.
- **Play stats** on the back of each card, and **Surprise me** to spin to
  a random table.
- **Hold D-pad right** to close everything, from inside VR.
- **Updates**: LaunchPin checks this repo's `version.json` at launch and
  tells you in the room when a newer version is out.

## New in 2.0

- Rebuilt from scratch: faster, leaner, more reliable hand-offs.
- About 70% less video memory for table art; on later starts the wall
  fills in under a second.
- VPX 10.9 ready: finds BGFX builds and prefers BGFX from 10.9 on.
- Rebuilt Tournament Room with full player names.
- Relit starfield, 3D keys, room sounds and controller buzz (all optional).
- Installs over 1.x and brings your settings along.

## What you need

- A Windows PC with Visual Pinball X set up for VR, and your tables.
- A PC VR headset (developed and tested on Quest over Virtual Desktop).
- Optional: PINemHi for personal and weekly boards, a World of Virtual
  Pinball account for the Tournament Room.

## Installing

It installs per-user, with no admin prompt, and the first run walks you
through setup one step at a time. The full manual is installed with the
app (Start menu → **LaunchPin VR Manual**).

**Windows or antivirus warnings:** LaunchPin isn't code-signed yet, and a
new release hasn't built up download "reputation", so:

- Windows SmartScreen may stop the installer once: **More info → Run
  anyway**.
- Some antivirus products block unsigned, rarely-downloaded files, even
  mid-download. This is a false positive; Windows Defender passes the
  installer. If yours blocks it, please
  [open an issue](https://github.com/SibioJak/launchpin-vr/issues) naming
  your antivirus and the threat name it shows, so it can be reported to
  that vendor.

## Bugs and feedback

Found something broken, or something that confused you? Open an issue
here: https://github.com/SibioJak/launchpin-vr/issues. That's the
fastest way to reach the developer, and it keeps every report in one
place. A screenshot and a sentence about what you were doing when it
happened help more than anything.

Some problems live in a table rather than in LaunchPin. The
[known table issues](KNOWN_TABLE_ISSUES.md) page lists the ones confirmed
so far, and what to do about them.

## Notes

LaunchPin VR is a one-person project, free. The source code lives in a
private repo; this repo is the public home for releases and the update
feed.
