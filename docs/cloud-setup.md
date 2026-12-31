# Cloud copy: setup guide

The copy is one way: files are sent, nothing is ever deleted in the cloud. It is off until it is switched on in the Cloud tab.

Folder and WebDAV work at once. Google Drive, OneDrive and Dropbox need a client ID registered once (it is free, takes about five minutes and is not a secret). The consoles change their pages from time to time, so the names below may differ a little.

## Folder (no account)

1. Cloud tab, Service: Folder.
2. Choose the folder (a synced folder of OneDrive, Dropbox or a NAS share also works).
3. Press Test, then switch the copy on.

## WebDAV or NAS

1. Service: WebDAV. Address: the full address of the folder, for example `https://nas.example/remote.php/dav/files/name/`.
2. User and password (an app password is best). The password is kept in the Windows credential store.
3. Press Test, then switch the copy on.

## Google Drive

1. Open the Google Cloud console and create a project.
2. APIs and services, Library: enable "Google Drive API".
3. OAuth consent screen: type External, add the Google account to be used as a test user. To avoid a new sign-in every 7 days, set the publishing status to "In production" (no review is needed for a personal app that only uses the `drive.file` permission).
4. Credentials, Create credentials, OAuth client ID, type "Desktop app".
5. In CallScribe: Service Google Drive, paste the Client ID and the Client secret (the secret of a desktop app is not confidential), press Sign in and agree in the browser.

The app sees only the files it created, never the rest of the Drive.

## Microsoft OneDrive

1. Open the Microsoft Entra admin centre, App registrations, New registration.
2. Accounts: "Any organisational directory and personal Microsoft accounts".
3. Authentication: add a platform "Mobile and desktop applications" with the address `http://localhost:53682/`, and allow public client flows.
4. API permissions: Microsoft Graph, delegated: `Files.ReadWrite.AppFolder` and `offline_access`.
5. In CallScribe: Service Microsoft OneDrive, paste the Application (client) ID, press Sign in.

Files go to a private folder `Apps/<app name>` in the OneDrive account.

## Dropbox

1. Open the Dropbox App console, Create app: "Scoped access", "App folder".
2. Permissions: enable `files.content.write`, then save.
3. Settings: add the redirect address `http://127.0.0.1:53682/`.
4. In CallScribe: Service Dropbox, paste the App key as Client ID, press Sign in.

## What is copied

Transcripts, summaries and notes. Audio is off by default because it is large; the app shows its size before it is switched on. "Copy now" sends changes at once; otherwise the copy runs on the chosen interval.
