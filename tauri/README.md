# Hand of Destiny — Tauri 2 desktop app

Tauri 2 desktop wrapper for Hand of Destiny. It uses the latest stable Tauri CLI (`@tauri-apps/cli` 2.13.1) and Rust crates (`tauri` 2.13.1, `tauri-build` 2.8.1).

## How it works

Hand of Destiny is a single self-contained offline web app, so the desktop build embeds a complete copy of the web files in `src/` (`frontendDist: "../src"`) and the native window loads them from inside the binary — no server and no internet connection are needed. The window uses the operating system's web view: WebView2 on Windows, WebKitGTK on Linux, WKWebView on macOS. Local storage (profile, friends, revealed cards, theme, sound) works the same as in a browser.

`VERSION` in `src/` is copied from `../VERSION`, the source of truth. All version fields (`package.json`, `package-lock.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`) are kept equal to it.

## Layout

```
tauri/
├── src/                     # Embedded copy of the current web files + VERSION
├── src-tauri/
│   ├── src/main.rs          # Tauri entry point
│   ├── Cargo.toml           # Version synced to ../VERSION
│   ├── Cargo.lock
│   ├── build.rs
│   ├── tauri.conf.json      # Version synced to ../VERSION; window title/size
│   ├── capabilities/default.json
│   └── icons/               # Generated from the app's 1024px icon
├── scripts/sync-web.sh      # Refreshes src/ and syncs version fields from ../VERSION
├── package.json             # Version synced to ../VERSION
└── README.md
```

`src/` contains `index.html` (redirect), `hand-of-destiny.html` (the app), `help.html`, `flip.mp3`, `manifest.json`, `icons/` and `VERSION`.

## Keeping the desktop builds in sync

`../VERSION` is the version source of truth. On every web-app update:

1. Bump `../VERSION` and rebuild the web app (`node build.cjs`, copy `index.html` to `../hand-of-destiny.html`).
2. Refresh the embedded copy and version fields:
   ```bash
   cd tauri
   ./scripts/sync-web.sh
   ```
   This copies the current runtime web files into `src/` and updates the version in `package.json`, `package-lock.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock` and `src-tauri/tauri.conf.json`.
3. Rebuild each platform and copy the artifacts into the parent folder (the same directory as `index.html`):
   - Windows x86-64: `hand-of-destiny.exe`; Windows ARM64: `hand-of-destiny-arm64.exe`
   - Linux x86-64: `hand-of-destiny`, `hand-of-destiny.deb`, `hand-of-destiny.rpm`; Linux ARM64: `hand-of-destiny-arm64`, `hand-of-destiny-arm64.deb`, `hand-of-destiny-arm64.rpm`
   - macOS: `hand-of-destiny.dmg` (Intel), `hand-of-destiny-arm64.dmg` (Apple Silicon), optional `hand-of-destiny-universal.dmg` — built on a Mac and added when ready; no placeholder file is created

## Building

Tauri builds one OS and architecture per run.

### Windows (x86-64 standalone exe)

Prerequisites: Rust, Node.js, Visual Studio Build Tools (x64).

```bash
cd tauri
npm install
npm run build:windows        # tauri build --no-bundle
```

Output: `src-tauri/target/release/hand-of-destiny.exe` (single standalone executable; uses the WebView2 runtime included with Windows 10/11). Copy it to `../hand-of-destiny.exe`.

### Windows (ARM64 standalone exe)

Prerequisites: Rust, Node.js, and the Visual Studio **C++ ARM64 build tools** (`Visual Studio Installer` → Modify → Individual Components → `MSVC … C++ ARM64 build tools`), then:

```bash
rustup target add aarch64-pc-windows-msvc
cd tauri
npm install
npm run build:windows:arm64 # tauri build --no-bundle --target aarch64-pc-windows-msvc
```

Output: `src-tauri/target/aarch64-pc-windows-msvc/release/hand-of-destiny.exe` (single standalone ARM64 executable; uses the WebView2 runtime included with Windows 10/11 on Arm). Copy it to `../hand-of-destiny-arm64.exe`.

If the Visual Studio ARM64 build tools are not installed, the same Rust target can be linked with the installed x64 MSVC linker plus the ARM64 CRT/SDK libraries downloaded by [`cargo-xwin`](https://github.com/rust-cross/cargo-xwin): run `cargo-xwin xwin cache xwin --xwin-arch aarch64`, set `LIB` to the three cached `...\cargo-xwin\xwin\crt\lib\aarch64`, `...\sdk\lib\um\aarch64` and `...\sdk\lib\ucrt\aarch64` folders, set `CARGO_TARGET_AARCH64_PC_WINDOWS_MSVC_LINKER` to the Visual Studio `VC\Tools\MSVC\<version>\bin\Hostx64\x64\link.exe`, and run `npm run build:windows:arm64`. The output is a native PE32+ ARM64 executable; linker PDB warnings about the cached CRT libraries are harmless.

### Linux (x86-64)

Prerequisites on Ubuntu 24.04: `build-essential`, `curl`, `wget`, `file`, `ca-certificates`, `libssl-dev`, `libwebkit2gtk-4.1-dev`, `libgtk-3-dev`, `libxdo-dev`, `libayatana-appindicator3-dev`, `librsvg2-dev`, `rpm`, `nodejs`, `npm`, `git`, `pkg-config`, and Rust (`rustup`). The Hand of Destiny Linux builds are produced inside the Ubuntu 24.04 build container on the radius VPS:

```bash
npm install
CARGO_BUILD_JOBS=2 npx tauri build --bundles deb,rpm
```

Outputs:
- Raw binary: `src-tauri/target/release/hand-of-destiny`
- DEB: `src-tauri/target/release/bundle/deb/<ProductName>_<version>_amd64.deb`
- RPM: `src-tauri/target/release/bundle/rpm/<ProductName>-<version>-1.x86_64.rpm`

Copy them to the parent folder as `hand-of-destiny`, `hand-of-destiny.deb` and `hand-of-destiny.rpm`.

### Linux (ARM64 / aarch64)

Outputs:
- Raw binary: `src-tauri/target/aarch64-unknown-linux-gnu/release/hand-of-destiny`
- DEB: `src-tauri/target/aarch64-unknown-linux-gnu/release/bundle/deb/<ProductName>_<version>_arm64.deb`
- RPM: `src-tauri/target/aarch64-unknown-linux-gnu/release/bundle/rpm/<ProductName>-<version>-1.aarch64.rpm`

Copy them to the parent folder as `hand-of-destiny-arm64`, `hand-of-destiny-arm64.deb` and `hand-of-destiny-arm64.rpm`.

On a native ARM64 Linux host (or ARM64 container), install the same prerequisites as x86-64, run `rustup target add aarch64-unknown-linux-gnu`, then:

```bash
npm install
CARGO_BUILD_JOBS=2 npm run build:linux:arm64
```

To cross-compile on an x86-64 Ubuntu 24.04 host or container, use an isolated ARM64 sysroot. Do **not** `apt-get install` ARM64 packages system-wide: on Ubuntu 24.04 that removes same-name amd64 development packages and can install ARM64 binaries such as `python3.12-minimal` that cannot run on the x86-64 host.

Install the cross toolchain (native x86-64 packages only):

```bash
sudo apt-get update
sudo apt-get install -y gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
```

Add `arm64` as a foreign architecture and the Ubuntu ports source used to download (not install) ARM64 packages; keep `Architectures: amd64` in the existing `ubuntu.sources` stanzas:

```bash
sudo dpkg --add-architecture arm64
sudo tee /etc/apt/sources.list.d/arm64-ports.sources >/dev/null <<'EOF'
Types: deb
URIs: http://ports.ubuntu.com/ubuntu-ports/
Suites: noble noble-updates noble-security
Components: main universe restricted multiverse
Architectures: arm64
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
EOF
sudo apt-get update
```

Ask apt for the ARM64 dependency closure, then download the `.deb` files into a separate directory and extract them into `/opt/arm64-sysroot` (nothing is installed into the host system):

```bash
apt-get -s install --no-install-recommends \
  libwebkit2gtk-4.1-dev:arm64 libgtk-3-dev:arm64 libayatana-appindicator3-dev:arm64 \
  librsvg2-dev:arm64 libxdo-dev:arm64 libssl-dev:arm64 \
  | awk '/^Inst /{print $2}' | sort -u > /tmp/arm64-pkgs.txt
dpkg-query -W -f='${Package}:${Architecture}\n' | awk -F: '$2=="arm64"{print}' >> /tmp/arm64-pkgs.txt
sort -u -o /tmp/arm64-pkgs.txt /tmp/arm64-pkgs.txt
sudo mkdir -p /opt/arm64-debs /opt/arm64-sysroot
cd /opt/arm64-debs
sudo xargs apt-get download < /tmp/arm64-pkgs.txt
sudo apt-get download x11proto-dev   # architecture-independent X11 protocol headers and .pc files
for f in *.deb; do sudo dpkg-deb -x "$f" /opt/arm64-sysroot; done
```

Add the `/lib` glibc symlinks the ARM64 linker script expects inside the sysroot, then create compiler wrappers that pass `--sysroot`:

```bash
sudo mkdir -p /opt/arm64-sysroot/lib/aarch64-linux-gnu
sudo ln -sf ../../usr/lib/aarch64-linux-gnu/libc.so.6 /opt/arm64-sysroot/lib/aarch64-linux-gnu/libc.so.6
sudo ln -sf ../../usr/lib/aarch64-linux-gnu/ld-linux-aarch64.so.1 /opt/arm64-sysroot/lib/aarch64-linux-gnu/ld-linux-aarch64.so.1
sudo ln -sf ../../usr/lib/aarch64-linux-gnu/libm.so.6 /opt/arm64-sysroot/lib/aarch64-linux-gnu/libm.so.6
sudo ln -sf ../../usr/lib/aarch64-linux-gnu/libmvec.so.1 /opt/arm64-sysroot/lib/aarch64-linux-gnu/libmvec.so.1
sudo ln -sf ../usr/lib/ld-linux-aarch64.so.1 /opt/arm64-sysroot/lib/ld-linux-aarch64.so.1
sudo tee /usr/local/bin/aarch64-sysroot-gcc >/dev/null <<'EOF'
#!/bin/sh
exec /usr/bin/aarch64-linux-gnu-gcc --sysroot=/opt/arm64-sysroot "$@"
EOF
sudo tee /usr/local/bin/aarch64-sysroot-g++ >/dev/null <<'EOF'
#!/bin/sh
exec /usr/bin/aarch64-linux-gnu-g++ --sysroot=/opt/arm64-sysroot "$@"
EOF
sudo chmod +x /usr/local/bin/aarch64-sysroot-gcc /usr/local/bin/aarch64-sysroot-g++
rustup target add aarch64-unknown-linux-gnu
```

Build with the wrappers, sysroot pkg-config, and rpath-link paths:

```bash
cd tauri
npm install
CC_aarch64_unknown_linux_gnu=/usr/local/bin/aarch64-sysroot-gcc \
CXX_aarch64_unknown_linux_gnu=/usr/local/bin/aarch64-sysroot-g++ \
AR_aarch64_unknown_linux_gnu=aarch64-linux-gnu-ar \
CARGO_TARGET_AARCH64_UNKNOWN_LINUX_GNU_LINKER=/usr/local/bin/aarch64-sysroot-gcc \
PKG_CONFIG_ALLOW_CROSS=1 \
PKG_CONFIG_SYSROOT_DIR=/opt/arm64-sysroot \
PKG_CONFIG_LIBDIR=/opt/arm64-sysroot/usr/lib/aarch64-linux-gnu/pkgconfig:/opt/arm64-sysroot/usr/share/pkgconfig:/usr/share/pkgconfig \
CARGO_TARGET_AARCH64_UNKNOWN_LINUX_GNU_RUSTFLAGS="-C link-arg=-Wl,-rpath-link,/opt/arm64-sysroot/usr/lib/aarch64-linux-gnu -C link-arg=-Wl,-rpath-link,/opt/arm64-sysroot/lib/aarch64-linux-gnu" \
CARGO_BUILD_JOBS=2 \
npm run build:linux:arm64
```

`x11proto-dev` supplies the architecture-independent X11 headers (`X11/X.h`, `X11/Xproto.h`) and protocol `.pc` files inside the sysroot. `/usr/share/pkgconfig` stays in `PKG_CONFIG_LIBDIR` because the installed host `shared-mime-info` and other arch-independent `.pc` files live there; `PKG_CONFIG_SYSROOT_DIR` redirects the paths they emit into `/opt/arm64-sysroot`.

### macOS (build on a Mac)

Prerequisites: Xcode Command Line Tools, Rust, Node.js.

```bash
cd tauri
rustup target add x86_64-apple-darwin aarch64-apple-darwin
npm install
npm run build:macos:x64       # Intel -> <ProductName>_<version>_x64.dmg; save as ../hand-of-destiny.dmg
npm run build:macos:arm64     # Apple Silicon -> <ProductName>_<version>_aarch64.dmg; save as ../hand-of-destiny-arm64.dmg
npm run build:macos:universal # universal -> <ProductName>_<version>_universal.dmg; save as ../hand-of-destiny-universal.dmg
```

`npm run build:macos` also builds `.app` and `.dmg` for the Mac's native architecture (`--bundles app,dmg`). The builds made above with `--target` save to `src-tauri/target/<target>/release/bundle/dmg/` and `.../bundle/macos/`; the native build saves to `src-tauri/target/release/bundle/`. Copy the DMG(s) into the parent folder using the names above. The macOS builds remain pending until built on a Mac; no placeholder file is created in the parent folder.

## Notes

- The app identifier is `center.radius.handofdestiny`; the Cargo package and binary name is `hand-of-destiny`, and bundles use the product name `Hand of Destiny`.
- `src-tauri/icons/` was generated with `npx tauri icon` from the app's opaque 1024×1024 icon.
- The desktop build is fully offline: it never contacts radius.center.
