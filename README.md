Português: [README.pt.md](README.pt.md)

<p align="center"><img src="assets/logo.svg" width="96" alt="Almighty CallScribe"></p>

# Almighty CallScribe

**Record, transcribe and summarise online meetings.** A Windows tray app transcribes calls on the computer itself; only the text goes to the summary provider.

Windows 10 and 11 · Audio stays on the computer · Free for personal use

## Screenshots

![The Status page](docs/screenshots/en/status.png)
![The meeting overlay](docs/screenshots/en/overlay.png)
![A summary](docs/screenshots/en/meetings-summary.png)

## What it solves

Calls leave no time for notes. CallScribe records each meeting and writes the transcript, decisions and tasks afterwards.

## How it works

1. A meeting app (Teams first) using the microphone starts the recording.
2. The microphone ("Me") and system audio ("Others") are saved apart.
3. While the computer is idle, audio is transcribed locally in Portuguese or English.
4. The transcript, never the audio, is summarised and archived as Markdown.

## Features

- **Automatic:** starts and stops with the call.
- **Two voices:** "Me" and "Others" labelled.
- **Summaries:** Portuguese and British English.
- **Idle processing:** pauses when the computer is used.
- **Own folder:** opens as an Obsidian vault.
- **Crash safe:** at most one second lost.

## Privacy and data

- By default the audio and the transcription stay on the computer.
- With a key set, transcript text, meeting title and names go to the summary provider.
- Cloud copy is optional and off by default, audio included. Once on, it copies transcripts, summaries and notes.
- A daily update check on GitHub (can be disabled). A new version is installed by itself at a quiet moment; the switch **Install by itself** in **About** turns this off, and then installing needs a click.
- A stored GitHub token is never sent to public releases.
- Transcription files are downloaded on first use.
- Keys are kept in Windows Credential Manager.

## Languages

The interface lives in plain language files. Anyone can add a missing language without changing the application. See [Add a language](docs/manual.md#add-a-language).

## Notice

Other people are recorded. Recording people requires their consent. Inform all participants and obtain their consent before recording.

## Get it

Download `CallScribe-Setup-<version>.exe` from the [latest release](https://github.com/pmsnascimento/almighty-callscribe/releases/latest) and run it.

Quick start: add a provider key in **Settings** and join a call.

Manual: [English](docs/manual.md) · [Português](docs/manual.pt.md).

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](LICENSE).

## Technical details

C# · Python · on-device speech recognition · GPU or CPU
