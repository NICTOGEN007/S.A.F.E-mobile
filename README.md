# S.A.F.E mobile

A fake study planner for real use. The app looks like an ordinary planner (timetable, to-do list, news reader), but it is a private tool for your own phone. Behind a three-password lock it keeps an encrypted vault, records your lectures on your class timetable, and has an assistant you can talk to. The assistant runs on your own PC, or on the phone itself with small offline models. Type the decoy password and you get only the harmless planner.

**Latest build: [v0.5.1](https://github.com/NICTOGEN007/S.A.F.E-mobile/releases/latest)**
(`SAFE-mobile-0.5.1.apk`, about 30 MB, Android 10 or newer, 64-bit ARM phones).

> Only record people where the law allows it and where they know. The recorder
> is meant for your own lectures, with permission.

<p align="center">
  <img src="docs/screenshots/lock.png" width="23%" alt="Lock screen">
  <img src="docs/screenshots/home.png" width="23%" alt="Home">
  <img src="docs/screenshots/schedule.png" width="23%" alt="Schedule">
  <img src="docs/screenshots/todo.png" width="23%" alt="To-do">
</p>
<p align="center">
  <img src="docs/screenshots/news.png" width="23%" alt="News">
  <img src="docs/screenshots/ask.png" width="23%" alt="Ask">
  <img src="docs/screenshots/more.png" width="23%" alt="More">
</p>
<p align="center"><sub>Lock screen, Home, Schedule, To-do, News, Ask and More, in dark mode, from the 0.5.1 debug build on an Android emulator with sample data.</sub></p>

## Features

| Tab | What it does |
|---|---|
| **Home** | Today at a glance, plus a note about any failed unlock attempts. |
| **Schedule** | Your timetable (classes, days, times, skip dates). Recording follows it. |
| **To-do** | Tasks and reminders. |
| **News** | RSS feeds read on the phone, a daily brief, and an in-app reader. |
| **Ask** | Talk or type to the assistant on your PC. Offline, a small model on the phone answers typed questions. |
| **More** | Recordings, Vault, Focus lock, Phone controls and Settings. |

**Security**
- **Three passwords:** the real one opens the real app, a decoy opens a plain study planner, and a lockdown password wipes the phone's data.
- **Everything is encrypted** on the phone. Keys are protected by your password and the phone's secure hardware. A one-time recovery code is your way back in.
- **Auto-lock** the moment the app leaves the screen, and **shake to lock**.
- **Intruder photo:** a wrong password quietly takes a front-camera photo into the vault.

**Vault:** a gallery of encrypted images, files, notes, photos and videos. The built-in vault camera saves only to the vault, never to the gallery. Twist the phone twice to open it.

**Recording:** hourly clips filed by day, starting and stopping with your timetable, auto-deleted after 30 days unless you star them. Optional cloud backup over WebDAV, uploaded already encrypted.

**Assistant**
- **On your PC:** speech-to-text, an AI model and text-to-speech run on your own GPU machine, reached over HTTPS. See [docs/mobile.md](docs/mobile.md).
- **On the phone (off by default):** two small models, FunctionGemma 270M and Qwen3.5 0.8B, run offline through LiteRT-LM. They answer typed questions, turn "remind me to..." into a reminder, and summarize news and vault notes. See [docs/on-device-ai.md](docs/on-device-ai.md).

**Phone controls:** shake for the flashlight, twist for the camera. See [docs/phone-controls.md](docs/phone-controls.md).

**Focus lock:** blocks Instagram and games, plus any apps you choose, using Android's device-owner mode. Needs a one-time USB setup. See [docs/focus-lock.md](docs/focus-lock.md).

## Install

1. Download `SAFE-mobile-<version>.apk` from the [latest release](https://github.com/NICTOGEN007/S.A.F.E-mobile/releases/latest).
2. Allow installs from your browser or file manager, then open the APK. Or use a cable with USB debugging on:
   ```bash
   adb install --user 0 -r SAFE-mobile-0.5.1.apk
   ```
   `--user 0` matters on Samsung phones. Without it, Dual Apps can get a second copy.
3. Play Protect may warn that the app is unrecognised. It is a personal app that isn't on the Play Store.
4. On first launch, set your three passwords and write down the recovery code.
5. Grant Microphone and Notifications. On Samsung, set Battery to **Unrestricted** so recording survives in the background.

Updates install over the old version and keep your data. They only work if the APK was signed with the same key as the one on your phone.

The on-phone AI models are separate downloads (about 770 MB), imported under **More > Settings > On-phone AI**. They are attached to the [v0.5.0 release](https://github.com/NICTOGEN007/S.A.F.E-mobile/releases/tag/v0.5.0).

## Build from source

You need a JDK 17 or newer and the Android SDK.

```bash
cd android
./gradlew :app:assembleDebug      # android/app/build/outputs/apk/debug/app-debug.apk
./gradlew :app:assembleRelease    # smaller, arm64 only
```

Details, architecture and the full feature list are in [android/README.md](android/README.md).

## Repo layout

| Folder | What's in it |
|---|---|
| `android/` | The app (Kotlin, Jetpack Compose, Room) |
| `server/` | The assistant server the Ask tab talks to |
| `pi_client/`, `plugins/`, `core/`, `deploy/` | Raspberry Pi client, plugins, shared code and deployment files |
| `training/` | Scripts for fine-tuning the on-phone models |
| `docs/` | Setup and design notes. Start with [docs/GUIDE.md](docs/GUIDE.md) |

The original PC voice assistant (press Enter, speak, get text) is described in [docs/desktop-assistant.md](docs/desktop-assistant.md).

## Status

Personal project, built and tested mostly on an Android emulator. Phone controls, the on-phone AI on a real phone's GPU, and cloud backup against a real server are not yet tested. Recording and vault metadata (titles, times, file names) sits in a database that isn't encrypted yet. File contents are.

Every release APK is signed with the same key. Keep a backup of it: if it is lost, installed copies can no longer be updated in place.
