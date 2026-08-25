# AutoMessageAI releases

Download links and the automatic-update feed for **AutoMessageAI**, a Windows
tray application that improves selected text using the Codex CLI.

This repository contains published builds only. The source code lives in a
separate private repository.

## Install

Download `AutoMessageAIApp-win-Setup.exe` from the
[latest release](https://github.com/alvinvuai/AutoMessageAI-releases/releases/latest)
and run it. It installs for the current user and needs no administrator rights.

Windows SmartScreen will warn that the publisher is unknown, because these builds
are not yet code-signed. Review the download location before choosing
**More info -> Run anyway**.

## Updates

Once installed, AutoMessageAI updates itself from this repository. It checks
shortly after startup and once a day after that, downloads only the changed
parts of a release, and installs them the next time you exit the application.

Automatic updates can be turned off in **Settings -> Updates**.

## Portable

`AutoMessageAIApp-win-Portable.zip` runs without installing. Portable copies do
not update themselves; download a newer ZIP instead.
