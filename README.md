# FountainSet

<p align="center">
 <img width="512" height="512" alt="app-icon-512" src="https://github.com/user-attachments/assets/24d27b16-009c-4829-bbe9-1598ead76034" />
</p>

<p align="center">
 <b>From script to set.</br>
</p>
<p align="center">
  A fast, clean, offline technical script and shot list for Android.
</p>

[![Android](https://img.shields.io/badge/Android-5.0%2B-3DDC84?logo=android&logoColor=white)](#installation)
[![Version](https://img.shields.io/badge/version-1.2.0-6B5B95)](https://github.com/maxipdnr100/FountainSet/releases)
[![License](https://img.shields.io/badge/license-MIT-2B2B2B)](LICENSE)
[![Flutter](https://img.shields.io/badge/Flutter-3.24-02569B?logo=flutter&logoColor=white)](https://flutter.dev)

---

<img width="1280" height="640" alt="github-banner-1280x640" src="https://github.com/user-attachments/assets/caa743f1-27e4-4ad6-8837-4b682fd141a5" />


<!-- Badge placeholders: add these when they exist.
[![Google Play](https://img.shields.io/badge/Google%20Play-coming%20soon-414141?logo=googleplay&logoColor=white)](#roadmap)
[![Build](https://img.shields.io/badge/build-passing-2E7D32)](#)
[![Downloads](https://img.shields.io/github/downloads/maxipdnr100/FountainSet/total)](https://github.com/maxipdnr100/FountainSet/releases)
-->

**Repository:** [github.com/maxipdnr100/FountainSet](https://github.com/maxipdnr100/FountainSet) ·
**Companion app:** [FountainScript](https://github.com/maxipdnr100/FountainScript) ·
**Version 1.2.0**

---

## What is FountainSet?

FountainSet turns a screenplay into a **technical script** — a shot list you can
actually shoot from. Import a `.fountain` or `.fdx` file, get its scenes
automatically, add the shots you plan to film, and export a print-ready PDF or an
editable Excel sheet. Create shooting days, assign shots to them, preview a day
exactly as it will print, and hand the file to your team through the Android
share sheet.

It is built for the set, not for the cloud: no account, no sync, no ads, no
tracking. Everything stays on the device, in folders you choose.

### Who it is for

- Directors and assistant directors preparing a shoot.
- Cinematographers and camera departments planning coverage.
- Producers and production offices building a shooting plan.
- Film students and indie crews who need a clean, professional document fast.

FountainSet 1.2.0 is the current distributable version.

---

## The Fountain ecosystem

Two apps, one workflow. Both are offline, both are free of accounts, and the
script moves between them with one button.

| App | Role | Repository |
| --- | --- | --- |
| **FountainScript** | **Writing.** A clean, offline Fountain screenplay editor. | [maxipdnr100/FountainScript](https://github.com/maxipdnr100/FountainScript) |
| **FountainSet** | **Shooting.** The technical script, the shot list and the shooting days. | [maxipdnr100/FountainSet](https://github.com/maxipdnr100/FountainSet) |

### About FountainScript

[FountainScript](https://github.com/maxipdnr100/FountainScript) is the companion
screenwriting app: a focused Fountain editor with scene navigation, statistics,
export and its own set of writing tools. Write or revise the screenplay there,
then open it in FountainSet to plan the shoot. FountainSet never modifies the
script; it reads it.

In FountainSet, open a project and choose **Open script in FountainScript** from
the project menu to send the current `.fountain` back to the editor. If
FountainScript is not installed, FountainSet says so and offers a button to get
it from its GitHub releases — it never fails silently.

---

## Features

### Script and scenes

- Import **`.fountain`** and **`.fdx`** screenplays.
- Scenes are detected automatically: scene number, page, **INT/EXT**,
  **DAY/NIGHT**, location, action and dialogue.
- Re-import a new draft: the scenes update and **your shots are kept**.
- Rename a scene, and see its page, INT/EXT, DAY/NIGHT and location at a glance.

### Shots

- Add a shot with the three things that matter: **Description**, **Angle** and
  **Framing**.
- Add only the details you need with chips: movement, lens, sound, music,
  lighting, duration, cast, extras, props, wardrobe, makeup, VFX, vehicles,
  permits, director notes, notes.
- Attach the dialogue lines that play with a shot (several for multicam, none
  for a silent shot).
- Reorder shots by dragging, duplicate them, delete them.

### Technical script

- **Lite / Standard / Full** detail levels, plus per-column control: turn any
  column on or off without deleting what you typed.
- One row per shot you created. A scene with no shots prints no phantom row.
- A live preview of the **real A4 pages** — the same paginator as the PDF, so
  what you see is what prints.

### Export

- **PDF**, black on white and print-ready, in **Portrait** or **Landscape**.
- The table header repeats on every page, rows are never cut between pages,
  and the bottom margin always leaves room for the footer.
- **Excel** export (`.xlsx`) that opens in Excel and Google Sheets.
- Files are saved to `Documents/FountainSet/Exports` (or the folder you choose),
  and the **Android share sheet** opens so you can send the file right away.
- Settings → **Ask to share after export** (on by default). When it is off, a
  snackbar shows the saved path with an **Open** action.

### Shooting days

- Create **Day 1, Day 2, …**, each with an optional **date** and **location**.
- Assign shots to a day, reorder them inside the day, remove them again — the
  project always keeps every shot.
- Every shot shows its day (`Day 1 · 12/12/2026`) or **Not assigned**.
- **Preview shooting day** renders that day as A4 pages.
- Export a single day to **PDF** or **Excel**, from the day screen or from the
  export scope dropdown.

### Personalisation

- **Footer / watermark text** in Settings: printed at the bottom of every PDF
  page and in the Excel footer. Default `FountainSet`; leave it empty for none.
- **Light** and **Dark** theme, with ten primary colours for each.
- **English**, **Español (España)** and **Español (Argentina)**.

### The rest

- A built-in **Technical Script Guide** explaining shots, angles and framings.
- A short interactive tutorial, replayable from Settings.
- **Backup and restore** of all projects, including your settings.
- No ads. No account. No cloud. No tracking. Works fully offline.

---

## Screenshots

All screenshots show FountainSet 1.2.0 in English, light theme, with sample
project data. High-resolution files are in [`screenshots/`](screenshots).

<img width="1080" height="2400" alt="06-settings" src="https://github.com/user-attachments/assets/966524c5-a6e5-4ba9-a661-2e65334ca2fe" />
<img width="1080" height="2400" alt="05-export-share" src="https://github.com/user-attachments/assets/ae273076-995f-4a49-a8af-b2596ebb4670" />
<img width="1080" height="2400" alt="04-shooting-day" src="https://github.com/user-attachments/assets/d0c95b11-2c6a-4582-a15b-7d50c2066736" />
<img width="1080" height="2400" alt="03-technical-script-preview" src="https://github.com/user-attachments/assets/7d05462d-dc7a-4776-ae89-ef94bf9d9da4" />
<img width="1080" height="2400" alt="02-scene-shots" src="https://github.com/user-attachments/assets/0f02d27c-e3bb-4d8f-a876-d642f3710193" />
<img width="1080" height="2400" alt="01-home-projects" src="https://github.com/user-attachments/assets/2c4d0b3c-d089-43a4-9558-646c1814656e" />


---

## Installation

### Android APK

1. Open the [Releases page](https://github.com/maxipdnr100/FountainSet/releases).
2. Download **`FountainSet-1.2.0.apk`** from the **v1.2.0** release.
3. On the phone, allow installing apps from this source when Android asks.
4. Open the file and install. FountainSet appears in the launcher as
   **FountainSet**.

Requirements: **Android 5.0 (API 21) or newer**, about 25 MB of storage.

The APK attached to the release has this SHA-256:

```
925dfe9b067d9e4b7fe7662714c19f67aac24414a4a90fac12d76b94e33e764b
```

You can check it on a computer with `sha256sum FountainSet-1.2.0.apk`, or with a
hash tool on the phone. If the value does not match, download the file again.

> The APK is **not** stored in this repository, only in the release assets. See
> [PUBLISH-GUIDE.md](PUBLISH-GUIDE.md) for why.

### From source

You need [Flutter](https://flutter.dev) 3.24 or newer and an Android SDK.

```bash
git clone https://github.com/maxipdnr100/FountainSet.git
cd FountainSet
flutter pub get
flutter test          # unit and widget tests
flutter analyze
flutter build apk --release
```

The APK is written to `build/app/outputs/flutter-apk/app-release.apk`.

Localisation is generated at build time from `lib/l10n/*.arb` (see `l10n.yaml`);
`flutter pub get` is enough to regenerate it.

---

## How to use

1. **Create a project** (or open the tutorial project).
2. **Import the screenplay**: project menu → *Import script* → choose a
   `.fountain` or `.fdx` file.
3. The scenes appear, each with its number, page, INT/EXT, DAY/NIGHT and
   location.
4. **Add shots** to a scene with **+ Add shot**, and fill in Description, Angle
   and Framing.
5. Add details, dialogue and columns as needed.
6. **Preview**, then **export to PDF or Excel** and share it.
7. Optionally create **shooting days** and export them one by one.

### Create a technical script step by step

1. **Import the script.** Scenes, action and dialogue are read from the file;
   nothing is retyped.
2. **Check the scenes.** Rename a scene number if your script uses letters
   (`12A`). The page and INT/EXT/DAY-NIGHT come from the script.
3. **Choose the detail level.** *Lite* for a short film, *Standard* for a
   regular shoot, *Full* when every department needs a column.
4. **Plan the coverage.** For each scene, add one shot per camera setup and
   describe it in one line: what we see, not how to light it.
5. **Set Angle and Framing.** Normal, High Angle, Low Angle, Top Shot, Nadir,
   Dutch; WS, MS, CU, ECU, Detail, Long Take. The Guide explains each one.
6. **Add only the details you need.** Every chip is one tap: Lens, Movement,
   Sound, Duration, Cast, Props, and so on.
7. **Attach dialogue** to the shot that plays it, if the scene has lines.
8. **Reorder** shots by dragging, duplicate a setup instead of retyping it.
9. **Preview the A4 pages**, then export **PDF** for the set and **Excel** for
   production.

### Shooting Days explained

A shooting day is a plan for one day of filming. It does not own the shots: it
references them, so the project always keeps everything.

- Open **Shooting days** from the project toolbar (calendar icon).
- **Add shooting day** creates *Day 1*. Tap the pencil to set a **date** and a
  **location**.
- **Add shots** lists every shot that is not yet assigned; tick the ones you
  film that day.
- Drag inside the day to set the shooting order; tap **×** to send a shot back
  to the unassigned pool.
- **Preview shooting day** shows the day as it will print, as A4 pages.
- **Export this day to PDF / Excel** saves only that day.
- Every shot in the project shows its day (`Day 1 · 12/12/2026 · Café Central`)
  or **Not assigned** — never a dash.

### Export PDF and Excel

- Open the export sheet with the share icon in the project toolbar.
- **Export scope:** whole project, or one shooting day.
- **Orientation:** Portrait fits the whole table to A4 portrait with wrapped
  text; Landscape fits it to one A4 landscape sheet.
- **Preview** shows the real pages before you export.
- **PDF** and **Excel** save the file and open the Android share sheet.
- Files go to `Documents/FountainSet/Exports` unless you choose another folder
  in Settings → Folders.
- **Footer / watermark** is the text at the bottom of every page; set it in
  Settings and it travels with your backup.

### FountainScript integration

- The script lives in the project. From the project menu choose **Open script in
  FountainScript**.
- FountainSet checks for the real FountainScript package. If it is installed,
  the script is handed over and the editor opens with it.
- If it is not installed, a dialog explains it and offers **Get FountainScript**,
  which opens the FountainScript releases page in your browser.
- FountainScript is a separate app with its own repository:
  [github.com/maxipdnr100/FountainScript](https://github.com/maxipdnr100/FountainScript).

---

## Languages

| Language | Code | Interface |
| --- | --- | --- |
| English | `en` | Complete |
| Español (España) | `es` | Complete |
| Español (Argentina) | `es_AR` | Complete |

The language can be changed at first launch or later in **Settings → Language**.
PDF and Excel column headers follow the selected language.

---

## Privacy

- **Offline by design.** No server, no account, no sign-in.
- **No analytics, no tracking, no advertising SDKs.**
- Projects are stored on the device, in the folders you choose.
- Files leave the device only when **you** share them.
- The only network action is opening a link in your browser (FountainScript on
  GitHub, from About), and it fails gracefully without a connection.

---

## Built with

- [Flutter](https://flutter.dev) and Dart.
- [Riverpod](https://riverpod.dev) for state.
- [`pdf`](https://pub.dev/packages/pdf) for print-ready documents.
- [`share_plus`](https://pub.dev/packages/share_plus) for the Android share
  sheet, [`file_picker`](https://pub.dev/packages/file_picker) for scripts and
  folders, [`sqflite`](https://pub.dev/packages/sqflite) for the project
  library.
- [Courier Prime](https://quoteunquoteapps.com/courierprime/) by Quote Unquote
  Apps, used for the technical script and the wordmark (SIL Open Font License).

---

## Roadmap

FountainSet 1.2.0 is a stable release. The focus is:

- **1.2.x** — fixes reported by users, without changing the workflow.
- Keeping the PDF pagination reliable for long scripts in both orientations.
- Reviewing the three languages as the interface evolves.

There are no announced features or dates beyond that. Ideas are discussed in
[Issues](https://github.com/maxipdnr100/FountainSet/issues).

---

## License

FountainSet is released under the **MIT License**. See [LICENSE](LICENSE).

You can use, modify and redistribute it, including commercially, as long as the
copyright notice and the license text are kept.

---

## Credits

- **Creator and developer:** Máximo Pedernera.
- **Fountain ecosystem:** FountainScript (writing) and FountainSet (shooting).
- **Typeface:** Courier Prime, Quote Unquote Apps (SIL OFL 1.1).
- **Icons:** Material Icons (Apache License 2.0).
- **Open source:** the Flutter and Dart communities, and the maintainers of the
  packages listed above.

---

<p align="center">
  <a href="https://github.com/maxipdnr100/FountainSet">FountainSet</a> ·
  <a href="https://github.com/maxipdnr100/FountainScript">FountainScript</a><br>
  <sub>From script to set.</sub>
</p>
