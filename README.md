# Wa-sms

Sends branch numbers from an Excel sheet to the people of each branch by **WhatsApp** and/or **SMS**.
Two sections in one window: **Sathya Agency** and **Sathya Mobiles**. Each has its own Excel sheet,
its own `contacts.json`, its own message and settings. Only the WhatsApp link is shared.

Small on purpose: one program file, no installer, no web view. The window sleeps until something happens,
so it uses almost no CPU while idle.

## What is in this zip

| Folder | What |
|---|---|
| `linux/` | the Linux program (64-bit), a menu entry (`.desktop`) and the icon |
| `windows/` | the Windows program (64-bit, Windows 10/11) |
| `source/` | full source code (Rust) |
| `SHA256SUMS.txt` | checksums of both programs (also used by the updater) |

## Start

**Windows** - put `wa-sms-gui-windows-x64.exe` in its own folder (for example `C:\WaSms`) and double-click it.
Windows may say "Windows protected your PC" because the program is not code-signed: click *More info*, then *Run anyway*.

**Linux** - `chmod +x wa-sms-gui-linux-x86_64` and run it. For a menu entry:

    mkdir -p ~/.local/bin ~/.local/share/applications ~/.local/share/icons/hicolor/256x256/apps
    cp wa-sms-gui-linux-x86_64 ~/.local/bin/wa-sms-gui
    cp wa-sms-gui.desktop ~/.local/share/applications/
    cp wa-sms-gui.png ~/.local/share/icons/hicolor/256x256/apps/

## How to use

1. **Files** - choose the Excel sheet and this section's `contacts.json` (Browse, or paste the path).
   Put `contacts.json` in the section folder (`data/agency/` or `data/mobiles/`) and it is found by itself.
   **Number to watch** picks the column that counts (reviews, sales ...). *Automatic* finds it.
2. **Message** - *Template* writes one line per branch. Tap a column button to add it, or type `{Column name}`
   (any heading of your sheet; `{branch}` is the branch name). Example: `Till now {Sales} for {branch}`.
   *Custom* sends one text to everybody, with an optional file by WhatsApp.
3. **Send via** - switch WhatsApp and/or SMS on. Link WhatsApp once: top right, scan the QR code.
4. **Send to** - switch on the roles that get the message (BM, ASM, CRM ...).
5. Tick branches and press **Send**. Stop works at any time.

Other things:

* **0 <column>** (next to All / None) lists the branches whose number is 0; *Tick these* ticks only them.
* A failed message turns its role red and the branch gets a **Retry** button; **Retry failed (n)** sends all again.
  No questions asked, only the failed ones are sent.
* **Theme** (top right): Cloud, Dusk, Mocha (Catppuccin) and Transparent (no window background, the desktop shows through;
  needs a desktop with window transparency).
* **Settings**: country code, pauses between messages, SMS gateway address, ask-before-sending.
* **About**: short guide, and **Check for updates**.

## Updates

*About > Check for updates* looks at the latest release on <https://github.com/Rocklinks/Whatsapp-SMS-GUI>.
If the program there differs from the one you run, *Download and install* fetches it, checks its SHA-256 against
the published `SHA256SUMS.txt`, and only then replaces the program (the old one is kept as `.old` until the next start).
Your data is never touched. Nothing is downloaded without your click.

To publish an update (maintainer): make a GitHub **Release** and upload exactly these three files:

    wa-sms-gui-linux-x86_64
    wa-sms-gui-windows-x64.exe
    SHA256SUMS.txt          (made with: sha256sum wa-sms-gui-linux-x86_64 wa-sms-gui-windows-x64.exe > SHA256SUMS.txt)

## Where your data is

A `data` folder next to the program if it is writable, otherwise `~/.local/share/wa-sms` (Linux) or
`%APPDATA%\wa-sms` (Windows). Set `WA_SMS_DATA` to choose another place.

    data/agency/    config.json, contacts.json (Sathya Agency)
    data/mobiles/   config.json, contacts.json (Sathya Mobiles)
    data/whatsapp-session.db   the WhatsApp login (keep it private)
    data/*.log      sent.log, activity.log, crash.log

## Safety

* The data folder is private to you (owner only on Linux; your user profile on Windows).
* Roles and the custom message are never saved, so an old tick cannot send by accident.
* When an AGM looks after ticked branches but is not ticked, you are asked once.
* Only one copy can run (two would fight over the WhatsApp login). Closing the window while sending asks first.
* Phone numbers are cleaned and checked; a bad file gives a plain message, not a crash.
* The program talks only to WhatsApp, to the SMS gateway you typed, and (on request) to github.com.

## Build from source

Needs Rust 1.94 or newer.

    cd source
    cargo build --release        # Linux: target/release/wa-sms-gui   Windows: target\release\wa-sms-gui.exe
    cargo test --release

The release profile is tuned for small code (`opt-level = "z"`). Building the first time takes several minutes
and about 4 GB of RAM; if RAM is short, use `CARGO_BUILD_JOBS=1`.
Windows from Linux: `x86_64-pc-windows-gnu` target with MinGW (`gcc-mingw-w64`), as used for the program in this zip.

## Honest notes

* Tested: the logic (48 tests: Excel/CSV reading, templates with any column, planning, retry list, SMS gateway,
  update download + checksum), and every screen on Linux. Not tested here: a real WhatsApp send/QR link,
  and running the Windows program on a real Windows PC.
* Memory: the program itself is about 60 MB while running; on machines without a graphics card or driver the
  software OpenGL fallback adds more.
* `cargo audit` has not been run.
