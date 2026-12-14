# MJD Desktop Software

A small Java Swing desktop launcher meant to open groups of websites with a single click, with a settings dialog for choosing the URLs.

[![Java](https://img.shields.io/badge/Java-Swing-ED8B00?logo=openjdk&logoColor=white)](src/Mjd_New)
[![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/MJD-Desktop-software)](https://github.com/Syf-Almjd/MJD-Desktop-software/commits)
[![Stars](https://img.shields.io/github/stars/Syf-Almjd/MJD-Desktop-software?style=flat)](https://github.com/Syf-Almjd/MJD-Desktop-software/stargazers)

> **Academic / hobby project, work in progress.** Built in 2021 while learning Java and Swing. The core idea works as a UI prototype, but several parts are unfinished (see Status).

## What it does

The main window offers "package" buttons (Fun Package A, Study Package B, a hidden Package C) intended to open several saved websites at once, plus a "More About MJD" button and a Settings button. Settings lets the user type up to nine URLs (three per package) that are written to a local `.URLS` file.

## Features

- **Swing main window** with a custom logo, bordered buttons and an app icon.
- **Settings flow** - `URLupdate` prompts for three URLs per package through `JOptionPane` dialogs and saves them to a `.URLS` file.
- **Browser launching** - uses `java.awt.Desktop.browse` to open pages in the default browser.
- **Hidden package** - the third package button is hidden by default; the settings window has options to add or remove it.
- **First-run prompt** - if no `.URLS` file exists, `notify` asks for the URLs at startup.
- **About / contact** - opens the author's project blog and contact page.

## Architecture

```mermaid
flowchart TD
    A["mjd.main()<br/>main window"] --> B["Package A / B / C buttons"]
    A --> C["Settings button"]
    A --> N["notify<br/>first-run URL prompt"]
    C --> F["Frame<br/>settings window"]
    F --> U["URLupdate<br/>JOptionPane input, 9 URLs"]
    U --> W[(".URLS file")]
    R["URLS<br/>reads .URLS"] --> W
    B -->|"Desktop.browse"| BR["Default browser"]
```

## Project structure

```
src/Mjd_New/
├── mjd.java         # Main window and button handlers (entry point)
├── Frame.java       # Settings window
├── URLupdate.java   # Collects and saves package URLs
├── URLS.java        # Reads saved URLs
├── notify.java      # First-run URL prompt (when .URLS is missing)
└── ReadmeBugs.java  # Author's TODO notes
Star.png             # Logo / icon
```

## Getting started

**Prerequisites:** a JDK with Swing/AWT (the Eclipse project targets Java SE 14).

```bash
git clone https://github.com/Syf-Almjd/MJD-Desktop-software.git
cd MJD-Desktop-software
javac -d out src/Mjd_New/*.java
java -cp out Mjd_New.mjd      # run from the repo root so Star.png is found
```

These commands follow from the sources but were not executed while writing this README (no JDK was available).

## Status and known gaps

The author's own notes in `ReadmeBugs.java` list the open items: reading URLs from the file into the packages, and saving settings. As the code stands, the package buttons open placeholder pages (`google.com`) rather than the saved URLs, and `notify.java` contains a hard-coded Windows desktop path in its (partly commented-out) file-writing code. Treat it as a prototype.

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
