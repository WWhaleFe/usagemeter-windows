# UsageMeter for Windows

[한국어](README.md) · **English**

A Windows tray widget that shows your remaining **Claude · Gemini · Antigravity · Codex (ChatGPT plan) · Grok · Muse · Kimi** usage as thin colored bands along the screen edges.
As you use up your quota, the band gets shorter, so you can tell how much is left at a glance.

This repository is **the Windows version, published to the Microsoft Store**. The macOS version lives in [usagemeter](https://github.com/WWhaleFe/usagemeter); both are built from the same Rust code.

> **3.0 is a big update.** It adds a box that rises from the screen edge, plus new settings and analytics windows. Updating from 2.x keeps your settings, sign-ins and history, and your border lines stay as they were.

## ⬇️ Install

- **Microsoft Store**: install [UsageMeter](https://apps.microsoft.com/detail/9P0K09D9VQNM) and the Store keeps it up to date.
- **Test builds**: get the file for your PC from [Releases](https://github.com/WWhaleFe/usagemeter-windows/releases).
  - Most PCs: `UsageMeter-<version>-windows-x64-setup.exe`
  - ARM PCs (e.g. Snapdragon): `...-windows-arm64-setup.exe` (Settings → System → About → "System type")
  - Without installing: unzip `-portable.zip` and run `usagemeter.exe` (needs Microsoft Edge WebView2, built into Windows 11)
  - If "Windows protected your PC" appears on first run, choose **More info → Run anyway** (test builds are not code-signed yet)
  - Test builds match the Store app (no in-app update check). Get new test builds from Releases.

Windows 10/11, x64 and ARM64.

## ✨ Features

- Colored bands per AI along the screen edges showing remaining (or used) quota, with sub-items (5-hour, weekly, per-model)
- Up to 5 accounts per AI (e.g. personal and work Claude), each with its own sign-in, line, color and name
- Move the mouse to a screen edge or press a shortcut to raise the box (glance, simple or detailed, with adjustable layout, shape and colors)
- With several monitors, choose the screens, edges and corners that open the box on a drawing of your real arrangement (it never opens where screens meet)
- Pick the box background and open button colors separately, and set where the button and the box appear (changes show right away), with an optional arrow on the button
- Launch at Windows sign-in, turned on at the top of the **Accounts** settings page (v3.7.1)
- Weekly limit of the Muse app (muse.ai) and monthly limit of global Kimi (kimi.ai). Muse Code and the China version of Kimi are not supported (v3.7.0)
- Every limit shows its real time window, such as 5 hours, 24 hours or a week, and Grok shows its usable modes and Grok Build separately (v3.7.0)
- Show every model limit or only the tightest one, and join the color and history of a renamed model (v3.7.0)
- Reorder or hide AIs in the Simple and Details views, and save your box settings as named presets you can rename (v3.6.0)
- Box themes match the AI colors and Details colors of the box at once (v3.6.0)
- Antigravity usage appears separately from Gemini when Antigravity CLI (agy) is installed and signed in; disconnect it any time in AI and accounts (v3.6.0)
- Point at a border line for an info card, with that line emphasized
- Tray icon: click for an info card, or the menu (click behavior is configurable)
- A line around the taskbar that follows it to any side of the screen
- Usage alerts and an analytics window
- 한국어 · English · 日本語

## 🔒 Privacy

Sign-ins and usage stay on this PC and are never sent to the developer. See [PRIVACY.md](PRIVACY.md).

## 🐞 Report a problem

Open an [issue](https://github.com/WWhaleFe/usagemeter-windows/issues). Attaching `%APPDATA%\UsageMeter\usagemeter.log` helps (it never contains cookies or conversations).

## Development

The code is in `rust/` (Tauri 2 + Svelte), shared with the macOS version. Packaging: `.github/workflows/package-windows.yml`; tests: `rust/tools/check.sh`.
