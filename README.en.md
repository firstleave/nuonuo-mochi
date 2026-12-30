<p align="center">
  <img src="images/hero.webp" width="560" alt="The pet drumming on a desktop stage framed by a rainbow spectrum and ring lights">
</p>

<h1 align="center">Nuonuo Mochi · A little pet on your desktop</h1>
<p align="center"><strong>糯糯团子 · 桌面有只小宠物</strong></p>

<p align="center"><a href="README.md">中文</a> · <strong>English</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4" alt="Windows">
  <img src="https://img.shields.io/badge/version-0.4.49-blue" alt="version">
</p>

<p align="center">
  <a href="https://github.com/firstleave/nuonuo-mochi/releases/latest"><strong>⬇ Download the latest version (Windows x64)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://pet.stormyz.cn">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/firstleave/nuonuo-mochi/releases">All releases</a>
</p>

---

It lives on your Windows desktop: peeking over the edge of a window, drumming along while you type, curling up to sleep when you leave it alone.
When music starts playing, it climbs onto a desktop stage and plays the drums, with lights and a spectrum that follow the beat.

<p align="center">
  <img src="images/pet-nuonuo.png" width="200" alt="Nuonuo Mochi">
</p>

## Download and install

1. Open [Releases](https://github.com/firstleave/nuonuo-mochi/releases/latest) and download `Nuonuo-Mochi-0.4.49-windows-x64.zip` (about 57.5 MB)
2. Extract it into any folder (avoid system folders)
3. Double-click `Nuonuo Mochi.exe` — no installation needed

## First run: Windows shows “Windows protected your PC”

This build is **not code-signed**, so Windows blocks it once: the dialog says “Windows protected your PC” and the publisher shows as “Unknown publisher”. It means “this app has no trusted publisher signature”, not “a virus was found”.

Three clicks to allow it:

1. Click “More info”
2. Click “Run anyway”
3. Later launches start without the prompt (Windows remembers the choice on this machine)

**Check that the file is intact**

Compare the SHA-256 from the release page with the ZIP you downloaded:

```powershell
Get-FileHash .\Nuonuo-Mochi-0.4.49-windows-x64.zip -Algorithm SHA256
```

If the hashes match exactly, it is the original package. The same hash is printed on the download page (https://pet.stormyz.cn/downloads).

**What is inside the ZIP**

Just two files: `Nuonuo Mochi.exe` and `nuonuo-mochi-release.json`. No installer, no registry writes, no service, no admin rights — unzip to run, delete the folder to uninstall.

**Still blocked**

- Right-click the ZIP → Properties → check “Unblock” before unzipping, to clear the “downloaded from the internet” mark.
- On company machines with group policy (“only signed apps may run”), IT has to allow it; the client cannot bypass that.
- The only way to remove the prompt entirely is a paid Windows code-signing certificate; a future release may add it.
To update, extract the new version over the old folder; your settings are kept.

## What it does

| | |
|---|---|
| <img src="images/feature-edge.webp" width="380"> | **Desktop company**<br>It peeks over window edges, wanders your desktop, follows the mouse with its eyes and rests when idle. Drag it somewhere else, or pick **Pin** from the right-click menu to keep it beside your workspace. |
| <img src="images/feature-typing.webp" width="380"> | **Typing and instruments**<br>You type, it moves. The pet reacts to keyboard and mouse action; keyboard sounds can be adjusted or muted. For music there is a star-key piano that loads scores or your own MIDI files. |
| <img src="images/feature-concert.webp" width="380"> | **Music performance**<br>Play music and it takes the stage: a small desktop stage or a full-screen show, with spotlights, beat rings and a spectrum that react to the song. You can also use a stage you built yourself. |
| <img src="images/feature-weather.webp" width="380"> | **Weather and desktop effects**<br>Add some weather to your desktop — rain, clouds and wind — or pick a visual effect from the right-click **Effects** menu. |
| <img src="images/feature-feeding.webp" width="380"> | **File feeding**<br>Drag a file to its mouth and watch it open, chew and swallow. The file goes to the system recycle bin, which makes tidying up a little more fun. |
| <img src="images/feature-live.webp" width="380"> | **Live stream interaction**<br>Your viewers comment, the pet performs. Once a live platform is connected, follows, gifts and chat messages can trigger actions, and workshop events can bind keywords to specific moves. |
| <img src="images/feature-face.webp" width="380"> | **Camera face tracking**<br>Blink, open your mouth, turn your head — the pet copies you. Works with 2D and 3D pets, using a physical camera or an OBS virtual camera, with adjustable sensitivity. Video is processed locally only. |
| <img src="images/feature-game.webp" width="380"> | **Punching bag**<br>Pick **Punching bag** from the right-click menu for a small desktop stress-relief game: swap props and watch the pet's exaggerated faces and escape moves. |
| <img src="images/feature-tools.webp" width="380"> | **Desktop tools**<br>More than company: notepad, alarm, water reminder, sit-too-long reminder and scheduled shutdown. |

## Demo

An 84-second demo (desktop company, typing, music performance, file feeding, live interaction) is on the website homepage: https://pet.stormyz.cn

## Tutorials: build your own pet

A pet is something you can make yourself — one drawing, or a rigged 3D model, plus a stage.

> Tutorials are available in both Chinese and English; each page links to the other language.

| Tutorial | What it covers |
| --- | --- |
| **[2D Workshop guide](docs/tutorial-2d.en.md)** | Import a drawing, place the 16 anchors, keyframe actions, particles and sounds, event triggers, dance binding, clip sequencing — all seven tabs |
| **[3D Workshop guide](docs/tutorial-3d.en.md)** | Import a rigged FBX / GLB, align the model, animation clips, bone transform fixes, chat-keyword binding, bone mapping, action sequencing, effect anchors |
| **[Stage Workshop guide](docs/tutorial-stage.en.md)** | Base stage, audience and screens, smoke, lights, props, fireworks, falling petals and bubbles, beams and ripples, spectrum — nine tabs |
| **[Live integration guide](docs/tutorial-live.en.md)** | Install and pair the browser helper, what each of the nine live platforms can read, binding chat keywords to actions, troubleshooting and privacy |

| <img src="images/workshop-2d.png" width="300"> | <img src="images/workshop-3d.png" width="300"> | <img src="images/workshop-stage.png" width="300"> |
| --- | --- | --- |
| 2D workshop | 3D workshop | Stage workshop |

Finished pets can be packed into a `.pet` file — double-click it and the app imports it, handing it to the instance that is already running.

## Requirements

- Windows 10 / 11, 64-bit
- A working audio output (music performances follow what the system is actually playing)

## FAQ

**Why doesn't it react to my music?**
The pet only performs when audio is actually reaching the output device. Make sure nothing is muted, the output device works, and the music is really playing through the system sound card.

**How do I quit?**
Right-click the tray icon → Quit.

**Is the download a virus? Why did my antivirus flag it?**
The executable is unsigned, so some antivirus products flag "unsigned + brand new file" heuristically rather than because of a specific behaviour. Verify the ZIP against the SHA-256 on the release page (a match means it is the original package), or run it through VirusTotal yourself. If you want to be extra careful, try it in a VM first.

**How do I change the pet?**
Open the workshop from the right-click menu, download one from the pet store, or simply double-click a `.pet` file.

**What happens if I launch it twice?**
The app is single-instance: the second launch brings the existing window to the front instead of starting another process.

**Where are my settings?**
`%APPDATA%\Godot\app_userdata\DesktopPet`. Deleting that folder removes everything.

## About this repository

This repository contains the download page and demo images only — **no application source code**.
The release asset is the official Windows build; prefer downloading from here or the website, since builds from other sources cannot be verified.

---

Website: https://pet.stormyz.cn
