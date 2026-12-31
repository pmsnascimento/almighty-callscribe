# Almighty CallScribe

## Short description

Records online meetings and writes the transcript and a summary on a Windows computer.

## Description

In a day full of calls it is hard to listen, think and take notes at the same time, and later nobody remembers who decided what. CallScribe detects when a meeting app (Teams first) uses the microphone and records the meeting. Later, while the computer is idle, it writes the transcript and a summary.

## Features

- Recording starts and stops by itself with the meeting.
- Transcript in Portuguese or English, made on the computer.
- Summaries in European Portuguese and British English, with decisions, action items, open questions and minutes.
- Processing runs while the computer is idle and stops when it is used.
- Notes are Markdown files in a local folder, ready to open as an Obsidian vault.
- A crash or power cut loses at most one second of audio.
- Optional copy to Google Drive, OneDrive, Dropbox, WebDAV or any folder.
- In one window: summary providers and keys, cloud copy, microphone check, problem report, settings export and import, extra languages, light and dark theme.
- If summaries cannot be made, recording and transcripts go on.

## Privacy

- By default the audio stays on the computer. It leaves only when the cloud copy of audio is turned on (off by default).
- Once a key is set, the transcript text goes to the summary provider by itself. Audio is not sent.
- The application checks GitHub for a new version once a day. This can be switched off. A new version is installed by itself at a quiet moment (nothing recording or waiting to be processed); the switch "Install by itself" is in About.
- Speech and voice files are downloaded the first time they are needed.
- A problem report is never sent by the application.
- Keys are kept in Windows Credential Manager.
- Recording people requires their consent. Inform all participants and obtain their consent before recording.

## Requirements

- Windows 10 or 11, with a microphone. No administrator rights needed.
- Internet for the first download of the speech recognition files and for summaries.
- A key from a summary provider.
- A graphics card is used when it works, but is not required.
- Free for personal use. Commercial use, copying and reverse engineering are not allowed.

## What's new in 0.9.26

- The core started by the window now reports that it started well, so old update copies are cleaned and the next automatic update no longer rolls back.
- The automatic update first closes the window and the core of the installation. With the window open, the installer could not close it and the previous version was restored. The restore stops only the programs of this installation.

## What's new in 0.9.25

- Updates install by themselves at a quiet moment (nothing recording or queued), with a percentage and a switch in About.
- The installer is held and its signature is checked again right before it runs; the suite reserve certificate is accepted.
- A stored GitHub token is never sent to public releases.

## What's new in 0.9.24

- Status page: "Latest meeting" card with the short version and a "Read aloud" button.
- Meetings: "Open folder"; while the voices are separated or names are looked for, the page says so and refreshes by itself.
- Monitoring: line chart of CPU, memory, disk and I/O (live, 1 h, 24 h, 7 d), values on hover and "Clear history".
- About: README, Releases and Apps buttons, "Copy info" and the licence line.

## What's new in 0.9.23

- Cloud page: client secret field (Google), a Test button for every service and a step-by-step guide.
- Export, import and reset of the settings, add a language file, "Export English", "Process now" and "Open folder".

## What's new in 0.9.22

- Summary providers and keys, cloud copy, microphone check and problem report are now in the main window.
- The Theme setting works: light, dark or follow Windows.
- Meeting states and the transcript tab are translated.
- The sound levels of the meeting window show on a computer set to Portuguese, and cut off or white boxes are fixed.

## What's new in 0.9.21

- The sound levels of the meeting window show on a computer set to Portuguese.
- Cut off buttons, dates, lists and names are fixed.
- The manuals have new pictures, and describe what leaves the computer and when.
