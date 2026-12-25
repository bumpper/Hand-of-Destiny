# Hand of Destiny

An offline web app that reads the 52-card deck as a calendar. Enter a birth date and it reveals the **Birth Card**, the **yearly (Long Range) card**, the current **52-day period**, **today's card**, the **karma cards**, and a **Life Spread** board that fills in as you add yourself and your friends.

No account, no server, no build step — `hand-of-destiny.html` (plus its `flip.mp3` sound file) runs in any modern browser, straight from disk or from the web.

**[Open Hand of Destiny →](https://radius.center/hand-of-destiny/hand-of-destiny.html)** · [Help page](https://radius.center/hand-of-destiny/help.html)

Current version: **1.3.0** — see [Version history](#version-history) and the [version badge on the help page](https://radius.center/hand-of-destiny/help.html).

---

## Quick start

1. Open `hand-of-destiny.html` in a browser — double-click the file, or visit `https://radius.center/hand-of-destiny/hand-of-destiny.html`.
2. Enter your name and birth date, then press **See My Cards**.
3. Tap any card to read it. Use the tabs to move between **Your Hand**, **Friends** and **Life Spread**.
4. The toggle in the top bar switches between the dark casino theme and the light ivory theme; the choice is remembered. The speaker button turns the card-flip sound on or off (and remembers it), and the **?** button opens the same **About Hand of Destiny** page as the menu.

Everything works offline. Nothing is uploaded. The app's **About** page (the **?** button) shows the version; the full [help page](https://radius.center/hand-of-destiny/help.html) carries the same version at the top and is also included in this folder as `help.html`.

---

## Install it on your own web server

Hand of Destiny is static HTML and JavaScript: it needs **no Node.js, PHP, or database** — only **Git** (to fetch the app from GitHub) and a **web server** (Apache, Nginx, or IIS on Windows).

Two installers are included because Windows and Unix systems do not share a built-in scripting runtime — there is no single script that runs out of the box on all three:

| OS | Script | Run it with |
| --- | --- | --- |
| Windows | `INSTALL.ps1` | PowerShell (as Administrator, so IIS and `C:\inetpub` can be written): `powershell -ExecutionPolicy Bypass -File .\INSTALL.ps1` |
| macOS | `INSTALL.sh` | Terminal: `./INSTALL.sh` (or `bash INSTALL.sh`) |
| Linux | `INSTALL.sh` | Terminal: `./INSTALL.sh` (or `sudo bash INSTALL.sh`) |

Each script:

1. Detects the operating system and package manager (apt, dnf, yum, pacman, zypper, Homebrew, winget/Chocolatey, IIS on Windows).
2. Checks the pre-requirements — Git and a web server (Apache or Nginx on macOS/Linux, IIS on Windows).
3. If something is missing, explains that it is needed and asks before installing the latest stable version. If it is already installed, checks whether a newer stable version is available and asks whether you would like to upgrade — the upgrade is optional.
4. Clones the latest version of the app from `https://github.com/bumpper/Hand-of-Destiny.git` and copies it into the web server's document root in a folder named `hand-of-destiny`, e.g. `/var/www/html/hand-of-destiny`, `/Library/WebServer/Documents/hand-of-destiny`, or `C:\inetpub\wwwroot\hand-of-destiny`.
5. Prints the installed version, folder, URL (`http://localhost/hand-of-destiny/`), help page and Android APK link when finished.

Options: `--yes` / `-Yes` accept the prompts non-interactively, `--dry-run` / `-DryRun` show what would happen without changing anything, and `--webroot DIR` / `-WebRoot DIR` override the detected document root. `INSTALL.sh` also accepts `--server apache|nginx`.

---

## Using the app

### Your Hand

The **Your Hand** tab shows four cards for the selected person:

- **Birth Card** — the card of the birthday itself, with its description and karma cards.
- **Yearly Card** — the Long Range card for the person's current year of life. The reading modal has **Prev. Year** / **Next Year** buttons and a **Date** field.
- **52-Day Card** — the card of the current planetary period, with its start and end dates. **Prev. 52 Days** / **Next 52 Days** move through the seven periods of the year; the **Date** field jumps to the period containing any chosen date.
- **Daily Card** — the card for the current date, plus the planetary day it falls on. **Prev. Day** / **Next Day** step a day at a time, and the **Date** field shows the card for any chosen date.

### Friends

The **Friends** tab keeps a searchable list of people and their Birth Cards. Add a friend with a name and birth date; use the row menu to edit or delete. Select a friend to view their four cards; **My Cards** returns to your own.

### Life Spread

The **Life Spread** tab is a collection board of the 52 Birth Cards: a crown row of three cards above seven rows of seven. Your own card and your friends' cards light up automatically; tap a face-down card to turn it over and reveal it. The counter shows how much of the deck you have collected.

### Menu, help and theme

The hamburger opens the menu with links to **Your Hand**, **Friends** and **Life Spread**, plus **About Hand of Destiny**. The **?** button in the top bar opens the same page directly. The switch in the top bar toggles the dark and light themes, and the speaker button turns the card-flip sound on or off — a short card-flip sample plays when the cards first appear on the Your Hand tab and when a face-down Life Spread card is turned over.

Your details and collection are stored in the browser's local storage under `mdc.db.v1`; the theme and sound preferences are stored under `hod.theme` and `hod.audio`. Clearing site data resets the app.

---

## The tradition behind the deck

The idea that the 52-card deck is also a calendar is old. Fifty-two cards match the fifty-two weeks of the year; four suits match the seasons; thirteen ranks match the thirteen weeks in a season. From that correspondence, generations of readers built a system in which every day of the year has a card.

The system is often called **cardology** or the **Book of Destiny**. It reached a wide American audience in Chicago in the 1890s and was carried forward by later teachers and authors, who added readings and refined the planetary vocabulary. Its language is astrological: the seven traditional planets — Mercury, Venus, Mars, Jupiter, Saturn, Uranus and Neptune — each rule a segment of the personal year, and the cards describe situations, people and values.

Three ideas organise a reading:

- **The Birth Card** — the card of your birthday. It is treated as the core of temperament and life theme.
- **The yearly cycle** — each year of life has a governing card, the *Long Range card*, and is divided into seven periods of roughly 52 days, each ruled by one planet.
- **Relationships between cards** — certain Birth Cards are said to "mirror" yours. These are the **karma cards**: people you tend to owe something to, and people who tend to owe something to you.

The **Life Spread** arranges all 52 Birth Cards into a fixed board — a crown row of three above seven rows of seven — representing the full field of possible birth influences.

There is no single canonical edition of the interpretations. This app uses original prose written for it, and the traditional card and karma tables are treated as facts of the system.

---

## The method used in this web app

All calculations run locally in JavaScript. Dates are handled in UTC so daylight-saving changes cannot shift a reading.

### Card numbering

Cards are numbered in natural order: **Ace of Hearts = 1** through **King of Hearts = 13**, then Clubs 14–26, Diamonds 27–39, Spades 40–52. The **Joker is 0**.

### Birth Card

```
card = 55 − (2 × month + day)
```

Examples: January 1 → 52 (King of Spades); December 30 → 1 (Ace of Hearts); December 31 → 0 (the Joker). February 29 maps to 22 (Nine of Clubs).

The Joker stands outside the 52-card wheel, so a December 31 birthday has a Birth Card but no yearly, 52-day or daily card.

### Yearly (Long Range) card

The Long Range card is looked up in a traditional table keyed to the Birth Card and the person's age. The sequence repeats every **90 years**, so the card at age 29 is the same as at age 119. The table is stored as one compact string inside the HTML file.

### 52-day periods

The personal year runs from birthday to birthday and is split into seven periods, one per planet. Each period is nominally 52 days, with two calendar corrections:

- when a 52-day step crosses **February 28 of a common year**, one day is added so the periods stay aligned with the calendar;
- a **February 29** birthday is treated as March 1 in common years, which makes the first period 53 days.

Period dates are shown with an exclusive end date: the last period ends on the next birthday.

### Daily card and planetary day

The weekday of birth is assigned to **Mercury**; each following weekday advances Venus, Mars, Jupiter, Saturn, Uranus, Neptune, then back to Mercury. That gives the **planetary day** for any date.

The daily **card** uses the same 90-row yearly table. Count the whole days since the birth date; each week of life steps down one row of that table (wrapping after 90 weeks), and the weekday picks the row's planetary column, counted from the weekday of birth in the same order as the planetary day. Yesterday's and tomorrow's cards are the same lookup moved one day. Everything is computed locally, so the card for any date is identical on every device with no network.

### Karma cards

Each Birth Card has two traditional sets of mirror cards — one describing people the person tends to mirror (and owes), the other people who tend to mirror the person (and owe them). Both sets are shown in the Birth Card modal and can be tapped for their own readings.

### Life Spread

The board contains all 52 Birth Cards exactly once: three in the crown row and 7 × 7 below. A card is revealed when it belongs to you or to a friend, or when you tap it. Revealed cards persist, and cards collected from deleted friends stay collected.

---

## Privacy

- No analytics, no cookies, no network requests except the optional card sound (`flip.mp3`) and the web app manifest and icons (`manifest.json`, `icons/`), all served from this same folder.
- Your name, birth date, friends and revealed cards live only in this browser's local storage.
- The app is one HTML file plus the small `flip.mp3` sound; copy both to a USB stick and it works offline.

---

## Technical notes

- Self-contained: inline CSS, vanilla JavaScript, inline SVG card faces. The only external assets are `flip.mp3`, `manifest.json` and the icons in `icons/`, loaded from the same folder. No fonts or images are fetched from the network.
- Storage keys: `mdc.db.v1` (profile, friends, Life Spread), `hod.theme` (`dark` / `light`) and `hod.audio` (`on` / `off`).
- Version: `VERSION` is the source of truth. The build script reads it and injects the same number into the `app-version` meta tag, the **About** page, and `help.html`.
- The card-flip sound is `flip.mp3`, loaded from the same folder as the page.
- Date math uses `Date.UTC` and integer day arithmetic to avoid timezone and DST drift.
- The page includes SEO metadata (title, description, canonical URL, Open Graph, Twitter card, `app-version` meta) and JSON-LD structured data for the app and its FAQ.

## Accuracy and limits

- The yearly, 52-day and daily tables were validated against the public destiny-card widget API for multiple dates, including leap-year and February 29 cases; the engine reproduces its Birth Card, yearly card, 52-day card, period boundaries and daily card (today, yesterday and tomorrow).
- Readings are for reflection and entertainment. They are not medical, legal or financial advice.

---

## Android app

`hand-of-destiny.apk` is the Hand of Destiny web app wrapped as an Android Trusted Web Activity, pointing at `https://radius.center/hand-of-destiny/`. It opens full-screen without browser controls and always shows the live site, so web updates appear in the installed app automatically. The APK's `versionName` mirrors the web app's version (`VERSION`) and its `versionCode` is `major*10000 + minor*100 + patch` (1.3.0 → 10300).

- Download or sideload: `https://radius.center/hand-of-destiny/hand-of-destiny.apk` — copy it to the phone and tap it, or `adb install hand-of-destiny.apk`.
- Package: `center.radius.handofdestiny`; launcher label **Destiny**; signing certificate SHA-256 is verified through `https://radius.center/.well-known/assetlinks.json`.
- Rebuilt on every release: bump `VERSION`, update `help.html`, the `app-version` meta tags and this README, rebuild the web page, then run the Android build (`hand-of-destiny-android/build-apk.sh` on the maintainer's PC), which regenerates the APK as `hand-of-destiny.apk` and copies it into this folder. The `hand-of-destiny-android/` build folder lives inside this web folder but is listed in `.gitignore` (signing key and credentials stay local and are never committed or deployed).

## iOS app

`hand-of-destiny.ipa` is not built yet. The ready-to-run Xcode project lives in `hand-of-destiny-ios/` inside this folder (also listed in `.gitignore`): a full-screen `WKWebView` wrapper — the iOS equivalent of the Android TWA — with the game's dark-green background and app icon. On a Mac with Xcode and XcodeGen, run `hand-of-destiny-ios/build-ipa.sh`; it reads `VERSION` and writes `hand-of-destiny.ipa` into this folder. `.ipa` files cannot be built on Windows or Linux. In the meantime, iPhone and iPad users can open https://radius.center/hand-of-destiny/hand-of-destiny.html in Safari and choose **Share → Add to Home Screen** for a full-screen, offline-capable icon.

## Desktop app

The `tauri/` folder contains a [Tauri 2](https://tauri.app/) desktop wrapper (latest stable: Tauri CLI 2.13.1, `tauri` 2.13.1, `tauri-build` 2.8.1). The whole web app is embedded in the native window — it runs fully offline using the operating system's web view (WebView2 on Windows, WebKitGTK on Linux, WKWebView on macOS), with no network access. The version fields stay in sync with `VERSION` (currently 1.3.0), and `tauri/src/` holds a refreshed copy of the current web files (`index.html`, `hand-of-destiny.html`, `help.html`, `flip.mp3`, `manifest.json`, `icons/`, `VERSION`).

Builds are saved in this folder, the same directory as `index.html`, and are versioned with the app:

| File | Platform | Use |
| --- | --- | --- |
| `hand-of-destiny.exe` | Windows x86-64 | Standalone executable — double-click to run (no installer or extra DLLs needed; uses the WebView2 runtime built into Windows 10/11) |
| `hand-of-destiny-arm64.exe` | Windows ARM64 | Standalone executable for Windows on Arm — same app, no installer needed |
| `hand-of-destiny.deb` | Debian / Ubuntu x86-64 | `sudo apt install ./hand-of-destiny.deb` |
| `hand-of-destiny.rpm` | Fedora / RHEL x86-64 | `sudo dnf install ./hand-of-destiny.rpm` |
| `hand-of-destiny` | Linux x86-64 | Standalone executable: `chmod +x hand-of-destiny && ./hand-of-destiny` (expects `libwebkit2gtk-4.1` installed) |
| `hand-of-destiny-arm64.deb` | Debian / Ubuntu ARM64 | `sudo apt install ./hand-of-destiny-arm64.deb` |
| `hand-of-destiny-arm64.rpm` | Fedora / RHEL ARM64 | `sudo dnf install ./hand-of-destiny-arm64.rpm` |
| `hand-of-destiny-arm64` | Linux ARM64 (aarch64) | Standalone executable: `chmod +x hand-of-destiny-arm64 && ./hand-of-destiny-arm64` (expects `libwebkit2gtk-4.1` installed) |

The `.deb` and `.rpm` packages pull in the WebKitGTK 4.1 web view they need.

macOS builds are not published yet — they are made on a Mac and saved directly as `hand-of-destiny.dmg` (Intel), `hand-of-destiny-arm64.dmg` (Apple Silicon), and optionally `hand-of-destiny-universal.dmg`. No placeholder file is created in this folder while they are pending.

Tauri compiles for one OS and architecture at a time, so each build needs its own run (the same `tauri/` project builds for all platforms):

- **Windows (x86-64):** `cd tauri && npm install && npm run build:windows` — produces the standalone `hand-of-destiny.exe` in `tauri/src-tauri/target/release/`.
- **Windows (ARM64):** install the “C++ ARM64 build tools” component in Visual Studio Installer, then `rustup target add aarch64-pc-windows-msvc`, `cd tauri && npm install && npm run build:windows:arm64` — produces `hand-of-destiny.exe` in `tauri/src-tauri/target/aarch64-pc-windows-msvc/release/`; copy it here as `hand-of-destiny-arm64.exe`. If the Visual Studio ARM64 tools are unavailable, [`tauri/README.md`](tauri/README.md) documents building with the x64 MSVC linker plus ARM64 CRT/SDK libraries from `cargo-xwin`.
- **Linux (x86-64):** install the Tauri prerequisites (`libwebkit2gtk-4.1-dev`, `libgtk-3-dev`, `libayatana-appindicator3-dev`, `librsvg2-dev`, `libxdo-dev`, `libssl-dev`, `build-essential`, `rpm`) plus Rust and Node.js, then run `cd tauri && npm install && npm run build:linux` — produces `.deb`, `.rpm` and the raw binary.
- **Linux (ARM64):** on a native ARM64 Linux host, install the same prerequisites as x86-64, run `rustup target add aarch64-unknown-linux-gnu`, then `cd tauri && npm install && npm run build:linux:arm64`. To cross-compile from Ubuntu 24.04 x86-64, install `gcc-aarch64-linux-gnu` and `g++-aarch64-linux-gnu` and prepare an isolated ARM64 sysroot under `/opt/arm64-sysroot` (ARM64 libraries downloaded and extracted there; never `apt-get install ...:arm64` system-wide, as that replaces amd64 development packages and can break the host). Then run `npm run build:linux:arm64` with the sysroot compiler wrappers and pkg-config environment documented in [`tauri/README.md`](tauri/README.md). Outputs under `tauri/src-tauri/target/aarch64-unknown-linux-gnu/release/`: `hand-of-destiny`, `bundle/deb/…_arm64.deb`, `bundle/rpm/…aarch64.rpm`; copy them here as `hand-of-destiny-arm64`, `hand-of-destiny-arm64.deb`, `hand-of-destiny-arm64.rpm`.
- **macOS:** on a Mac, `cd tauri && rustup target add x86_64-apple-darwin aarch64-apple-darwin && npm install`, then `npm run build:macos:x64` (Intel → save as `hand-of-destiny.dmg`), `npm run build:macos:arm64` (Apple Silicon → save as `hand-of-destiny-arm64.dmg`), or `npm run build:macos:universal` (universal → save as `hand-of-destiny-universal.dmg`), or `npm run build:macos` for the Mac's native architecture. Each produces `.app` and `.dmg` under `tauri/src-tauri/target/<target>/release/bundle/` (or `target/release/bundle/` for the native `build:macos` script).

Build output goes to `tauri/src-tauri/target/<target>/release/bundle/` and the raw binary to `tauri/src-tauri/target/<target>/release/` (without `--target`, `target/release/`). Tauri names the raw binary after the Cargo package (`hand-of-destiny` / `hand-of-destiny.exe`) and its packages from `productName`; the copies published here are named after this folder with the platform extension, with `-arm64` appended for ARM64 builds — `hand-of-destiny.exe` / `hand-of-destiny-arm64.exe` (Windows), `hand-of-destiny`, `hand-of-destiny.deb`, `hand-of-destiny.rpm` (Linux x86-64), `hand-of-destiny-arm64`, `hand-of-destiny-arm64.deb`, `hand-of-destiny-arm64.rpm` (Linux ARM64), and `hand-of-destiny.dmg` / `hand-of-destiny-arm64.dmg` (macOS, once built). The Linux builds are produced on the Ubuntu 24.04 build container on the VPS; copy the rebuilt binaries and packages back into this folder on future updates.

**Keeping desktop builds in sync:** on every web-app update, bump `VERSION`, run `tauri/scripts/sync-web.sh` to refresh `tauri/src/` and sync all Tauri version fields (`package.json`, `package-lock.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`, `src-tauri/tauri.conf.json`), then rebuild the Windows and Linux desktop builds (x86-64 and ARM64) so they stay in sync with the web app and replace the files in this folder. macOS builds remain pending until built on a Mac; do not create a placeholder file for them. See [`tauri/README.md`](tauri/README.md) for details.

## Version history

Versioning is semantic (`MAJOR.MINOR.PATCH`): new features bump the minor version, fixes and housekeeping bump the patch version. `VERSION` is the source of truth. On every update, the same number must be updated in all of these places:

1. `VERSION`
2. The **Current version** line at the top of this README (`Current version: **X.Y.Z**`) and a new row in the [Version history](#version-history) table
3. The version badge at the top of `help.html` and the `app-version` meta tags in `hand-of-destiny.html` and `help.html`, plus the **About** page built from `VERSION`
4. The Android `versionName` (via `hand-of-destiny-android/build-apk.sh`, which reads `VERSION`) and the iOS build number (via `hand-of-destiny-ios/build-ipa.sh` on a Mac)
5. The Tauri desktop copy and version fields (run `tauri/scripts/sync-web.sh`, which reads `VERSION`) and the desktop builds: rebuild the Windows executables (x86-64 and ARM64) and the Linux binaries and packages (x86-64 and ARM64) into this folder so they stay in sync with the web app; macOS `.dmg` builds are rebuilt on a Mac when available

| Version | Date | Changes |
| --- | --- | --- |
| 1.0.0 | 2026-12-13 | First release: Birth Card, yearly card, 52-day periods, daily card, karma cards, Life Spread, Friends, dark/light themes, offline storage |
| 1.1.0 | 2026-12-13 | Card-flip sound with speaker toggle; **?** help button; **Prev./Next** and **Date** pickers for yearly, 52-day and daily cards; drawer links to every tab; **Cards** tab renamed **Your Hand** |
| 1.1.1 | 2026-12-21 | Corrected the Daily Card lookup to the traditional weekly table; no daily card for dates before birth |
| 1.2.0 | 2026-12-23 | `VERSION` file and version shown in About, `help.html` and README; standalone help page; web app manifest and icons; Android APK (`hand-of-destiny.apk`); `INSTALL.sh` and `INSTALL.ps1` self-host installers |
| 1.2.1 | 2026-12-23 | Native projects moved inside the app folder: `hand-of-destiny-android/` moved into `hand-of-destiny/`, `hand-of-destiny-ios/` created (WKWebView Xcode project, unbuilt); both added to `.gitignore`; build paths and docs updated |
| 1.3.0 | 2026-12-25 | Desktop app: Tauri 2 wrapper (`tauri/`, latest stable Tauri CLI 2.13.1 / `tauri` 2.13.1 / `tauri-build` 2.8.1) embedding the current web files offline and versioned from `VERSION`; standalone Windows executables x86-64 (`hand-of-destiny.exe`) and ARM64 (`hand-of-destiny-arm64.exe`); Linux standalone binaries and `.deb`/`.rpm` packages x86-64 and ARM64 (`hand-of-destiny`, `hand-of-destiny.deb`, `hand-of-destiny.rpm`, `hand-of-destiny-arm64`, `hand-of-destiny-arm64.deb`, `hand-of-destiny-arm64.rpm`) built on the VPS; ARM64 build instructions for Windows, Linux and macOS; `tauri/scripts/sync-web.sh` keeps the desktop copy and versions in sync on every release |

Earlier versions are reconstructed from the repository history before versioning was introduced; 1.2.0 is the first release with an explicit `VERSION` file.

## Project files

| File | Purpose |
| --- | --- |
| `hand-of-destiny.html` | The app — inline CSS, JavaScript and SVG card faces (rebuilt from `app.tpl.html` by `build.cjs`) |
| `index.html` | Redirect to `hand-of-destiny.html` (served as the folder's index page) |
| `help.html` | Standalone help page with the version badge at the top |
| `VERSION` | Current app version (semantic `MAJOR.MINOR.PATCH`), source of truth |
| `manifest.json`, `icons/` | Web app manifest and Android/PWA icons (192, 512, maskable 512, plus `icon.svg`) |
| `flip.mp3` | Card-flip sound |
| `hand-of-destiny.apk` | Android Trusted Web Activity package of the live app |
| `hand-of-destiny.exe`, `hand-of-destiny-arm64.exe` | Windows desktop app (Tauri) standalone executables, x86-64 and ARM64 |
| `hand-of-destiny`, `hand-of-destiny.deb`, `hand-of-destiny.rpm` | Linux x86-64 desktop app (Tauri) standalone executable and packages |
| `hand-of-destiny-arm64`, `hand-of-destiny-arm64.deb`, `hand-of-destiny-arm64.rpm` | Linux ARM64 desktop app (Tauri) standalone executable and packages |
| `tauri/` | Tauri 2 desktop app project, icons and `scripts/sync-web.sh` (embedded copy lives in `tauri/src/`) |
| `INSTALL.sh` | Installer for macOS and Linux |
| `INSTALL.ps1` | Installer for Windows |
| `.gitignore` | Keeps the local native build folders out of the public repo |
| `hand-of-destiny-android/` | Android TWA build project, signing key and credentials (local only, gitignored) |
| `hand-of-destiny-ios/` | iOS WKWebView Xcode project and `build-ipa.sh` for `hand-of-destiny.ipa` (local only, gitignored; built on macOS) |
| `favicon.ico`, `DEMO.html` | Site icon and demo page |
| `LICENSE` | License |

---

## License

See [LICENSE](LICENSE).
