<h1 align="center">Zsnes Win Portable - Self-Contained SNES Emulator for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-1668b0?style=flat" alt="Version 2026"></p>

<p align="center"><i>Zsnes Win Portable, no-install emulator, USB SNES gaming, retro console preservation, Windows retro gaming</i></p>

<p align="center"><img src="./assets/cover.png" alt="Zsnes Win Portable on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Windows Install Guide</h2>

<p align="center">
  <a href="https://albertkorkmaz.github.io/zsnes-win-portable/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A part-time retro game archivist who has kept a Zsnes Win Portable folder on a USB stick for about three years, using it to test SNES ROM dumps, verify save states, and run capture sessions on borrowed office machines.

## Opening question

> Q: What does a typical week with Zsnes Win Portable look like for you?

Most weeks I run it straight off the USB stick on whatever machine is free. The config file sits next to the executable, so my controller mappings and video settings follow me instead of living in the registry. I launch the emulator, load a ROM, and I am playing within seconds.

## On the workflow

> Q: How do you start a session?

I keep the Zsnes Win Portable folder at the drive root so paths stay short. I open the Config menu first and check the video mode, then load the ROM from the Game menu. Because nothing is installed, I can hand the stick to a colleague and their session looks exactly like mine.

> Q: What does the middle of a working session look like?

Lots of save states. I map F2 and F4 to quick save and load, and I lean on the rewind-style state stack when I am chasing a bug in a ROM hack. I also toggle the cheat search panel in Zsnes to confirm a patch actually changed the memory values I expected.
​
> Q: How do you wrap up and hand work off?

I hit Save State on a dedicated slot, then copy the .zs* save folder and the config file with the ROM set. Since the whole folder is portable, delivery is just a zip. No installer, no leftover registry keys, and the recipient opens Zsnes and resumes from the same slot.

## Hot takes

| Topic | Hot take |
|---|---|
| Save states | worth learning early |
| Cheat search | underrated for QA |
| Scanline filters | best kept at defaults |
| Keyboard controls | fine for testing |
| Registry installs | never missed |

## Closing question

> Q: What would you tell someone starting with Zsnes Win Portable today?

Set a dedicated save-state directory inside the portable folder on day one. It keeps saves, config, and ROMs together, so a backup is one copy operation. Everything else, including video mode and input mapping, can wait until you actually need it.
​
## Notes

Zsnes Win Portable is an unofficial portable repackaging of the ZSNES emulator; ZSNES and SNES are referenced for identification only. ROMs are not included and must be sourced legally by the user. Behavior can differ between builds, so verify against the version you hold.

<!-- m:204a58d56a -->

