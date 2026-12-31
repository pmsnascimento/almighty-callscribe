# Almighty CallScribe: user manual

The summary and install steps are in the [README](../README.md). A Portuguese version is in [manual.pt.md](manual.pt.md).

> **Consent notice:** the application records the voices of other people. Recording people requires their consent. Inform all participants and obtain their consent before recording.

## What it does and how it works
CallScribe detects when a meeting application uses the microphone and records the microphone ("Me") and the system audio ("Others") separately. While the computer is idle, the audio is transcribed locally. The transcript is then summarised by a provider of choice and archived in Markdown files, with decisions, tasks and open questions. By default the audio stays on the computer; only the transcript text goes to the summary provider, and only once a key is set.

## First steps

1. Download `CallScribe-Setup-<version>.exe` from the [latest release](https://github.com/pmsnascimento/almighty-callscribe/releases/latest) and run it (no administrator rights needed).
2. CallScribe starts with Windows. Its icon is in the tray.
3. Click the icon, open **Settings** and, under **Summary providers**, press **Edit** and paste the key of the provider (see [Summary providers and keys](#summary-providers-and-keys)).
4. Join a Teams call. The dot of the icon turns red and recording starts by itself. When the call ends, the meeting is saved. After 2 minutes without use of the computer, it is transcribed and summarised.

## Tray icon
The icon is five blue bars with a dot in the corner. The dot shows the state.

| State | Dot | Meaning |
|---|---|---|
| Ready | green | Listening, no meeting detected |
| Recording | red, pulsing, moving bars | Recording a meeting |
| Processing | blue, moving bars | Writing transcripts and summaries |
| Paused | yellow | Work is waiting because the computer is in use, or the recording is paused |
| Attention | yellow | Something does not work (the Status page says what) |
| Core not running | grey | The part that records does not answer |

![The states of the tray icon](screenshots/en/tray-icons.png)

Hover the icon to read the state. Click it (or menu **Open Almighty CallScribe**) to open the window. The menu shows the state and has **Open Almighty CallScribe**, **Settings** and **Quit**.

![The tray menu at rest](screenshots/en/tray-menu.png) ![The tray menu while recording](screenshots/en/tray-menu-recording.png)

## During a meeting
A small window shows the live level of the meeting sound and of the microphone, and the time. It offers the choice of what to record and which microphone, and the buttons to pause, mute and stop. It can be dragged to another place.

![The meeting overlay](screenshots/en/overlay.png)

## The window
The pages are Status, Meetings and Cloud, and at the bottom Settings, Monitoring and About. A **?** explains a setting. The **Theme** setting (About) chooses light, dark or the Windows theme.

**Status** shows the state, the meeting being recorded and how many meetings wait to be processed. **Record** and **Stop** control a recording by hand. **Check microphone** shows a live level for every microphone: the bar that moves while speaking is the one with sound, and **Use** selects it. Nothing is recorded. **Process now** does the waiting work without waiting for the computer to be idle, and **Open folder** opens the library.

![The Status page](screenshots/en/status.png) ![The Status page in the light theme](screenshots/en/status-light.png)

![Check microphone](screenshots/en/mic-check.png)

The sound sources can also be changed here while recording.

![The Status page while recording](screenshots/en/status-recording.png)

**Meetings** finds a meeting and shows its transcript and summaries. The title, the text and the names can be corrected: a click on a name in the transcript changes it in every line. **Reprocess** separates the voices again with the number of people given.

![A transcript in the Meetings page](screenshots/en/meetings.png)

**Settings** holds startup, recording, meeting detection, transcription, summaries, summary providers and library.

![Settings: startup and recording](screenshots/en/settings-general.png)

![Settings: transcription](screenshots/en/settings-transcription.png)

**Monitoring** has the resource measurement and logging settings.

![The Monitoring page](screenshots/en/monitoring.png)

**About** has the version, the updates, the language, the theme and **Report a problem**.

![The About page](screenshots/en/about.png)

## Settings file
At the end of **Settings**, **Export** writes every setting to a `.json` file, **Import** reads one back and **Reset defaults** (after a question) goes back to the defaults. The file holds no keys and no passwords: they stay in the Windows credential store, also after a reset or an import. Meetings are never removed; if the library folder was changed, set it again to see them. Import a file only from a trusted source: it also sets where the cloud copy and the summaries go. A damaged file, or one with values of the wrong type, changes nothing.

![The settings file](screenshots/en/settings-file.png)

## Add a language

English, Portuguese, Spanish and French are built in. A language is one `.json` file.

1. Copy the English file, `%LOCALAPPDATA%\Programs\CallScribe\_internal\callscribe\locales\en.json` (default installation folder), to another folder.
2. In the copy, change `_code` (for example `de`) and `_name` (the language name), and translate the values. Keys and `{placeholders}` stay as in English.
3. In **About**, press **Add language** and choose the file.

The file is checked, copied to `%LOCALAPPDATA%\CallScribe\locales` and used at once. When texts are missing, the application asks first and shows them in English. A few texts of the window exist only in Portuguese and English.

Translations can be sent through Issues.

## Summary providers and keys
In **Settings**, **Summary providers** are tried from the top. Each one can be switched on or off, moved up or down, edited, removed or added. **Edit** holds the model and the key (the local router also has its address). The key goes to the Windows credential store; the window never shows it again. An empty key box keeps the current one. Only MiMo is on at the start.

![Settings: summary providers](screenshots/en/settings-providers.png)

![The key of a provider](screenshots/en/provider-key.png)

## Summary quality
One set of instructions produces the summary, decisions, action items, open questions and minutes. It forbids invented facts, keeps numbers and reasons, uses simple British English or strict European Portuguese. A check looks for Brazilian words and gerunds and asks for one rewrite if it finds any.

![A summary in the Meetings tab](screenshots/en/meetings-summary.png)

## Where the data is
The library is `D:\CallScribeLibrary` (or `%LOCALAPPDATA%\CallScribe\data` when there is no D: drive; change it in **Settings**, **Library folder**). Open this folder as a vault in Obsidian: every note is Markdown with front matter (date, app, language, tags) and links, and `index.md` lists all meetings.

`sessions\<date>_<app>\`
- `transcript.md` and `transcript.json` (kept forever)
- `summary.pt-PT.md` and `summary.en-GB.md` (summary, decisions, actions, minutes; kept forever)
- `audio\` compressed audio (Opus by default; FLAC, MP3 or uncompressed in Settings, Library) (deleted after 90 days, see **Keep audio (days)**; 0 keeps it)

Settings: `%LOCALAPPDATA%\CallScribe\config.json`. Log: `%LOCALAPPDATA%\CallScribe\logs\callscribe.log`.

![Settings: summaries and library](screenshots/en/settings-library.png)

## Cloud sync
The **Cloud** page copies the library to a cloud account, a NAS or a folder. It is off by default.

![The Cloud page](screenshots/en/cloud.png)

- Step-by-step setup for each service: [cloud-setup.md](cloud-setup.md).
- Services: Google Drive, Microsoft OneDrive and Dropbox (browser sign-in), WebDAV (Nextcloud, ownCloud, Synology, QNAP and other NAS) and any normal folder (a mapped network share, a folder another sync program watches).
- What to copy: transcripts, summaries, notes with the index. **Audio is off by default.** Audio is large and can use a lot of storage and bandwidth, so the switch asks for confirmation and shows how much audio the library holds.
- One way: the library is copied, nothing is ever deleted in the cloud, and the app does not encrypt the files. Only changed files are uploaded, a finished meeting is copied soon after its summary, and nothing is copied while a meeting is recorded.
- Sign-in uses the system browser with PKCE and a loopback address. Only a refresh token is kept, in the Windows credential store, never in the settings file or the library. Google Drive uses the narrow `drive.file` scope, OneDrive and Dropbox use a private app folder.
- If the sign-in expires, the network is down or the account is full, only the sync pauses. The app says why, and everything else continues.
- Google Drive, OneDrive and Dropbox need the client ID of an app registered at that service (it is not a secret). See [cloud-setup.md](cloud-setup.md).

## When something stops
If summaries cannot be made (no key, key refused, no credit, no connection), everything else keeps working: recording, transcripts, audio compression, storage and clean-up. The state changes to **Attention** and the Status page says what is paused and why. Summaries are retried automatically (growing delays).

## Safe by design
- Audio is written in 60 second files and flushed every second. A crash or power cut loses at most one second.
- After a crash the unfinished meeting is found at the next start and processed normally.
- Every transcript part is saved on its own. When the computer is used, the work stops at once and continues later from the same place.
- Audio is compressed (Opus) only after the transcript exists, and the raw files are deleted only after the compressed file is read back and checked.
- Failed jobs are retried with growing delays. Audio is never deleted before the transcript and summary exist.

## Updates
The application checks for a new version by itself. By default it also installs the new version by itself, at a quiet moment.

- **When:** shortly after start, then every 24 hours. A failed check is repeated after 15 minutes. **Check now**, in the **Version and updates** card of **About**, checks at once.
- **Where it shows:** in the same card, as "New version available". During a download it shows a percentage.
- **Installing:** by default a new version is installed by itself at a quiet moment: nothing is recording and nothing waits to be processed. The switch **Install by itself**, in the **Updates** card of **About**, turns this off; then **Update now** downloads and installs after a click. In both cases the window and the core of the installation are closed first, the installer runs and the application starts again. If the new version does not start, the previous one is restored, and a version that failed is not installed again by itself.
- **Conditions:** never during a recording; the SHA-256 checksum must match, and the installer is held and its signature is checked again right before it runs (the expected certificate).
- **What is sent:** a request to GitHub (`api.github.com`; downloads come from GitHub file servers) with the name `CallScribe-updater`. No meeting data and no cookies. No token is needed, and a stored GitHub token is never sent to public releases.
- **Switching off:** in **About**, **Updates** card, turn off **Check for updates**. **Check every (hours)** changes the frequency (1 to 720). **Check now** still works.

## Privacy: what leaves the computer
By default, only the transcript text is sent to a third party; the optional cloud copy can also send transcripts and summaries. What leaves the computer, and when:
- **Transcript text** goes to the summary provider by itself once a key is set: for the summary, the meeting title and the names of the speakers. Audio is not sent. Without a key nothing is sent.
- **Update check:** the app asks GitHub for a new version by itself, once a day. It can be switched off. A new version is installed by itself at a quiet moment unless the switch **Install by itself** (About) is off. See [Updates](#updates).
- **Downloads:** the speech and voice files are fetched the first time they are needed (Hugging Face and GitHub; on a computer with an NVIDIA card also PyPI).
- **Cloud copy (optional):** off by default. Once on, it copies transcripts, summaries and notes by itself. Audio is copied only when its own switch is also on (off by default).
- **Problem report:** never sent by the app.

## Report a problem
In **About**, **Report a problem**: nothing is sent by the app. The window shows what goes into the report (redacted settings and log, plus files added by hand, which are not redacted). **Save zip** writes it and opens its folder; **Copy text** copies it. It can then be attached to an issue.

![Report a problem](screenshots/en/report.png)

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](../LICENSE).
