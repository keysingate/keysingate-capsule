# Quick start: the capsule controller on Linux, macOS and Windows

The controller `ksg-capsule` opens your capsule, writes pages and exports them. Release files: the [`bare-beta-2` release](https://github.com/keysingate/keysingate-capsule/releases/tag/bare-beta-2).

## What you need
Three files from the two e-mails: `capsule.bin` (mail 1), `owner.side` and `client.side` (mail 2), plus the controller `ksg-capsule` for your system.

| System | File | Notes |
|---|---|---|
| Linux x86_64 (glibc 2.34+) | `ksg-capsule-linux-x86_64` | Ubuntu 22.04+, Debian 12+ |
| macOS (Apple Silicon or Intel) | `ksg-capsule-macos-universal` | both architectures in one file |
| Windows 10/11, 64-bit | `ksg-capsule-windows-x86_64.exe` | |
ARM Linux, ARM Windows and Alpine are not covered.

**Work on a copy.** Put into `my-capsule` a **copy** of `capsule.bin` and the two key files. Keep the original
`capsule.bin` elsewhere, untouched: every page changes the capsule, and the original is your way back. A new
copy made from the original does not contain the pages written in the old copy — export the pages you need
first.

## Linux
```bash
mkdir my-capsule        # put a COPY of capsule.bin, and owner.side, client.side here
curl -L -o ksg-capsule https://github.com/keysingate/keysingate-capsule/releases/download/bare-beta-2/ksg-capsule-linux-x86_64
curl -L -O https://github.com/keysingate/keysingate-capsule/releases/download/bare-beta-2/SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
chmod +x ksg-capsule
./ksg-capsule --home my-capsule status
./ksg-capsule --home my-capsule work "your first page"
./ksg-capsule --home my-capsule export-page 1 --by owner
```

## macOS (Terminal)
```bash
mkdir my-capsule        # put a COPY of capsule.bin, and owner.side, client.side here
curl -L -o ksg-capsule https://github.com/keysingate/keysingate-capsule/releases/download/bare-beta-2/ksg-capsule-macos-universal   # downloading with curl does not add the quarantine mark
chmod +x ksg-capsule
./ksg-capsule --home my-capsule status
./ksg-capsule --home my-capsule work "your first page"
./ksg-capsule --home my-capsule export-page 1 --by owner
```
If you downloaded the file in a browser and macOS says it "cannot be opened" or "is damaged": the file is not signed by an Apple developer account. Remove the quarantine mark and run again:
```bash
xattr -d com.apple.quarantine ksg-capsule
```
(Or: System Settings → Privacy & Security → "Open Anyway" after the first blocked start.)

## Windows (PowerShell)
```powershell
mkdir my-capsule        # put a COPY of capsule.bin, and owner.side, client.side here
Invoke-WebRequest -Uri https://github.com/keysingate/keysingate-capsule/releases/download/bare-beta-2/ksg-capsule-windows-x86_64.exe -OutFile ksg-capsule.exe
Unblock-File .\ksg-capsule.exe          # removes the "downloaded from the internet" mark
.\ksg-capsule.exe --home my-capsule status
.\ksg-capsule.exe --home my-capsule work "your first page"
.\ksg-capsule.exe --home my-capsule export-page 1 --by owner
```
If SmartScreen shows "Windows protected your PC": the file is not code-signed. "More info" → "Run anyway". Check the file first against `SHA256SUMS`: `Get-FileHash .\ksg-capsule.exe -Algorithm SHA256`.
On Windows the key files do not get the owner-only file mode that Linux and macOS set; keep `owner.side` and `client.side` in a folder only you can read.

## Connect an AI agent
Give the agent its own folder with a copy of `capsule.bin` and `client.side` only — never `owner.side` — and
paste the rules from [docs/agent.md](agent.md) into its instructions.

## Show a page to someone else (offline check)
```bash
./ksg-capsule --home my-capsule export-page 1      # writes my-capsule/page-1.json; spends 1 of 48 exports
./ksg-capsule --home my-capsule keys               # writes my-capsule/keys.json (public keys only)
./ksg-capsule --home my-capsule status             # field "id" is the capsule id
```
Send `page-1.json`, `keys.json` and the capsule id. The checker runs the free `ksg-verify-v2` (same release,
checked against `SHA256SUMS`) with no network:
```bash
ksg-verify-v2 --export page-1.json --container <capsule id> --class bare --keys keys.json
# ACCEPTED (exit 0), or REJECTED (exit 1) with the reason
```
More: [docs/agent.md](agent.md), section 4.

## Check the download (all systems)
`SHA256SUMS` lists a SHA-256 for every file. Compare it with `sha256sum` (Linux), `shasum -a 256` (macOS) or `Get-FileHash` (Windows).

## For geeks: build the controller yourself
The source is this repository; the build is reproducible from the tag.
```bash
git clone https://github.com/keysingate/keysingate-capsule
cd keysingate-capsule
git checkout bare-beta-2
# Rust 1.94.1 is pinned in rust-toolchain.toml; rustup installs it on the first cargo call
cargo build --release --locked -p ksg-capsule-reader --bin ksg-capsule
# result: target/release/ksg-capsule  (ksg-capsule.exe on Windows)
```
- Dependencies from `keysingate-core` come over git (public); `--locked` keeps the versions of `Cargo.lock`.
- Linux needs `gcc`; macOS needs the Xcode command-line tools (`xcode-select --install`); Windows needs Rust with the MSVC target and "Build Tools for Visual Studio" (C++ workload).
- Cross-build on macOS: `rustup target add x86_64-apple-darwin aarch64-apple-darwin`, build both with `--target`, join with `lipo -create -output ksg-capsule-universal …`.
- To make your own capsule (issuer side): build the module `cargo build -p ksg-capsule-module --target wasm32-unknown-unknown --release` (after `rustup target add wasm32-unknown-unknown`), then `ksg-capsule --home DIR init --class bare --wasm target/wasm32-unknown-unknown/release/ksg_capsule_module.wasm` and `ksg-capsule --home DIR initiate`.
- The CI recipe: `.github/workflows/build-desktop.yml` on branch `ci-builds` of the mirror.

## Tested
What was tested for the `bare-beta-2` files, and what was not: [README, "Release bare-beta-2: what was tested"](../README.md#release-bare-beta-2-what-was-tested). The binaries are not code-signed (see the notes above).
