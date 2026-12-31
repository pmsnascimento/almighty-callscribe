# Changelog

## 0.9.26

- O núcleo arrancado pela janela passa a assinalar que iniciou bem: a limpeza das cópias antigas de atualizações corre e a atualização automática seguinte já não restaura a versão anterior.
- A atualização automática fecha primeiro a janela e o núcleo da instalação: com a janela aberta o instalador não conseguia fechá-la e a versão anterior era restaurada. O restauro só para os programas desta instalação.

- The core started by the window now reports that it started well: old update copies are cleaned and the next automatic update no longer rolls back.
- The automatic update first closes the window and the core of the installation: with the window open the installer could not close it and the previous version was restored. The restore stops only the programs of this installation.

## 0.9.25

- A atualização instala-se sozinha num momento calmo (sem gravação nem fila), com percentagem e um interruptor na página Sobre.
- O instalador é retido e a assinatura é verificada de novo mesmo antes de correr; é aceite o certificado de reserva da suite.
- O token do GitHub nunca é enviado às versões públicas.

- Updates install by themselves at a quiet moment (nothing recording or queued), with a percentage and a switch on the About page.
- The installer is held and its signature is checked again right before it runs; the suite reserve certificate is accepted.
- A stored GitHub token is never sent to public releases.

## 0.9.24

- Página Estado: cartão "Última reunião" com a versão curta e o botão "Ler em voz alta".
- Reuniões: "Abrir pasta"; enquanto as vozes são separadas ou os nomes são procurados, o que está a acontecer é indicado e a página atualiza-se sozinha.
- Monitorização: gráfico de linhas com CPU, memória, disco e I/O (ao vivo, 1 h, 24 h, 7 d), valores ao passar o rato e "Limpar histórico".
- Sobre: botões README, Versões e Ver as apps, "Copiar dados" e a linha da licença.

- Status page: "Latest meeting" card with the short version and a "Read aloud" button.
- Meetings: "Open folder"; while voices are separated or names are looked for, the page says so and refreshes by itself.
- Monitoring: line chart of CPU, memory, disk and I/O (live, 1 h, 24 h, 7 d), values on hover and "Clear history".
- About: README, Releases and Apps buttons, "Copy info" and the licence line.

## 0.9.23

- Página Cloud: campo do segredo de cliente (Google), botão Testar em todos os serviços e guia passo a passo para Google Drive, OneDrive, Dropbox, WebDAV e pasta.
- Exportar, importar e repor as definições, adicionar um ficheiro de língua, "Processar agora" e "Abrir pasta" na janela da aplicação.
- A importação recusa ficheiros danificados, demasiado grandes ou com valores de tipo errado, sem alterar nada.

- Cloud page: client secret field (Google), a Test button for every service and a step-by-step guide for Google Drive, OneDrive, Dropbox, WebDAV and folder.
- Export, import and reset of the settings, adding a language file, "Process now" and "Open folder" in the application window.
- Import refuses damaged or oversized files and values of the wrong type, and changes nothing then.

## 0.9.22

- Fornecedores de sumários (escolha, ordem e chaves), cópia na nuvem, verificação do microfone e comunicação de problemas na janela da aplicação.
- A definição Tema (claro, escuro ou como o Windows) passa a ter efeito na janela.
- Os estados das reuniões e o separador da transcrição aparecem na língua escolhida.
- A caixa da pasta deixa de ficar branca no tema escuro.

- Summary providers (choice, order and keys), cloud copy, microphone check and problem report in the application window.
- The Theme setting (light, dark or follow Windows) now works in the window.
- Meeting states and the transcript tab are shown in the chosen language.
- The folder box is no longer white in the dark theme.

## 0.9.21

- A janela da reunião mostra os níveis de som num computador em português (ficavam sempre vazios).
- O botão Procurar da pasta do arquivo, a data da reunião, a lista de fornecedores e os botões deixam de aparecer cortados.
- Manuais com imagens novas, em inglês e português, e a descrição do que sai do computador, e quando.
- Textos em português impessoal.

- The meeting window shows the sound levels on a computer set to Portuguese (they stayed empty).
- The Browse button of the library folder, the meeting date, the list of providers and other buttons are no longer cut.
- Manuals with new pictures, in English and Portuguese, and a description of what leaves the computer, and when.
- Impersonal wording in the Portuguese texts.

## 0.9.20

- Each transcript line shows the source (microphone or meeting) and the name. Older transcripts are still read.
- Meetings: a click on a name in the transcript highlights every line of that person; typing a new name changes all of them at once (Enter saves, Esc cancels).
- Number of people: a field with "Reprocess" on each meeting, plus a default in Settings (0 = found automatically).

## 0.9.19

- Names from the dialogue: voices that are still numbers get a name when the dialogue shows it. A name written by hand is never replaced. "Find names" on the Meetings page runs the step again.

## 0.9.18

- New icon: five blue bars with a state dot (green when all is fine, red and pulsing while recording). The bars move only while recording or processing.
- Transcript lines show the source and the person, with different colours for the microphone and the other people.
- Meetings: one name field for each person; renaming also updates the summaries.
- New setting "Automatic titles" for meetings without a title; a title written by hand is never replaced.

## 0.9.17

- The language "auto" now follows the Windows region.
- A meeting interrupted after the audio was compressed (for example by an update) is finished, with its summaries and title.

## 0.9.16

- Meetings: the names of the people take one row.
- A merged meeting keeps the real start time of every part.

## 0.9.15

- The window uses the language chosen in the application.
- A meeting waiting for idle time shows as Processing, not as paused.
- Dark theme for the names of the people, more room in the recording window, and a dash for meetings not yet processed.

## 0.9.14

- The Status page shows the states of the application in a row.
- Version and updates moved to About (check now, update now; never during a meeting).
- Icon buttons with tooltips in the recording window.
- Meetings: voices are listed as Person 1, Person 2 and so on, and each one can be renamed.

## 0.9.13

- Two choices for the meeting sound: all sound of the computer, or only the meeting app.
- The words of the recording window are Microphone and Meeting again.

## 0.9.12

- New recording window with live levels, timer, source lists and the buttons Pause, Mute and Stop. It can be dragged and does not take the focus from the call.
- Test recordings with no text and under 15 seconds are no longer listed.
- A quiet system sound is no longer reopened every 30 seconds.

## 0.9.11

- New Settings, Monitoring and About pages, and a Meetings page with search, formatted text, editing and name correction.
- During a recording, the Status page lists the programs that play sound and the microphones; choosing one takes effect at once.

## 0.9.10

- The background part opens the recording window with a meeting, keeps the device list up to date, checks for new versions and closes a recording before logoff or shutdown.
- The application starts with the new window at sign-in.

## 0.9.9

- New window and tray with a Status page: start, pause and stop.

## 0.9.8

- Capture of the meeting app alone works with Teams; a silent capture falls back to the whole system sound.
- Drop-down lists and input names are filled in every window.
- Several recordings of one meeting can be merged into one (the originals are kept).

## 0.9.7

- When the meeting app alone is chosen, a silent track only shows a warning; the whole system is not recorded instead.
- Input names in the recording window show again when another window is open.

## 0.9.6

- Fix of a light strip at the top of the window.

## 0.9.5

- Fixes of the light strip above the banner, of slow resizing and of a column at the right edge of the window.

## 0.9.4

- The number of other voices is set per meeting, with "Separate again".
- The state badge shows, on mouse over, what is wrong.
- Buttons of the settings page are placed inside it.

## 0.9.3

- New look of the menu, scroll bars and status cards.
- With no real microphone active, a warning is shown instead of recording silence.
- A failed update check is repeated after 15 minutes.

## 0.9.2

- A click on the tray icon always opens the window; a double click never opens two.
- Faster resizing and a fix of the strip above the banner.

## 0.9.1

- Cloud copy to Google Drive, OneDrive, Dropbox, WebDAV or NAS, or any folder. Audio is off by default; nothing is deleted in the cloud.
- Buttons with a uniform size and short labels.

## 0.9.0

- Lower CPU and memory use in the tray.
- A running recording is saved when Windows logs off, restarts or shuts down, when the application is closed and on Quit.
- The other people can be recorded from "App only" or "System (all sounds)".
- An automatic recording ends after 10 minutes without sound (setting).
- A warning is shown when no working microphone exists.
- New look, with the settings in cards, export and import of settings and a themed tray menu.
- Status page with the latest meeting, a short summary and a button that reads it aloud.
- Meetings get titles automatically; a title written by hand is never replaced.
- Meetings page with search, editable transcript and summaries, and name correction.
- Overlay during a meeting with live levels, input choice, pause, mute, end and hide.
- Different voices are numbered in the transcript, on the computer itself.
- Theme: system, dark or light.
- "Report a problem" in About: a zip with the version and the recent log, with personal details removed. Nothing is sent by the application.
- Options to hide the tray icon and to stop the resource measurements.
- Updates only run a signed installer; the previous version is restored if the new one does not start. Nothing is installed during a meeting.
- The English texts can be exported as a start for a translation.
- Impersonal texts in Portuguese and English.

## 0.5.0

- Simpler window with a Status page.
- Editable list of summary providers.
- Monitoring page, and language and updates in About.
- A damaged settings file no longer stops the application.
- New icon.

## 0.4.2

- The name shown is now "Almighty CallScribe".

## 0.4.1

- System sound is recorded from the output device the meeting app plays on.
- A warning is shown if that track stays silent.

## 0.4.0

- "Check microphone": a live level for every input. Nothing is recorded.
- If the chosen microphone stays silent, other inputs are tried for that meeting.

## 0.3.3

- Virtual microphones are skipped when the microphone is chosen automatically.
- A warning says which track is silent.

## 0.3.2

- Memory used for transcription is released when nothing is waiting.

## 0.3.1

- Deleting a meeting folder during processing no longer brings it back.
- The Process button always answers, and failed meetings get another chance while the audio exists.

## 0.3.0

- New settings window with a state indicator. Settings apply by themselves.
- Monitoring charts, About page and an option to switch notifications off.

## 0.2.1

- Calls are also found on recent Windows 11 versions that do not update the microphone records.

## 0.2.0

- Audio format setting: Opus (default), FLAC, MP3 or uncompressed.
- System sound can be captured from the meeting app only.

## 0.1.2

- Chart of CPU, memory, disk and I/O used by the application.
- Log settings.
- MiMo is the default summary provider; a local compatible server can be added.

## 0.1.1

- New summaries with key points, decisions, actions, open questions and minutes, in European Portuguese and British English.
- Failed summaries no longer stop recording or transcripts.
- Settings window with help for every setting; more languages can be added.
- Short automatic calls are not kept.
- The language (Portuguese or English) is detected during the meeting.
- Markdown library that opens in Obsidian.
- Transcription on the graphics card when possible.

## 0.1.0

- First version: tray application that watches microphone use by meeting apps, records microphone and system sound, transcribes on the computer while it is idle and writes summaries in Portuguese and English.
- Languages: English, Portuguese, Spanish and French.
